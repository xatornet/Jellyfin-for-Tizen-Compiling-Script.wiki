# Welcome to the Jellyfin-for-Tizen-Compiling-Script wiki!

## Software Prerequisites
* [Tizen Studio 4.6+ with IDE](https://developer.tizen.org/development/tizen-studio/download)
* [Git](https://git-scm.com/download/win)
* [Node.js 14+](https://nodejs.org/en/download/)
* Yarn (the script will automatically install it using Node)
* A Samsung account

## Getting Started & Using the Script

1. Open Powershell **with Admin Privileges**

2. Enable Script Execution (it's disabled by default on Windows):

> ```console
> Set-ExecutionPolicy RemoteSigned
> ```

3. Now, download JellyfinCompileScript.ps1 from [Releases](https://github.com/xatornet/Jellyfin-for-Tizen-Compiling-Script/releases) and save it somewhere known. **NOTE:** If you don't download the script from there, or use the RAW button to download it, **getting it directly from the repo won't work.**

> 3.1 IMPORTANT: Be sure to unlock the PS1 file you've downloaded or Windows won't allow to execute it even with RemoteSigned Execution Privileges

> ![image](https://user-images.githubusercontent.com/43992639/196510807-74c7fe9b-4705-4cde-a52b-8f1bbd5f1825.png)


4. Open a Powershell terminal directed to the folder where JellyfinCompileScript.ps1 has been downloaded and execute it

![image](https://user-images.githubusercontent.com/43992639/196507719-3ee5acea-51fb-48c7-9eb9-e8319306269d.png)

5. From this point, the script will do some requirement checks and do its stuff. Let it work and wait till you are asked to continue to the next step.

![image](https://user-images.githubusercontent.com/43992639/196511212-762c89ea-e0cc-4a9f-aa7b-fd0fb4ea4fbd.png)


6. Open Tizen Studio Package Manager, and install Native CLI:

![image](https://user-images.githubusercontent.com/43992639/196498144-5006bdaa-8f0e-46bb-bf6d-1fac9dad4233.png)

7. Install Certificate Manager and Samsung Certificate Extension as well:

![image](https://user-images.githubusercontent.com/43992639/196498744-2608f6e4-fcd4-499f-9731-37f5f04606f3.png)

8. Register on Samsung.

9. Setup Samsung certificate in Certificate Manager and Device Manager:

> * Open Certificate Manager and add a new one

![image](https://user-images.githubusercontent.com/43992639/196499761-416915d9-e777-4bcb-b370-977d9b367b1c.png)

> * Select Samsung certificate profile

![image](https://user-images.githubusercontent.com/43992639/196499870-0cf355f5-ef4d-4495-a9ea-3fb2afb63c8e.png)

> * Select TV device type

![image](https://user-images.githubusercontent.com/43992639/196499911-c909c97e-3954-4e65-bd96-73b3229b8b86.png)

> * Pick a name for your certificate profile

![image](https://user-images.githubusercontent.com/43992639/196499955-b02ab859-f3aa-4bb7-8388-02676431e5e3.png)

> * Create a new author

![image](https://user-images.githubusercontent.com/43992639/196500001-31d400cb-3ca5-4148-8899-5f99dd0872e4.png)

> * Pick a name and a password for the certificate

![image](https://user-images.githubusercontent.com/43992639/196500193-4875bb29-327e-4838-b998-2f02609d7bf9.png)

> * Sign in to your Samsung Account

![image](https://user-images.githubusercontent.com/43992639/196500292-c1ffdc95-835b-4569-8b56-c6b29c729db3.png)

> * Once logged in, the author certificate will be created

![image](https://user-images.githubusercontent.com/43992639/196500619-3830e620-cdd2-4bb9-aa14-d65a0181e811.png)

> * Now create a new distributor certificate

![image](https://user-images.githubusercontent.com/43992639/196500691-b08b0fa7-9fde-4564-94c7-dce4d5434658.png)

> * Now, pause the Certificate Manager for a moment, and go to the Device Manager, and Add each an every TV that you **should already have on DEV MODE ENABLED**. Right click on them and press DUID, to get their DUID number (copy it somewhere).

![image](https://user-images.githubusercontent.com/43992639/196501285-6d17c112-a48a-4b55-aca6-42143e5555c2.png)

> * Resume the Certificate Manager setup and add on the list every DUID number for every TV you want Jellyfin installed into.

![image](https://user-images.githubusercontent.com/43992639/196500843-8e9b50bc-ecc3-4197-a5fc-a3bc95aa94e2.png)

> * Great, now you have everything ready

![image](https://user-images.githubusercontent.com/43992639/196504703-103108fe-b167-44e0-ba82-e489705f6628.png)

> * This should be the end of the Tizen Certificate Manager

![image](https://user-images.githubusercontent.com/43992639/196504824-d5a223f1-762f-43ad-bd35-2e129e176c0a.png)

10. Once you're done, press OK on the script message and let it compile everything.

11. Then, if everything is right, you'll get a "Jellyfin.wgt"file signed with your certificate ready to be installed on those TVs.

**Your compiled release will be here:** 

> ```console
> C:\Jellyfin\jellyfin-tizen\Jellyfin.wgt
> ```

![image](https://user-images.githubusercontent.com/43992639/196510115-4df9739c-1ddc-45b3-899b-2a4b4bf90e75.png)

12. (Optional) If you want to disable execution scripts again, open a Powershell terminal again as admin and write:

> ```console
> Set-ExecutionPolicy Restricted
> ```

## Deploying the App to the TV

Deprecreated:
> ```console
1. Open Tizen Studio Device Manager

2. Select your TV, right click it and select "Permit to install applications" to install your certificate on that TV.

![image](https://user-images.githubusercontent.com/43992639/196501285-6d17c112-a48a-4b55-aca6-42143e5555c2.png)

3. Then right click again that TV, press Install App, then select the compiled "Jellyfin.wgt" file and it should install it in your TV.
> ```

Updated for Windows:
1. Copy "Jellyfin.wgt" from:

> ```console
> C:\Jellyfin\jellyfin-tizen\Jellyfin.wgt
> ```

to

> ```console
> C:\Jellyfin\jellyfin-tizen\Jellyfin.wgt
> ```

2. Go to "tools/ide/bin/" inside "tizen-studio" folder, and paste "Jellyfin.wgt" near "Tizen.bat" file.

3. Use this command to allow install apps with the installed cert:

> ```console
> tizen.bat install-permit
> ```

4. Use this command to push and install the app:

> ```console
> tizen.bat install -n Jellyfin.wgt -t XXXXXXXXXXXXXXXX
> ```

where XXXXXXXXXX stands for the name of your TV, previously added to Device Manager. (for instance EU55xxxxxx)

> (For more info on deploying use "tizen.bat" command, it will show you the options)
 
4. Enjoy :-)

