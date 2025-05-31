# Getting Started
## Requirements
To use Wii U Café SDK Deluxe, you will need
- A Windows PC (10/11 for sure, older versions might work)
- Unity for Wii U (Search for your own)
- Café SDK
- A Wii U
- Coding skills to make a game
- Enough space on your SSD/HDD (I think 20Gb free space is okay)

## Installation
With a working Café SDK and Unity Wii U, you can setup Café SDK Deluxe. Download the latest release from GitHub (this tutorial cover v2.0.0-beta1 or newer)
Then move inside your Unity 2017.1.2p3 project (or create one if you don't).
Extract the downloaded zip inside your Unity Project. Your unity project should look like :
```
Assets
Builds
CafeSDKDeluxe
Library
UnityPackageManager
```

You just have one more thing to do, verify or create the mandatory environment variables. You will need `CAFE_ROOT` and `WIIU_COMMON_KEY`, normally `CAFE_ROOT` will be set by CafeSDK, if not, check your SDK Installation. 
The `WIIU_COMMON_KEY` is set by you, create a new one and with value the Wii U Common Encryption Key, you can find it with Google

Congrats, Wii U Café SDK Deluxe is ready to use !

## Setup a new project
Close Unity and launch Wii U Café SDK Deluxe by launching the `CaféSDKDeluxe.exe` inside `CafeSDKDeluxe`
When running Café SDK Deluxe for the first time, you will see this window 
![image](https://github.com/user-attachments/assets/7588069e-af78-4d04-a54a-ee8a674aa661)
You can see that a TitleID was newly generated for you (and updated inside your Unity Project !)
You are prompted to enter the full path to your Unity executable. Mine is `C:\Nintendev\WiiU\Unity\Unity 2017.1.2p3\Editor\Unity.exe` enter that and you will continue to the next step
![image](https://github.com/user-attachments/assets/790227a6-e072-4921-9451-fc6838a57545)
This step is optional, if you want Café SDK Deluxe to automatically copy the build output to your Wii U SD Card you can enter it path here (or a folder if you want). After the initial setup go to `Configuration > Enable/Disable automatic copy to SD Card` to enable it, as it is not by default

After that the app will close, and by relaunching it, you will discover the home menu of Café SDK Deluxe
![image](https://github.com/user-attachments/assets/58c45ca0-c83d-46f9-a2f4-6a3dd7820075)

Now, you can move on to `Open > Open Unity Project` and start making your game
When you want to install a build to your Wii U, go to the next tutorial, Mastering a build