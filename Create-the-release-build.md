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
sudo keytool -genkey -v -keystore ~/Downloads/myappname-app-upload-key.keystore -alias myappname-app-upload-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

After running this command, please provide following details:
1. password for the keystore.
2. password for the key.
3. Distinguished Name fields for your key.

It will generates the keystore file named `myappname-app-upload-key.keystore` under `Downloads` folder.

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
keytool -genkeypair -v -storetype PKCS12 -keystore myappname-app-upload-key.keystore -alias myappname-app-upload-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

After running this command, please provide following details:
1. password for the keystore.
2. password for the key.
3. Distinguished Name fields for your key.

It will generates the keystore file named `myappname-app-upload-key.keystore`.


***

# Setup Gradle variables
1. Place `myappname-app-upload-key.keystore` file under the `android/app` folder.
2. Open home directory.
3. Open `.gradle` folder.
4. Open `gradle.properties` file. If this file is not there, create a new file with this name.
5. Add following to `gradle.properties` file:

```
MYAPP_UPLOAD_STORE_FILE=myappname-app-upload-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=myappname-app-upload-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=*****
MYAPP_UPLOAD_KEY_PASSWORD=*****
```
* Please replace `MYAPP` with App repository name in Capital letters separated by underscore. Ex. `PRICE_COMPARATOR`
* Please replace `myappname` with app repository name. Ex. `price-comparator-app-upload-key.keystore`
* Please replace `*****` with a proper password.

Sample Content of `gradle.properties`
```
# Price Comparator App  PRICE_COMPARATOR price-comparator
PRICE_COMPARATOR_UPLOAD_STORE_FILE=price-comparator-app-upload-key.keystore
PRICE_COMPARATOR_UPLOAD_KEY_ALIAS=price-comparator-app-upload-key-alias
PRICE_COMPARATOR_UPLOAD_STORE_PASSWORD=******
PRICE_COMPARATOR_UPLOAD_KEY_PASSWORD=******
```

## Add signing config to Gradle config
1. Open `android/app/build.gradle` file.
2. Add/update signing config as below

```
...
android {
    ...
    defaultConfig { ... }
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            ...
            signingConfig signingConfigs.release
        }
    }
}
...
```

* Please replace `MYAPP` with App repository name in Capital letters separated by underscore. Ex. `PRICE_COMPARATOR`

***


# Increment App Version
- Increment `version` in `package.json`.
- Update `versionCode` and `versionName` in  `android/app/build.gradle`. Use dynamic variables like `versionMajor`, `versionMinor` and `versionPatch` to update `versionCode` and `versionName`.
- Update `package-lock.json` using command below

```
npm i
```


# Create the release build.
- Create the apk build.

```
npm run android-build-apk
```

- Uninstall the app from device (from work profile as well if available). Connect the device using USB.
- Install the apk file onto device

```
adb -s <device_name> install android/app/build/outputs/apk/release/app-release.apk
```

- Complete the sanity testing and capture the screenshots.
- Update the screenshots in the README.
- Capture the home screen screenshot on emulator with Nexus_7_API_33.
- Capture the home screen screenshot on emulator with Nexus_10_API_33.
- Create the release build (aab build).

```
npm run android-build
```
- Create a [release on Github](https://github.com/night-fury-rider/react-native-template/releases). Use [Github filter](https://github.com/night-fury-rider/react-native-template/compare/v0.0.1...main) for extracting data for release notes.
Upload `.apk` file as part of the release.