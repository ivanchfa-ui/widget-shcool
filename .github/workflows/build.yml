name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -q SchoolBellWidget_project.zip
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: gradle assembleDebug --no-daemon
        working-directory: SchoolBellWidget
      - uses: actions/upload-artifact@v4
        with:
          name: SchoolBellWidget-apk
          path: SchoolBellWidget/app/build/outputs/apk/debug/*.apk
