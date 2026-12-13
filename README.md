# raja-ai
RAJA AI

name: Build RAJA AI APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: android-actions/setup-android@v3

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Extract project
        run: unzip -q RAJA_AI_Android_APK_Build_Ready.zip -d source

      - name: Build APK
        run: gradle -p source :app:assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: RAJA-AI-APK
          path: source/app/build/outputs/apk/debug/app-debug.apk

