name: APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: unzip TreinoIA.zip
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 21
      - run: |
          cd treinoia
          npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/local-notifications
          npx cap add android
          npx cap sync
          cd android
          ./gradlew assembleDebug
      - uses: actions/upload-artifact@v6
        with:
          name: TreinoIA-apk
          path: treinoia/android/app/build/outputs/apk/debug/app-debug.apk
