## 1. How to set up

#### 1.1. Download the bHaptics Haptic Manager Plugin from the Unreal Marketplace.
(https://www.unrealengine.com/marketplace/en-US/slug/bhaptics-haptic-manager)

#### 1.2. Enable the Haptic Manager Plugin with the project.

![gif](https://user-images.githubusercontent.com/1837913/83240434-5c2fda00-a1d4-11ea-9877-e3bf639487b7.gif)

#### 1.3. If you have not already, setup for Android development by following the 

* [Android Quick Start Guide](https://docs.unrealengine.com/en-US/Platforms/Mobile/Android/GettingStarted/index.html)
* [Quest Guide](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/)

* The bHaptics Plugin requires a minimum SDK Version of at least 18.  For the Quest, minimum version of the SDK is 25, so ensure both the minimum and target SDKs is 25. 

![image](https://user-images.githubusercontent.com/1837913/83242485-77e8af80-a1d7-11ea-9faf-6c4c4bf33f0b.png)

#### 1.4. To enable Oculus Quest development, add 'Oculus Quest'  to 'Package for Oculus Mobile Devices'.

![img](https://user-images.githubusercontent.com/1837913/83242684-c5651c80-a1d7-11ea-8925-a00646324afb.gif)

## 2. Adding Haptic Feedback.

*  Please check [Getting Started Section](https://github.com/bhaptics/TactUnrealEngine4/wiki/Getting-Started-(From-1.5.0))

# 3. Quest Support

* In order to connect the bHaptics devices to the Oculus Quest headset, a UI actor is needed to be incorporated to pair the devices with the headset.

#### 3.1. Example Full UI
![Example UI_annotated](https://user-images.githubusercontent.com/12679139/69847418-6707c180-12ba-11ea-8a38-ce3ff9164b20.png)

* Example of a full UI which can be found under HapticsManager Content > Blueprints > UMG > AndroidUI > PairingDeviceUI.
* Begins continually scanning when the UI is expanded, and stops scanning when the UI is closed.
* Clicking on a device button will find and pair with an available scanned device of that type.
* More detailed device pairing can be done in the setting panel.

#### 3.2. Example Simple UI
![SimpleUI](https://user-images.githubusercontent.com/12679139/69848984-ded7eb00-12be-11ea-8c6c-f4a02e033315.jpg)

* Example of a more streamlined UI, which can be found under HapticsManager Content > Blueprints > UMG > AndroidUI > SimpleUIExample.
* Will only Scan when the scan button is pressed.
* Devices are labelled based on their position.

#### 3.3. World Space UI

* To use the UI in the game world, navigate to HapticsManager Content > Blueprints and add either the HapticDeviceUI_World_BP blueprint or the SimplePairingUI_World_BP blueprint to the Level.
* Open up the Player Pawn/Character class.
* Add a WidgetInteractionComponent to the actor and attach it to the Motion Controller.
* Add Input events for Press Pointer Key and Release Pointer Key using the Widget Interaction and set the Key for both to be Left Mouse Button.

* Please check more details here (https://docs.unrealengine.com/en-US/Engine/UMG/HowTo/InWorldWidgetInteraction/index.html)

# 4. UI Customisation

* The UI examples provided by the plugin can all be modified and implemented into new or existing UI frameworks with some considerations.

#### 4.1. Scanning Behaviour
* Scanning logic must be implemented with the UI in order to find available UI devices.
* A scanning button example is provided, and the design and font can easily be altered to suit needs.
* Scanning will default to run for 10s before stopping. If you wish to extend or make it continuous you will need to call the function again. See the Full UI for an example of continuous scanning logic.

#### 4.2. Permissions
* In order for scanning to be successful, bluetooth permissions must first be accepted. This is done in the example UIs when the UI first maximises (Full UI) or when the Scan button is first clicked (Simple UI).
* If you wish to create a different solution, please keep in mind that permissions should be checked and asked for before the first scan.

#### 4.3. Device Entries Customisation
* A Device List View blueprint was given as a means of displaying the scanned devices in a list view.
* It provides a good example of how to manage devices, but should not need further customisation.
* You can change the List Entry class to better display the entries for the list, just keep in mind the Entry should accept a HapticDevice object.
* You can customise the SimpleDeviceEntry by either inheriting from it and changing the Style variables of the class, or by copying the class and altering the UI layout directly.
* You can also refer to both the SimpleDeviceEntry and SettingDeviceEntry blueprints for how to create a your own UI entry.