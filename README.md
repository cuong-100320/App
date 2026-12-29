# Growth OS

## Tạo APK Android

Yêu cầu: Node.js 22 trở lên, Java 21 và Android SDK.

```sh
npm ci
npm run android:debug
```

APK debug được tạo tại `android/app/build/outputs/apk/debug/app-debug.apk`. Cài file APK lên thiết bị Android để dùng ứng dụng.

GitHub Actions cũng tự build APK khi push, mở pull request hoặc chạy workflow thủ công. Tải file `growth-os-debug-apk` trong mục **Artifacts** của lần chạy workflow. Đây là APK debug để cài thử, chưa được ký để phát hành lên Google Play.
