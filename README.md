# ClixsTrap

`ClixsTrap` is a Windows Roblox launcher fork built from Bloxstrap and tuned around one goal: better competitive performance with less setup.

It keeps the solid Bloxstrap base, then adds a more FPS-focused direction with quick performance presets, easy FastFlag controls, and a cleaner path for players who just want Roblox to feel smoother.

## What It Does

- Launches and manages Roblox through a custom Windows bootstrapper
- Adds one-click `Balanced` and `Competitive` performance presets
- Lets you change FPS-related FastFlags without digging through config files
- Supports Roblox mods, launch customization, Discord Rich Presence, and shortcuts
- Gives you a self-contained Windows release build for easier distribution

## Current Status

`ClixsTrap` is already buildable and publishable from this repo.

Latest local production artifact:
- [ClixsTrap-win-x64.zip](./dist/ClixsTrap-win-x64.zip)

Main executable inside the release folder:
- [ClixsTrap.exe](./dist/win-x64/ClixsTrap.exe)

## Installation

1. Download the latest `ClixsTrap-win-x64.zip` from the GitHub release page.
2. Extract the zip to a folder.
3. Run `ClixsTrap.exe`.
4. Open settings and choose either `Balanced` or `Competitive` under the performance section.

## Performance Presets

### Balanced

- Targets a smoother general experience
- Uses a `240` FPS cap preset
- Keeps slightly better visual quality

### Competitive

- Targets lower visual overhead and faster responsiveness
- Uses a `360` FPS cap preset
- Pushes texture quality lower for maximum performance focus

## Is It Safe?

The project is open source, so the code can be reviewed directly in this repository.

Like Bloxstrap, this is a launcher and bootstrapper, not a Roblox exploit. That said, this is still a third-party tool, and you should only download builds from this repository or releases you control.

## Built With

- C#
- WPF
- [WPF UI](https://github.com/lepoco/wpfui)
- Original upstream base: [bloxstraplabs/bloxstrap](https://github.com/bloxstraplabs/bloxstrap)

## Building From Source

This repo currently publishes successfully as a Windows `win-x64` release build.

Example publish command:

```powershell
dotnet publish .\Bloxstrap\Bloxstrap.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=false `
  -p:PublishReadyToRun=false `
  -p:UseAppHost=true `
  -o .\dist\win-x64 `
  --source https://api.nuget.org/v3/index.json
```

## Roadmap

- Custom `ClixsTrap` branding and icons
- Cleaner installer flow
- Better screenshots and release notes
- Signed production builds
- More competitive preset tuning

## Credit

`ClixsTrap` is based on the open-source Bloxstrap project. Big credit goes to the original Bloxstrap contributors for the launcher foundation this fork builds on.

Upstream:
- [bloxstraplabs/bloxstrap](https://github.com/bloxstraplabs/bloxstrap)

## License

This project inherits the repository license unless you change it explicitly.
