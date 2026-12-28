# SanviGram

<p align="center">
  <img src="TMessagesProj/src/main/res/drawable-nodpi/sanvi_icon.webp" alt="SanviGram app icon" width="180" />
</p>

SanviGram is an independent Android messaging client based on [AyuGram4A](https://github.com/AyuGram/AyuGram4A), itself based on exteraGram and Telegram.

## Project identity

- App name: **SanviGram**
- Android application ID: `com.sanvigram.messenger`
- Upstream base: AyuGram4A (`rewrite` branch)
- Planned visual identity: soft baby-pink accents with a light interface and rose accents in dark mode.

## Build status

This repository contains the upstream source plus initial SanviGram branding changes. It is **not yet a verified build**.

The upstream project documents additional setup before compiling:
- Complete the AyuGram-specific `AyuMessageUtils` and `AyuHistoryHook` implementation required by upstream.
- Ensure the proprietary AyuGram submodule is accessible and initialized.
- Provide a valid `google-services.json` for `com.sanvigram.messenger`.
- Create a local `API_KEYS` file with your own Telegram API ID/hash and Maps API key.
- Configure a release signing keystore and credentials locally or through protected CI secrets.

Do not commit API keys, Firebase config, signing files, passwords, or session data to this repository.

The upstream build command is:

```bash
./gradlew assembleAfatRelease
```

A successful build and install test are required before publishing an APK.

## Upstream credits and license

SanviGram retains the upstream project's license and notices. See [LICENSE](LICENSE) and the [AyuGram4A project](https://github.com/AyuGram/AyuGram4A) for upstream credits and source details.
