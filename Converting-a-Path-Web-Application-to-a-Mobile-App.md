This tutorial shows how you can convert your Path web application to a mobile app, which can be deployed on any mobile operating system. To execute this tutorial you have to meet the following requirements:

* Path Application with Backend
* Cordova CLI installed
* Angular CLI installed

_**Important**: Before you execute this tutorial you should ensure that you have a backup of your application_


**1. Cordova create**

The first step is to create a new Cordova project. Navigate to to desired directory and execute the following command:

![Cordova Create](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/cordova_create.png)

recipesCordova in this example is the name of the folder in which the Cordova project should be created. com.herokuapp.pathRecipes is a reverse domain-style identifier and RecipesCordova is the title of the project. Please refere to [Documentation Apache Cordova](https://cordova.apache.org/docs/en/7.x/reference/cordova-cli/index.html#cordova-create-command) for more details.


**2. Cordova platform add**

The next step is to add the desired platforms to the Cordova project. Please navigate into the directory of your Cordova project and execute the following command:

![Cordova platform add](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/platform_add.png)

_Important: You have to install the SDK for every platform you want to target (exception: browser)!_


**3. Cordova requirements**

To check whether you meet the requirements of each platform you can run the following command:

![Cordova requirements](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/cordova_requirements.png)

You may get the following error for the android platform:

![Cordova requirements error Android](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/cordova_requirements_error.png)

If so, you can solve this problem by executing the following steps:
1. Open Android Studio
2. Click on Configure - SDK Manager
3. Check the option 'Android 8.0 (Oreo), API level 26'
4. Click on Apply
5. Run 'cordova requirements' again


**4. Merge your Path project with the Cordova project**

To merge these two projects copy all folders and files, except the package.json file, from your Path project root directory to the Cordova project root directory.

![Merging the projects](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/merge.png)

_Hint: You don't have to copy the node_modules folder_


**5. Merge the package.json files**

Open both package.json files and merge them carefully. The resulting package.json file (in the Cordova project) should look like the one below.

![Merged package.json](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/merge_packageJson.png)


**6. Run npm install**

Run npm install to install all dependencies for your project.


**7. Run ng serve for a development server**

By now you have successfully converted your Path application to a mobile app. You can run 'ng serve' for a development server. Navigate to http://localhost:4200/. The app will automatically reload if you make any changes.


**8. Add the Cordova plugin**

To add the Cordova plugin you have to add the following script tag to your index.html file:

`<script type=”text/javascript” src=”cordova.js”></script>`

_Hint: cordova.js does not have to exist yet, it will be generated if you build the application_

Add the Cordova plugin with the command below:

`cordova plugin add cordova-plugin-device`

Now you can add other Cordova plugins to access native functions of smartphones like the camera or GPS.


**9. Build and run your app**

To build and run your app you have to make some more adjustments to you app:
1. Open the index.html file and change the tag `<base href="/">` to `<base href="./">`. This enables Cordova to access files in a directory path since we are not hosting on a server.
2. An angular project creates a folder called 'dist' during the build process. Cordova does not know this folder. Instead it uses a folder called 'www'. This means that we have to change the output for our project from the 'dist' to the 'www' folder. To achieve this, open the .angular-cli.json file and change 'outDir' to 'www'.
3. Run 'ng build'. This will create the 'www' folder with the required output files.


**10. Test your application in an emulator**

Now you can test your application in an emulator. To create an Android emulator you can use Android Studio by executing the following steps:
1. Launch the AVD (Android Virtual Device) Manager from Android Studio.
![Launch AVD Manager](https://github.com/zhaw-weberm16/path/blob/master/wiki/pictures/AVD_Manager.png)
2. Create a new virtual device.
3. Configure your device.
4. Run 'cordova emulate android' to emulate your app in the created emulator.

**11. Publish your app**

Now you can go on and publish your app on the Google Play Store or the Appstore of Apple if you like to.
