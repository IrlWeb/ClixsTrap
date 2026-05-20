# ClixsTrap

`ClixsTrap` is a Windows Roblox launcher fork built from Bloxstrap and tuned around one goal: better competitive performance with less setup.

It keeps the strong Bloxstrap base, then adds a more FPS-focused direction with quick performance presets, easier FastFlag tuning, and a cleaner setup for players who just want Roblox to feel smoother.

## Features

- Custom Roblox bootstrapper for Windows
- One-click `Balanced` and `Competitive` performance presets
- Built-in FastFlag controls for FPS tuning
- FPS counter toggle and FPS cap control
- Roblox mods, launch customization, shortcuts, and Discord Rich Presence

## Downloads

Do not download builds from the repository file tree.

Official builds for `ClixsTrap` should be uploaded to the GitHub `Releases` page as release assets:

- `ClixsTrap-win-x64.zip`

After downloading a release:

1. Extract the zip.
2. Open the extracted folder.
3. Run `ClixsTrap.exe`.

## Installation

1. Go to the latest GitHub release.
2. Download `ClixsTrap-win-x64.zip`.
3. Extract it anywhere on your PC.
4. Run `ClixsTrap.exe`.
5. Open settings and choose a performance preset.

## Performance Presets

### Balanced

- Aims for smoother general play
- Uses a `240` FPS cap preset
- Keeps slightly better visual quality

### Competitive

- Aims for lower visual overhead and faster responsiveness
- Uses a `360` FPS cap preset
- Pushes texture quality lower for stronger FPS-focused tuning

## Is It Safe?

This project is open source, so the code can be reviewed directly in this repository.

Like Bloxstrap, this is a launcher and bootstrapper, not a Roblox exploit. It is still a third-party tool, so users should only download builds from the GitHub releases for this project.

## Publishing On GitHub

GitHub is not a good place to store built binaries inside the repo itself.

Recommended setup:

- Push only the source code to the repository
- Keep `dist/` out of git
- Upload built zip files to GitHub `Releases`

Example release asset:

- `ClixsTrap-win-x64.zip`

## Building From Source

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

Then package the publish folder:

```powershell
Compress-Archive -Path .\dist\win-x64\* -DestinationPath .\dist\ClixsTrap-win-x64.zip -Force
```

## Built With

- C#
- WPF
- [WPF UI](https://github.com/lepoco/wpfui)
- Upstream base: [bloxstraplabs/bloxstrap](https://github.com/bloxstraplabs/bloxstrap)

## Roadmap

- Custom `ClixsTrap` branding and icons
- Cleaner installer flow
- Signed production builds
- Better screenshots and release notes
- More competitive preset tuning

## Credit

`ClixsTrap` is based on the open-source Bloxstrap project. Big credit goes to the original Bloxstrap contributors for the launcher foundation this fork builds on.

Upstream project:

- [bloxstraplabs/bloxstrap](https://github.com/bloxstraplabs/bloxstrap)

## License

This project currently follows the repository license unless you replace it with your own project license.
