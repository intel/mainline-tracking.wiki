a push of 4.19-rc8 android and base versions of intel non-embargoed enabling for selected SOC and platforms.

find the config files used to test the base and android branches in the last patch in the quilt series stored here: https://github.com/intel/linux-intel-quilt/tree/mainline-tracking ( tag: mainline-tracking-v4.19-rc8-181016T181758Z)

# Added between rc7 and rc8 branches in mainline tracking
* 4b66427a3e11 REVERTME: Fix no audio output after resume from S3
* cdd1d320d717 REVERTME: Increase tdf8532 timeout and number of retries for audio ROM
* 7b914f231330 fix the invalid double free in tdf8532 i2c read error
* 234aab1e4a5e ASoC: Intel: Skylake: Restore static SSP5 BE declaration.
* caf895d7517e alarmtimer: add config to skip suspend flow


# Modified between rc7 and rc8 branches in mainline tracking
* d90a57bb833d ANDROID: dm: android-verity: Mounting root as linear device when verity disabled
* ced0c6c593d7 ANDROID: dm: android-verity: rebase for 4.9
* 5e5ee2324eb3 ANDROID: Kbuild, LLVMLinux: allow overriding clang target triple
* 1e6044a7e65d RFC: ANDROID: add support for clang Control Flow Integrity (CFI)