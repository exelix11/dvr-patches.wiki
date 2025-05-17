These notes use am version 10.2, 11.0 and 12.1 as reference. Function names are guessed and used only for clarity.

## Enabling recording

1) Search for the `ConfigureRecording` function by looking for string references to debug strings such as "continuous_recording_max_time_ms_on_debug_mode"
   - This function has two cross refrences: `EnableRecordingAuto` and `EnableRecordingIPC`
   - `EnableRecordingAuto` has one cross reference in `DecidesAutoRecording`
      - [19.0+] `EnableRecordingAuto`has 5 cross references, 4 of them are debugging related, the other is `EnableRecordingAuto_Locked` where the function call is guarded by a mutex. This last function has a cross referene to `DecidesAutoRecording`.
2) DecidesAutoRecording is more or less complex depending on the firmware version. It does a virtual call to `IsGameAutorecord` and calls `EnableRecordingAuto` only if the result is not 0.
   - [19.0+] It also calls `CanGameRecord` via the vtable before `IsGameAutorecord`.
   - We need to find IsGameAutorecord's address, I originally did this by inserting a crash and checking the register where the effective address is calculated, now I use diffing.
3) `IsGameAutorecord` does `return nacp_recording_field == 2` patch it to `return nacp_recording_field != 1`
   - We don't want games with manual recording to trigger the auto recording path or they will crash, see splatoon 2.
   - `IsGameAutorecord` may directly access the nacp data or use an helper function (12.1+, we'll call this `GetNacpRecordingField`), find the offset of the video recording field, it's an int bigger than 0x3000. For example in am 10.2 it's `0x35BD`
4) Search for all immediates of the offset you found earlier - 1, that's the screenshot permission. Patch it to be 0 (which means allowed) every time it's accessed.
   - Before 20.0 There should be two references.
   - After 20.0 There should be three references. Following the xref chain for the third one ends up in the `IApplicationFunctions` vtable which will be useful later

<details>
  <summary>4.1. Sanity check</summary>
I'm adding this note because at some point bindiff messed up.
You can ensure the first function to patch is correct by looking at the vtable holding `CanGameRecord`, it looks like this: 

![](https://github.com/user-attachments/assets/9fda04c5-19c7-44f6-9d6c-708a935e4be6)

You can also find this function by looking for this error code: `0x3F680`, the offset we're looking for is the one guarding this error.
![](https://github.com/user-attachments/assets/b1c60689-0b7d-4a33-8211-b739cad8607f).
</details>

5) Right before `IsGameAutorecord` in the vtable you should find `CanGameRecord` which does `return nacp_recording_field != 0`, patch it to always return 1.
6) **[15.0+ only]** am recording code has been refactored and now `GetNacpRecordingField` is called somewhere else to determine whether the game can be recorded regardless of the `CanGameRecord` function. 
   - We want to change this function from `return this[someoffset];` to `return this[someoffset] == 1 ? 1 : 2;` (which means for manual recording games keep the manual mode to prevent crashes otherwise make them auto)
   - Even though the `CanGameRecord` patch is not strictly necessary anymore patching it gives us some some free space to use as code cave for this.   
   - To do this replace the last instruction which is a RET with an unconditional branch (B) to a code cave with the following instructions: (from Compiler explorer, not sure if there's a better encoding)
```asm
CMP             W0, #1
CSET            W0, NE
ADD             W0, W0, #1
RET
```

## Memory fixes
This is enough to get most games to stream. We need to fix an issue that triggers a fatal for old games and homebrew that allocate too much memory.

### Before 15.0.1
1) Go to `EnableRecordingAuto`, right after the first virtuall call there's a call to a function, that's `MemoryBlock::Ctor`, this calls `TryBoostSystemMemoryResourceLimit` and aborts if it returns an error, you must patch so it returns the error code without allocating anything.
    - `TryBoostSystemMemoryResourceLimit` calls `BoostSystemMemoryResourceLimit` multiple times in a loop till it either succeeds or the function times out.
    - Don't use a ret instruction directly, you want to jump to the end of the function and use the existing code that restores saved registers.
    - Before returning make sure to unlock the mutex that is locked with the very first call of this function.
2) EnableRecordingAuto should already have in place checks for this result code and should terminate gracefully.

### 15.0.1 and later
1) `TryBoostSystemMemoryResourceLimit` Now propagates the out of memory error `0xE80` up the call chain, no need to edit it
    - Walk the call chain by crossreferencing and find where it is checked and fatal is called
    - In 15.0.1 it's a function i named `EnableRecordingAuto_Locked` because it first locks a mutex, then calls `EnableRecordingAuto`, checks the result and finally unlocks the mutex
    - Remove the check and abort call, `EnableRecordingAuto_Locked` has return type void
    - **Starting with 17.0** `EnableRecordingAuto` is called multiple times, but the only patch that is needed is the locked call, which should be the only one with a direct code path that ends up in a fatal call.
    - The other recording start conditions added with 17.0 are interesting, they seem to allow recording of all applets and the home menu when the console is in debug or quest (kiosk) mode. I tried patching am to force this on but i could only get to streaming audio from the home menu and video from non system applets (eg hbl when ran as albim), there is probably more to investigate here.

Recording now should work fine for everything except games and homebrew that allocate too much memory, those won't crash at least.

## Extra
All it's left to do is to stub the functions games can use to block recording.
- `IApplicationFunctions::SetGamePlayRecordingState`
   1) Cross reference `EnableRecordingIPC` until you find a vtable
   2) `SetGamePlayRecordingState` should be the function right after `EnableRecordingIPC` in the vtable, but this may change.
       - You can recognize this function by the line `if ( a2 > 1 ) return 0x3F480LL;`
   2) Patch `SetGamePlayRecordingState` to always behave like its argument is 1.
- `ISelfController::SetScreenShotPermission`
   1) This function is unrelated to all the code patched until now, you can find it in two ways:
      - Search for the `0x1683` error code constant, the function you're looking for should do `if (a2 > 2) return 0x1683;`
      - Otherwise use [hthh's ipcserver](https://github.com/hthh/switch-reversing/tree/master/ipcserver) script to find its address.
   2) Patch it to always behave like its argument is 1.
- `IApplicationFunctions::SetApplicationCopyrightImage`
  - This is not needed but very requested, removes the overlay with the game publisher some games add to recordings
  1) Just like the previous function use either ipcserver or search for the constant `0x3F480` you're looking for a function that does `if ( (a3 & 0x80000000) != 0 || (a4 & 0x80000000) != 0 || a5 < 1 || a6 < 1) return 0x3F480;`
  2) Patch it to do nothing and always return 0;
- `ISelfController::SetRecordVolumeMuted`
   1) This function is used in some games to mute just the audio from recordings. Patch it to always return 0. 
      - The patch for this is only available starting from 17.0 patches
   2) From the same vtable of SetScreenShotPermission, go to the last function, that one should be `GetDebugStorageChannel`, you can make sure by looking for to a call that checks the value of `am.debug!dev_function`
   3) [before 20.0] The function right above it should be `SetRecordVolumeMuted`.
   4) [after 20.0] The function order changed, there are 6 new functions between `GetDebugStorageChannel` and `SetRecordVolumeMuted`. You can see the call list on [switchbrew](https://switchbrew.org/wiki/Applet_Manager_services#ISelfController), usually it follows the order of functions in the vtable.