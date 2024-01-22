If not, read the official Apple documentation [here](https://help.apple.com/xcode/mac/current/#/dev154b28f09)

Secondly, I assume you know how to use this certificate and profile to build and sign your flutter application locally. If not, [see](https://docs.flutter.dev/deployment/ios#create-a-build-archive-with-xcode).

I started with [this page](https://docs.github.com/en/actions/deployment/deploying-xcode-applications/installing-an-apple-certificate-on-macos-runners-for-xcode-development).

The documentation of GitHub tells you to include your iOS distribution certificate and provisioning profile as base64 string to you GitHub secrets. I entered the following entries in our “GitHub Actions secrets”:

* `APPSTORE_CERT_BASE64`: Base64 string of the iOS certificate p12 file.
* `APPSTORE_CERT_PASSWORD`: Certificate password.
* `MOBILEPROVISION_BASE64`: The iOS provisioning profile you want to use.

We will use these entries to install the certificate and provisioning profile in your workflow runner.

Next, create a new workflow file and use the information from GitHub and your secrets to get something like this:
```
name: "[DEV] Build and Publish iOS"
on: workflow_dispatch
    
jobs:
  build:
    runs-on: macos-latest
    steps:
      # Checks-out our repository under $GITHUB_WORKSPACE, so our job can access it
      - name: Checkout repository
        uses: actions/checkout@v2

      # Install the Apple certificate and provisioning profile 
      - name: Install the Apple certificate and provisioning profile
        env:
          BUILD_CERTIFICATE_BASE64: ${{ secrets.APPSTORE_CERT_BASE64 }}
          P12_PASSWORD: ${{ secrets.APPSTORE_CERT_PASSWORD }}
          BUILD_PROVISION_PROFILE_BASE64: ${{ secrets.MOBILEPROVISION_BASE64 }}
          KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
        run: |
          # create variables
          CERTIFICATE_PATH=$RUNNER_TEMP/build_certificate.p12
          PP_PATH=$RUNNER_TEMP/build_pp.mobileprovision
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          # import certificate and provisioning profile from secrets
          echo -n "$BUILD_CERTIFICATE_BASE64" | base64 --decode --output $CERTIFICATE_PATH
          echo -n "$BUILD_PROVISION_PROFILE_BASE64" | base64 --decode --output $PP_PATH
          # create temporary keychain
          security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          # import certificate to keychain
          security import $CERTIFICATE_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security list-keychain -d user -s $KEYCHAIN_PATH
          # apply provisioning profile
          mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
          cp $PP_PATH ~/Library/MobileDevice/Provisioning\ Profiles
      # Install flutter
      - name: Flutter get
        uses: subosito/flutter-action@v1
        with:
          flutter-version: '2.10.1'

      # !!!
      # Build and Sign your application here
      # !!

      # Important! Cleanup: remove the certificate and provisioning profile from the runner!
      - name: Clean up keychain and provisioning profile
        if: ${{ always() }}
        run: |
          security delete-keychain $RUNNER_TEMP/app-signing.keychain-db
          rm ~/Library/MobileDevice/Provisioning\ Profiles/build_pp.mobileprovision
```
This script will install the certificate and provisioning profile on the workflow runner so they can be used by Flutter to sign your application.

**Important!** Do not forget to add the cleanup step with the `if: ${{ always() }}` condition. This removes the certificates from the workflow runner regardless if the earlier steps fail. That way your certificate and profile will not be at risk.

Now we need a way to build and sign our Flutter iOS application. We know how to this locally from the official documentation: https://docs.flutter.dev/deployment/ios#create-a-build-archive-with-xcode
What is not (yet) mentioned in the documentation, you can build and sign an ipa file with just one command:
```
flutter build ipa — export-options-plist=absolute/path/to/ExportOptions.plist
```

The `ExportOptions.plist` file is generated the first time you build and sign your application locally via Flutter CLI and Xcode in the same folder as where your ipa is created.
```
flutter build ipa --export-options-plist=absolute/path/to/ExportOptions.plist
```
Everything is explained [here](https://flutter.dev/docs/deployment/ios#create-a-build-archive-with-xcode).

Further investigation shows that if you’ve set up your Xcode project correctly even the `export-options-plist` is obsolete. See the message of this merged pull request in the flutter repo: https://github.com/flutter/flutter/pull/97243
The second takeaway of this article: when using open source frameworks, even the official documentation is sometimes out-of-date. Searching through GitHub issue discussions and pull request can get you a little further. The PR above is merged the 2nd of February 2022, so I expect the documentation to be updated soon.
Using `export-options-plist` gives us the option to configure the build type, certificate and provisioning profile. Therefore, I will use the method with the `ExportOptions.plist` file.
Assuming your `ExportOptions.plist` is located at:
```
{flutter_root}\ios\Runner\ExportOptions.plist
```
We can now build and sign our iOS app with this command:
```
flutter build ipa — release — export-options-plist=ios/Runner/ExportOptions.plist
```

We’ll add a step to upload the .ipa file as GitHub artifact and a “release” job to upload the file to FireBase App Distribution to come to the final workflow yaml file below:
```
name: "[DEV] Build and Publish iOS"
on: workflow_dispatch
    
jobs:
  # Build job
  build:
    runs-on: macos-latest
    steps:
      # Checks-out our repository under $GITHUB_WORKSPACE, so our job can access it
      - name: Checkout repository
        uses: actions/checkout@v2

      # Install the Apple certificate and provisioning profile 
      - name: Install the Apple certificate and provisioning profile
        env:
          BUILD_CERTIFICATE_BASE64: ${{ secrets.APPSTORE_CERT_BASE64 }}
          P12_PASSWORD: ${{ secrets.APPSTORE_CERT_PASSWORD }}
          BUILD_PROVISION_PROFILE_BASE64: ${{ secrets.MOBILEPROVISION_BASE64 }}
          KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
        run: |
          # create variables
          CERTIFICATE_PATH=$RUNNER_TEMP/build_certificate.p12
          PP_PATH=$RUNNER_TEMP/build_pp.mobileprovision
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          # import certificate and provisioning profile from secrets
          echo -n "$BUILD_CERTIFICATE_BASE64" | base64 --decode --output $CERTIFICATE_PATH
          echo -n "$BUILD_PROVISION_PROFILE_BASE64" | base64 --decode --output $PP_PATH
          # create temporary keychain
          security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          # import certificate to keychain
          security import $CERTIFICATE_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security list-keychain -d user -s $KEYCHAIN_PATH
          # apply provisioning profile
          mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
          cp $PP_PATH ~/Library/MobileDevice/Provisioning\ Profiles
      # Install flutter
      - name: Flutter get
        uses: subosito/flutter-action@v1
        with:
          flutter-version: '2.10.1'

      # Install your project's dependencies
      - run: flutter pub get

      # Build and sign the ipa using a single flutter command
      - name: Building IPA
        run: flutter build ipa --release --export-options-plist=ios/Runner/ExportOptions.plist
          
      # Collect the file and upload as artifact         
      - name: collect ipa artifacts
        uses: actions/upload-artifact@v2
        with:
         name: release-ipa
         # Path to the release files
         path: build/ios/ipa/*.ipa

      # Important! Cleanup: remove the certificate and provisioning profile from the runner!
      - name: Clean up keychain and provisioning profile
        if: ${{ always() }}
        run: |
          security delete-keychain $RUNNER_TEMP/app-signing.keychain-db
          rm ~/Library/MobileDevice/Provisioning\ Profiles/build_pp.mobileprovision
  # Release job, upload the ipa to Firebase App Distribution
  release:
    name: Release ipa to Firebase
    needs: [ build ]
    runs-on: ubuntu-latest
    steps:
    
    # Retrieve ipa file from GitHub artifacts
    - uses: actions/checkout@v2
    - name: Get release-ipa from artifacts
      uses: actions/download-artifact@v2
      with:
        name: release-ipa

    # Upload ipa file to Fiebase
    - name: Upload artifact to Firebase App Distribution
      uses: wzieba/Firebase-Distribution-Github-Action@v1
      with:
        appId: ${{secrets.FIREBASE_IOS_APP_ID}}
        token: ${{secrets.FIREBASE_TOKEN}}
        groups: ios-developers
        file: {your_app_name}.ipa
```
This is the only YAML necessary to build your Flutter applications automatically!

[ref](https://medium.com/team-rockstars-it/the-easiest-way-to-build-a-flutter-ios-app-using-github-actions-plus-a-key-takeaway-for-developers-48cf2ad7c72a)