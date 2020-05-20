Download Oracle/OpenJDK 11. We use Java 11 for our project.
This article will walk you through the steps for setting up the development environment: [Setup development environment for a React Native application](https://reactnative.dev/docs/environment-setup). Choose React Native CLI quickstart and the appropriate development and target operating systems for the exact steps.

Set up your Android/iOS Device for development from this article: [Running on Device](https://reactnative.dev/docs/running-on-device)
## Install Android Studio to get the correct SDK for our project
This article would be a useful guide for installing Android Studio: [Setup Guide for Android Studio](https://habiletechnologies.com/blog/getting-started-react-native-complete-setup-guide/). Install Android SDK version 28 from the list of available options.
Then configure the ANDROID_HOME environment variable from here: [Configure ANDROID_HOME env variable](https://reactnative.dev/docs/environment-setup).

## Set up code-base
Clone the repository from [Electronic Work Package](https;//github.com/champsinc/eWP.git) and open the project in IntelliJ IDEA. Click on "Import" when there is a bubble that asks to import backend and frontend modules. Set the project JDK as 11 and SDK as Android 28 if prompted.

## Enforce Google Code Style
We use the Google code style for Java work. 
Clone or download the google style guide to your computer. [Google Code Style repo](https://github.com/google/styleguide) 
1. In Intellij, open preferences. 
2. Navigate to Editor → Code Style → Java.
3. Click the cogwheel and select Import Scheme → IntelliJ IDEA code style XML.
4. Find the "intellij-java-google-style.xml" file from the Google style guide and select it.

_Note:_
If you get an error on the lines of SDK license not accepted, then follow this to get the SDK manager working with Java 11: [Stack Overflow for setting up the SDK manager to work with Java 11](https://stackoverflow.com/questions/53076422/getting-android-sdkmanager-to-run-with-java-11).
After that is done then follow this page to accept the licenses: [Stack Overflow for accepting SDK licenses](https://stackoverflow.com/questions/39760172/you-have-not-accepted-the-license-agreements-of-the-following-sdk-components)