# MCP Gateway

Connect your Android phone to remote MCP servers once, and offer all their tools through one MCP endpoint on the
phone, to AI apps on the phone or on a computer.

## Features

- **Add remote servers** with no sign-in, an API-key header, or OAuth sign-in, over Streamable HTTP or legacy SSE.
  Test the connection before saving, and turn on read-only mode per server.
- **Catalog:** suggested servers and a search of the official MCP Registry.
- **One endpoint** for AI apps on the phone, or on a computer over Wi‑Fi, USB or VPN, protected by an access token.
- **Activity** shows each tool call as it happens, with its inputs, server and any error, and the requests the gateway
  refused.
- **Help** in the app explains setup and each feature.

## Privacy

No account, ads or analytics; nothing goes to the developer. Header values, sign-in tokens and the access token are
stored encrypted on the phone. Activity is kept in memory only: each call's inputs, with those values hidden, and its
response only while **Keep responses in Activity** is on (off by default). Each release attaches that version's
privacy policy.

## Install

Needs Android 8.0 or later. Download `mcp-gateway-<version>.apk` from the [latest release](../../releases/latest) and open
it on your phone. Android asks once to allow installs from your browser or file manager. Updates install over the
top and keep your settings.

## Check the download

Each release lists the APK's SHA-256 and has it as a `.apk.sha256` file. Every release is signed with the
certificate whose SHA-256 is:

```
2605862362a880d643f793e97873bd40d2dee7abe15e3220b4e01110176fdbb1
```

```bash
sha256sum -c mcp-gateway-<version>.apk.sha256
apksigner verify --print-certs mcp-gateway-<version>.apk   # compare the certificate SHA-256
```

This repository holds releases only.
