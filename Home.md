# Project Structure (V2)

The Project is using the [Kotlin Multi Platform Wizard](https://kmp.jetbrains.com/?android=true&ios=true&iosui=compose&desktop=true&includeTests=true) Desktop, Android and IOS Template for the base structure  
IOS is currently not supported, and is just there if it will be in the future. Therefore it will not be commented on in this page  

**💡 Note:** Reference the official [KMP structure docs](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform-create-first-app.html#examine-the-project-structure) for a more detailed description of the base structure

## 🔁 Shared Resources

These resources are found at `composeApp/src/commonMain/composeResources`  
Following Resources should be placed here:
- Fonts
- Icons
- Static Text

## 🌐 Networking

The netcode must be shared between all platforms and therefore has to be placed in the `commonMain` module
It sits at `commonMain/kotlin/org/picture2pc/picture2pc/data/repository/net`  

## 📁 Platform Specific Directory Structure

### Components

The platform specific components are placed in the `ui/components` directory of the respective module  
e.g. Android app -> `androidMain/kotlin/org/picture2pc/picture2pc/ui/components`  

### Screen Implementation

**Mobile (Android/IOS)**  
The screen implementations should sit in the respective `ui/app/screens` directory  

**Desktop**  
There only is one screen for the desktop app that should sit in `ui/MainScreen.kt` file  
Modals to extend the scope of the main screen sit in the `ui/modals` directory  

The viewmodels for each screen should sit in the respective `ui/app/viewmodels` directory  
 