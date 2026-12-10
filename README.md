# beAI

beAI is an Android AI chat app where you bring your own API key. Conversations,
memories and keys stay on your phone: there is no beAI account, server or
cloud sync. Requests go straight from the app to the provider you choose
(OpenAI-compatible, Anthropic or Gemini).

This repository only publishes the signed APKs. The source code is not public.

## Download

Get `beai-<version>-release.apk` from the [latest release](../../releases/latest)
and open it on your phone. Android asks once to allow installs from your browser
or file manager.

- Android 8.0 (API 26) or newer
- arm64 phones, plus x86_64 for emulators
- Later releases install over earlier ones and keep your data

## Check the download

Each release comes with `SHA256SUMS`:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Every release is signed with the same key. Its certificate's SHA-256 fingerprint is:

```
94:7C:3F:84:FB:41:C7:F9:A2:43:7D:0D:A5:D9:AC:01:E1:10:E7:6F:6C:63:0F:12:97:B9:FA:3E:45:26:5A:6C
```

Check it with `apksigner verify --print-certs beai-<version>-release.apk`.
Android also refuses an update signed with a different key.

## Problems and ideas

Open an [issue](../../issues).
