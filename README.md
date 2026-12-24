# DTS Media

**Your Media. Your Way.**

An independent, lightweight Emby-compatible client for Android and Amazon Fire TV.

**Public edition:** v1.0.7  
**Distribution:** Public source code and prebuilt APK releases  
**Platform:** Android, Android TV and compatible Fire TV devices

## About DTS Media

DTS Media is designed to make accessing an existing Emby media server straightforward, particularly on televisions controlled by a remote. It focuses on playback stability, efficient resource usage, clear navigation and compatibility with a range of Android devices.

DTS Media is a client application, not a media provider. It does not host or supply movies, television programmes, subscriptions or server accounts. You must have authorised access to a compatible Emby server.

## Why DTS Media was created

The project began as a personal solution to playback instability, inconsistent resume tracking and compatibility difficulties on television streaming devices. It has since evolved into a publicly accessible, configurable media client.

The project's goals are to:

- Provide reliable playback and a responsive television-friendly interface.
- Support older compatible Android hardware where possible.
- Reduce unnecessary server-side transcoding.
- Make large media libraries easier to navigate.
- Synchronise playback progress with the user's Emby server.
- Improve the appearance of lower-resolution SDR video.
- Allow independent inspection of the application source.

## Features

- Native Android Media3 playback, with optional external VLC playback.
- Configurable Emby server address, including custom ports and reverse proxy paths.
- Local Emby account and Emby Connect authentication.
- Continue Watching and playback-progress synchronisation.
- Dynamic media libraries and recently added content.
- Category-specific search and left-hand A–Z navigation.
- Subtitle and closed-caption controls.
- Low-resolution picture enhancement with Off, Auto and Enhanced modes.
- Fire TV and Android TV remote navigation.
- Locally saved settings and optional encrypted remembered credentials.

External VLC must be installed separately. Playback-position synchronisation with VLC depends on the information returned by the external player.

## What's new in v1.0.7 — Public Edition

- The login screen starts without a predefined server on a fresh installation.
- Users can enter their own server details or sign in through Emby Connect.
- Added **Sign out / Change server**.
- Server addresses are validated and HTTPS is preferred.
- Unencrypted HTTP requires an explicit opt-in.
- Remembered passwords are protected using Android Keystore.
- Removed server-specific addresses, preferences and home-screen rules from the previous personal edition.
- Removed the built-in GitHub APK updater and its package-installation permission. Public edition updates are supplied through the chosen distribution channel.

Existing media browsing, category search, left-hand alphabetical navigation, playback controls, synchronisation and picture enhancement are retained.

## Getting started

### Install the app

1. Open the repository's **Releases** tab.
2. Download the signed public-edition APK from the appropriate release, when available.
3. Install it on a compatible device following that device's normal installation process.
4. Open DTS Media.

Store availability and device compatibility may vary. Check the release notes for tested devices and known issues.

### Connect to your Emby server

Choose one of the following sign-in methods.

**Direct server login**

1. Enter the full address of your own Emby server, including the port or reverse proxy path if necessary.
2. Enter your Emby username and password.
3. Optionally select **Remember me**.
4. Sign in.

Example addresses (illustrative only):

- HTTPS: `https://media.example.com`
- Local HTTP: `http://192.168.1.10:8096`

Use HTTPS wherever possible, with a valid certificate. Enable **Allow unencrypted HTTP** only for a trusted network when HTTPS is not available. HTTP does not encrypt credentials or media traffic.

**Emby Connect**

1. Select **Sign in with Emby Connect**.
2. Enter your Emby Connect credentials.
3. Sign in to access a linked server.

To use a different account or server, open **Options → Sign out / Change server**.

Users upgrading from an older release need to enter their sign-in details again. The public edition does not reuse legacy plaintext saved passwords.

## Picture enhancement

The optional low-resolution picture enhancement feature applies local GPU-assisted colour and contrast processing to eligible SDR content.

| Mode | Behaviour |
| --- | --- |
| Off | Uses original video rendering. |
| Auto | Applies a mild enhancement. |
| Enhanced | Applies stronger colour and contrast enhancement. |

The enhancement is designed for eligible SD and 720p material. Detected HDR, wide-gamut and higher-resolution content, and unsupported devices, use the original rendering path. The default is Off.

This is an HDR-like visual effect, not a conversion to genuine HDR or native 4K. Enhancement is performed on the client without requiring additional server-side transcoding for that effect.

## Build from source

The public source archive contains the Android Studio project, application resources, build configuration and JVM smoke tests.

1. Download and extract the public source archive from Releases, or clone the repository if the project files are committed directly.
2. Open the project folder containing `settings.gradle` in Android Studio.
3. Install the required Android SDK and synchronise Gradle.
4. Build a debug APK for development, or generate a signed release APK using your own signing key.

| Build property | Value |
| --- | --- |
| Version name | 1.0.7 |
| Version code | 45 |
| Application ID | `media.dts.v048` |
| Minimum Android API | 23 |
| Compile / target SDK | 36 |

An existing installation can only be updated in place by a compatible build signed with the same signing key. The public archive does not contain private signing keys or credentials.

JVM smoke tests can be run from the project root on a system with JDK 17 or later:

```sh
sh tools/checks/run.sh
```

These cover server URL validation, playback reporting, library browsing and picture-enhancement logic. They are not a substitute for an Android build, installation test or independent security review.

## Privacy and security

The public edition is designed to communicate with the server selected by the user and, when selected, the Emby Connect service.

- No predefined private server address or embedded account credentials.
- No intentional advertising frameworks or third-party analytics SDKs.
- No intentional keylogging, cryptocurrency mining or background surveillance functionality.
- Optional remembered passwords are encrypted using Android Keystore.
- Playback progress and watched status are sent to the user's Emby server as part of normal client functionality.
- Diagnostic logging supports troubleshooting.
- Direct internet access is required for server communication.

The Emby server and any external playback application have their own settings, logs and privacy practices. The publicly available source is provided for independent inspection; this is not a claim of a completed security audit.

Never include passwords, access tokens, signing keys or other sensitive information in public bug reports.

## Feedback and support

Constructive feedback, bug reports and responsible security disclosures are welcome. When reporting an issue, include the app version, device model, Android or Fire OS version, steps to reproduce and relevant redacted diagnostics.

This repository is for the independently developed public DTS Media client. For server-specific account or content issues, contact your server administrator.

## Source availability and licensing

The public source is available for inspection and evaluation. Refer to the repository's license, if one is supplied, for terms relating to copying, modification and redistribution. Third-party dependencies remain subject to their respective licenses.

## Disclaimer

DTS Media is an unofficial third-party client. It is not affiliated with, sponsored by or endorsed by Emby LLC, Google or Amazon. Emby, Android, Amazon Fire TV and VLC are identified for compatibility purposes.

Users are responsible for ensuring they have permission to access and play media through their chosen servers.

---

**DTS Media — Your Media. Your Way.**
