In order to properly utilize the AWS Client VPN Profiles script, you need to first install the VPN profiles onto your Macs. Here are a few steps to get you going. 

Place your VPN profiles in the OpenVpnConfigs folder with this path "/Users/$loggedInUser/.config/AWSVPNClient/OpenVpnConfigs/"
You will likely need to show hidden files to follow the path (Shift+Command+.) 

Using an app like Composer you want to drag in your VPN profiles as a source in composer. You should see a hierarchy like in the picture below. 

<img width="243" alt="Screenshot 2023-02-24 at 12 29 57 AM" src="https://user-images.githubusercontent.com/124858964/221130144-b24616ef-c7cc-4310-9c94-bb990fa0cfc8.png">

Next you should set the follow permissions for the individual VPN profiles 646. See picture below for the permissions

<img width="350" alt="Screenshot 2023-02-24 at 12 34 34 AM" src="https://user-images.githubusercontent.com/124858964/221131017-26395b26-2f7d-448c-bab4-f137dc770f64.png">

In Jamf you want to have the following order for installing the VPN profiles properly.
1. Install AWS Client VPN 
2. Install the VPN profiles using the DMG you created in Composer
3. Run the AWS Client VPN Profiles script that has been adjusted to your organizations VPN build. 