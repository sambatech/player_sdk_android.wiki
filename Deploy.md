### Licenças
#### Android SDK Build Tools
É necessário efetuar o aceite de todas as licenças envolvidas:

`[path-to-android-sdk]/tools/bin/sdkmanager --licenses`

https://stackoverflow.com/questions/38096225/automatically-accept-all-sdk-licences

Em seguida, copiar as licenças das SDKs do Android para o diretório _home_ ([`$ANDROID_HOME`](https://circleci.com/docs/1.0/android/#dependencies)) do Android SDK no Circle CI:
> 1. On a machine with Android Studio installed, click Tools > Android > SDK Manager. At the top of the window, note the Android SDK Location.
> 1. Navigate to that directory and locate the licenses/ directory inside it. (If you do not see a licenses/ directory, return to Android Studio and update your SDK tools, making sure to accept the license agreements. When you return to the Android SDK home directory, you should now see the directory.)
> 1. Copy the entire licenses/ directory and paste it into the Android SDK home directory on the machine where you wish to build your projects.

https://developer.android.com/studio/intro/update.html#download-with-gradle