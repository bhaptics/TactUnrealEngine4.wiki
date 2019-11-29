## 1. How to set up

#### 1.1. Download the bHaptics Haptic Manager Plugin from the Unreal Marketplace.
(https://www.unrealengine.com/marketplace/en-US/slug/bhaptics-haptic-manager)

#### 1.2. Enable the Haptic Manager Plugin with the project.

![HapticPlugin](https://user-images.githubusercontent.com/12679139/69845214-248eb680-12b3-11ea-8e3d-a7a7264e4752.PNG)

#### 1.3. If you have not already, setup for Android development by following the [Android Quick Start Guide](https://docs.unrealengine.com/en-US/Platforms/Mobile/Android/GettingStarted/index.html)

* The bHaptics Plugin requires a minimum SDK Version of at least 18, so ensure both the minimum and target SDKs are above 18.

#### 1.4. To enable Oculus Quest development, add 'Oculus Quest'  to 'Package for Oculus Mobile Devices'.

![AddOculusSupport](https://user-images.githubusercontent.com/12679139/69845072-8995dc80-12b2-11ea-832b-8d0a5e369d57.PNG)

## 2. Adding Haptic Feedback

#### 2.1. Add HapticManager Component to the Actor in C++ or Blueprints(shown).

![HapticManager](https://user-images.githubusercontent.com/12679139/69845419-fcec1e00-12b3-11ea-88df-51372e164e86.PNG)

#### 2.2. Call the haptic functions using the HapticManager reference (see [Plugin Documentation](https://github.com/bhaptics/TactUnrealEngine4/tree/master/Plugins/HapticsManager/Documentation#how-to-use-the-plugin))

# 3. Quest Support

* In order to connect the bHaptics devices to the Oculus Quest headset, a UI actor is needed to be incorporated to pair the devices with the headset.

#### Example Full UI
![Example UI_annotated](https://user-images.githubusercontent.com/12679139/69847418-6707c180-12ba-11ea-8a38-ce3ff9164b20.png)

#### Example Simple UI
