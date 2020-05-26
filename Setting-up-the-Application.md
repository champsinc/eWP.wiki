## Java 11
Download Oracle/OpenJDK 11. We use Java 11 for our project.

## React Native Development Environment Setup 
This article will walk you through the steps for setting up the development environment: [Setup development environment for a React Native application](https://reactnative.dev/docs/environment-setup). Choose `Expo CLI Quickstart`.

Download the expo client application on your mobile device from the Play Store/App Store and also install expo in your PC by running the command

`npm i -g expo-cli`

Set up your Android/iOS Device for development from this article: [Running on Device](https://reactnative.dev/docs/running-on-device)

## Set up code-base
Clone the repository from [Electronic Work Package](https://github.com/champsinc/eWP). We use VSCode for frontend and IntelliJ IDEA for the backend.

## Code Styling

### Backend (IntelliJ IDEA)
We use the Google code style for Java work.
Clone or download the google style guide to your computer. [Google Code Style Repo](https://github.com/google/styleguide)
1. In Intellij, open preferences.
2. Navigate to Editor → Code Style → Java.
3. Click the cogwheel and select Import Scheme → IntelliJ IDEA code style XML.
4. Find the "intellij-java-google-style.xml" file from the Google style guide and select it.

### Frontend (VSCode)
1. Open "Extensions" from File → Preferences → Extensions.
2. Search for "Prettier - Code Formatter", and install the extension. 
2. Set up Auto Format on save. Navigate to File → Preferences → Settings.
3. Search for "Auto Format on Save".
4. Check the checkbox.

## Running the Application
`npm start` - for starting the app in local with all other debugging options and logs.

`npm run web` - for starting the web application

`npm run android` - for starting the app in the device (device needs to be connected and set up using [this](https://reactnative.dev/docs/running-on-device))