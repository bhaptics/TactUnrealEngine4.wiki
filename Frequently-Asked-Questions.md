# FAQ

## How to find Haptics Manager Content?
Firstly, make sure that the plugin is installed by navigating to Settings > Plugins and it should be listed under the Installed plugins. To allow use of the plugin, make sure the 'enabled' checkbox is checked, and restart the editor if you need to.

![Capture](https://user-images.githubusercontent.com/12679139/55865415-479c1700-5bb9-11e9-8261-207d6ad14d7e.PNG)

You can now check the plugin is linked by going to the Content Browser and make sure in the View Options you have both "Show Engine Content" and "Show Plugin Content" enabled. This will bring up a whole load of plugins, which is why Unreal hides it by default, but you can find the HapticsManager Content folder using the Search bar.

![Capture3](https://user-images.githubusercontent.com/12679139/55865705-e6c10e80-5bb9-11e9-8d27-a2b637ce2d50.PNG)

A final check to make sure everything is working properly is to go into any blueprint, and click "Add Component" and type in 'Haptic Manager", and you can access our functionality through that component.

![capture2](https://user-images.githubusercontent.com/12679139/55865945-520ae080-5bba-11e9-8dc1-e91081848ccf.PNG)

If none of these methods work as intended, then check that the plugin has been installed to the correct version of UE4.