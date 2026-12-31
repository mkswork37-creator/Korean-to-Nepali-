name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 21
      - run: unzip -o '*.zip'
      - run: sed -i '/getByName("debugConfig")/d' app/build.gradle.kts
      - run: bash gradlew assembleDebug
      - uses: actions/upload-artifact@v6
        with:
          name: korepali-apk
          path: app/build/outputs/apk/debug/app-debug.apk
