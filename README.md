# IKON releases

The download links below always serve the newest version of each IKON product. Each product's
release here holds its current version and its release notes.

## IKON Desktop

The app that sets up a computer for building IKON apps, in IKON Studio or with coding agents on that
computer. It installs the `ikon` tool and the coding agents, signs you in to each and connects Studio
to them.

- [Windows](https://api.ikonai.com/releases/ikon-desktop/latest/IKON-Desktop-windows-x64-setup.exe)
- [macOS](https://api.ikonai.com/releases/ikon-desktop/latest/IKON-Desktop-macos-universal.dmg)
- Linux: [deb](https://api.ikonai.com/releases/ikon-desktop/latest/IKON-Desktop-linux-amd64.deb), [rpm](https://api.ikonai.com/releases/ikon-desktop/latest/IKON-Desktop-linux-x86_64.rpm)

## IKON Station

An agent-first desktop IDE. Coding agents (Claude Code, Codex and others) write all the code, each
in a terminal tab of its own, and you review their changes and manage version control in the app.

- [Windows](https://api.ikonai.com/releases/ikon-station/latest/IKON-Station-windows-x64-setup.exe)
- [macOS](https://api.ikonai.com/releases/ikon-station/latest/IKON-Station-macos-universal.dmg)
- [Linux AppImage](https://api.ikonai.com/releases/ikon-station/latest/IKON-Station-linux-x86_64.AppImage)

## IKON tool

The `ikon` command-line tool, which creates, runs and deploys IKON apps.

```powershell
irm https://ikonai.com/install.ps1 | iex       # Windows
```

```bash
curl -fsSL https://ikonai.com/install.sh | bash   # macOS and Linux
```

The script also installs what the tool needs, such as .NET, Node.js and Git.

## IKON C# SDK

Connects a .NET 10 or .NET Standard 2.1 program, Unity included, to an IKON app.

```bash
dotnet add package Ikon.Sdk
```

[Download](https://api.ikonai.com/releases/ikon-sdk-dotnet/latest/IKON-DotNet-SDK.zip) the
packages instead: one zip per target framework.

Each framework's zip holds the compiled SDK and its source, in `source/Ikon.Sdk/`.

## IKON TypeScript SDK

Connects a browser or Node.js program to an IKON app.

```bash
npm install @ikonai/sdk @ikonai/sdk-libopus
```

[Download](https://api.ikonai.com/releases/ikon-sdk-typescript/latest/IKON-TypeScript-SDK.zip)
the packages instead: the npm tarballs of `@ikonai/sdk`, `@ikonai/sdk-ui`, `@ikonai/sdk-react-ui`,
`@ikonai/sdk-react-ui-standard` and `@ikonai/sdk-libopus`.

## IKON C++ SDK

Connects a C++17 program, from a desktop tool to firmware on a microcontroller, to an IKON app. It
is headers only, and the [download](https://api.ikonai.com/releases/ikon-sdk-cpp/latest/IKON-Cpp-SDK.zip)
is a CMake package.

```cmake
cmake_minimum_required(VERSION 3.18...3.31)
include(FetchContent)
FetchContent_Declare(ikon_sdk URL https://api.ikonai.com/releases/ikon-sdk-cpp/latest/IKON-Cpp-SDK.zip)
FetchContent_MakeAvailable(ikon_sdk)
```

## IKON Dart SDK

Builds native Flutter frontends for IKON apps.

```bash
flutter pub add ikon_sdk
```

[Download](https://api.ikonai.com/releases/ikon-sdk-dart/latest/IKON-Dart-SDK.tar.gz) the
package instead.

## IKON Rust SDK

Connects a Rust program on tokio, such as a device, a bot or a service, to an IKON app.

```bash
cargo add ikon-sdk
```

[Download](https://api.ikonai.com/releases/ikon-sdk-rust/latest/IKON-Rust-SDK.zip) the crates
instead: `ikon-sdk`, `ikon-protocol` and `ikon-teleport`.

## A specific version

Replace `latest` with a version number, such as
`https://api.ikonai.com/releases/ikon-sdk-cpp/2.22.0/IKON-Cpp-SDK.zip`. Each product's release
notes are at `https://api.ikonai.com/releases/<product>/notes`, such as
`https://api.ikonai.com/releases/ikon-sdk-cpp/notes`.
