# Mastering a Unity Build
You progressed in your game dev and want to test on your Wii U ?
You can switch to Wii U in Unity's Build settings if not already done

Select these parameters :
 - **Build Debug Level** : As you want. I prefer Debug [With network] (as network tool are in dev) for debug. Use Master when your game is finished, and network with/without based on your game's need
 - **Build Output** : Download Image
 - **Boot Mode** : NAND

Now start the build in Unity and locate it in a folder `Builds` in your Unity project root directory (where _Assets_, _Library_ are located). After the build, move to Café SDK Deluxe
For this example, I created a build named "v0". In the Build menu inside Café SDK Deluxe you will find all your Download Images build
![image](https://github.com/user-attachments/assets/8d881c2c-0419-484f-aba5-a27258eabf42)
Select your build and Café SDK Deluxe will do the job. At the end, you will find an installable package inside `Builds/RetailBuilds/<name>/`
Or if you enable automatic copy to your SD, inside `Install/<TitleID> - <Product Name>`. 
**Note **: Product Name is set in Unity Player Settings

Now, you can install this build with : 
 - **System Config Tool** (as described in the "How to use Wii U Café SDK Deluxe" tutorial [here](https://drive.google.com/drive/folders/1XHIJWurn6E1s4XY8ZgZH_EAqcy4pUnxE). _Jump to section **4. Install on Wii U**, as this tutorial use the v1.X.X version of Café SDK Deluxe)_
 - **WUP Installer GX2**
 - **Anything that can install Download Images on Wii U**