# Background

* To install an app, it must be digitally signed with a certificate.
* To release an app to PlayStore, it must be signed with a release key. This key will be used for all app updates. We can manage this using Google Play's  App Signing.
* To upload app's binary (aab file) to PlayStore, binary must be signed with a upload key.

***


# Create Upload Key

## on Mac

1. Use keytool for creating upload key
2. Know Java Home using command below
```
/usr/libexec/java_home
```
3. Navigate to that folder by using the command  below
```
cd /your/jdk/path
```
4. Run following command (Please replace `myappname` by repository name) to create upload key:
```
sudo keytool -genkey -v -keystore myappname-app-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

After running this command, please provide following details:
1. password for the keystore.
2. password for the key.
3. Distinguished Name fields for your key.

It then generates the keystore as a file called `myappname-app-upload-key.keystore`.


## on Windows 
1. Open CMD as administrator
2. Know Java Home using command below
```
echo %JAVA_HOME%
```
3. Navigate to that folder by using the command  below
```
cd /your/jdk/path
```
4. Run following command (Please replace `myappname` by repository name) :
```
keytool -genkeypair -v -storetype PKCS12 -keystore myappname-app-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

After running this command, please provide following details:
1. password for the keystore.
2. password for the key.
3. Distinguished Name fields for your key.

It then generates the keystore as a file called `myappname-app-upload-key.keystore`.


***

# Create the release build.

- Make sure that `my-upload-key.keystore` file is kept under the `android/app` directory
- Make sure that `gradle.properties` file is kept under the `.gradle` directory. In Windows, `.gradle` directory is under `C:\Users\<username>`.
- Increment `version` in `package.json`.
- Increment `versionMajor` or `versionMinor` or `versionPatch` in `android/app/build.gradle`
- Create the apk build.

```
yarn run android-build-apk
```

- Uninstall the app from device (from work profile as well if available). Connect the device using USB.
- Install the apk file onto device

```
adb -s <device_name> install android/app/build/outputs/apk/release/app-release.apk
```

- Complete the sanity testing and capture the screenshots.
- Update the screenshots in this README.
- Capture the home screen screenshot on emulator with Nexus_7_API_33.
- Capture the home screen screenshot on emulator with Nexus_10_API_33.
- Create a [release on Github](https://github.com/night-fury-rider/react-native-template/releases). Use [Github filter](https://github.com/night-fury-rider/react-native-template/compare/v0.0.1...main) for extracting data for release notes.
- Create the release build (aab build).