Some espresso test requires animation to be disabled on android emulator, Other the test will fail with exception similar to below one

> androidx.test.espresso.PerformException: Error performing 'performing ViewAction: single click on item matching: holder with view: has item at position 0: has descendant: with id is <2131296399>' on view 'Animations or transitions are enabled on the target device.

To disable animation on android emulator, perform the steps mentioned below
- [Enable developer options](https://github.com/vivekweb2013/audio-recorder/wiki/Enable-developer-options-on-android-device-or-emulator) on your device.
- Go to `Settings > System > Advanced > Developer options` & set `Animation off` for `Window animation scale`, `Transition animation scale` & `Animation duration scale` options