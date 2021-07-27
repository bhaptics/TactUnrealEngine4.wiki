## 1. How to set up

#### 1.1. Download the bHaptics Haptic Manager Plugin from the Unreal Marketplace.
(https://www.unrealengine.com/marketplace/en-US/slug/bhaptics-haptic-manager)

#### 1.2. Enable the Haptic Manager Plugin with the project.

![gif](https://user-images.githubusercontent.com/1837913/83240434-5c2fda00-a1d4-11ea-9877-e3bf639487b7.gif)

#### 1.3. If you have not already, setup for Android development by following the 

* [Android Quick Start Guide](https://docs.unrealengine.com/en-US/Platforms/Mobile/Android/GettingStarted/index.html)
* [Quest Guide](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/)

* The bHaptics Plugin requires a minimum SDK Version of at least 21.  For the Quest, minimum version of the SDK is 25, so ensure both the minimum and target SDKs is 25. 

![image](https://user-images.githubusercontent.com/1837913/83242485-77e8af80-a1d7-11ea-9faf-6c4c4bf33f0b.png)

#### 1.4. To enable Oculus Quest development, add 'Oculus Quest'  to 'Package for Oculus Mobile Devices'.

![img](https://user-images.githubusercontent.com/1837913/83242684-c5651c80-a1d7-11ea-8925-a00646324afb.gif)

## 2. Adding Haptic Feedback.

*  Please check [Getting Started Section](https://github.com/bhaptics/TactUnrealEngine4/wiki/Getting-Started-(From-1.5.0))

# 3. Quest Support

* In order to connect the bHaptics devices to the Oculus Quest headset, use oculus system pairting.

#### 3.1. Example UI
* bHaptics SDK provides ready-made UI for checking haptics devices' connection status.  
> Example UI is located in HapticsManager Content > Blueprints > BhapticsUI.

![image](https://user-images.githubusercontent.com/1837913/127102135-acc5eaff-b390-46c6-98d3-5f4cdaffabe8.png)


#### 3.2. Custom UI
* We also provide a simple UI example to demonstrate how to implement your own bHaptics UI. 
> Custom UI is located in HapticsManager Content > Blueprints > Bhaptics_CustomUI.

![image](https://user-images.githubusercontent.com/1837913/127103632-f3b0e3d0-4558-43a8-a780-98b711e3b6d2.png)

#### 3.3. World Space UI
* To use the UI in the game world, navigate to HapticsManager Content > Blueprints and add either the HapticDeviceUI_World_BP blueprint to the Level.
* Open up the Player Pawn/Character class.
* Add a WidgetInteractionComponent to the actor and attach it to the Motion Controller.
* Add Input events for Press Pointer Key and Release Pointer Key using the Widget Interaction and set the Key for both to be Left Mouse Button.

* Please check more details here (https://docs.unrealengine.com/en-US/Engine/UMG/HowTo/InWorldWidgetInteraction/index.html)
