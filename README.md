# ALAMIN-WIFI-ZONE
ALAMIN WIFI ZONE Android Application
workflows:
  android-build:
    name: ALAMIN WIFI ZONE APK
    max_build_duration: 60
    environment:
      java: 17
    scripts:
      - name: Build Android APK
        script: |
          unzip -o ALAMIN_WIFI_ZONE_Android_Project.zip -d source
          cd source/AlaminWifiZone
          gradle assembleDebug
    artifacts:
      - source/AlaminWifiZone/app/build/outputs/apk/debug/*.apk
