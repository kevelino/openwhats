# OpenWhats

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/openwhats)
[![Get it from the Snap Store](https://snapcraft.io/en/light/install.svg)](https://snapcraft.io/openwhats)
[![openwhats](https://snapcraft.io/openwhats/badge.svg)](https://snapcraft.io/openwhats)

A simple, lightweight, and unofficial WhatsApp desktop wrapper for Linux built with [Electron](https://www.electronjs.org/).

## Features

- **Linux Packages**: Builds AppImage, Debian package, and Snap artifacts through electron-builder.
- **Context Menu**: Full support for right-click copy, paste, and save image functionality.
- **Window State Keeper**: Remembers your window size and position between sessions.
- **Bypass Blocks**: Utilizes a custom User-Agent to bypass WhatsApp Web's browser restrictions.
- **Privacy Blur**: Blurs WhatsApp Web when the app window loses focus.
- **Tray Menu**: Provides quick access to show OpenWhats, settings, downloads, or quit the app.
- **Auto Updates**: Checks for published updates with `electron-updater`.
- **App Lock**: Optional passcode lock (enable from Settings) that covers the window on hide/idle/start.
- **Downloads Manager**: Tracks downloads and sorts them into per-chat folders under `~/WhatsApp_Media`.

## Installation

Go to the [Releases](https://github.com/kevelino/openwhats/releases) page and download the appropriate package for your Linux distribution.

### Debian / Ubuntu / Linux Mint (.deb)
```bash
VERSION=VERSION_NUMBER # Replace with the version shown on the release page
sudo dpkg -i "openwhats_${VERSION}_amd64.deb"
sudo apt-get install -f # To resolve any missing dependencies
```

### Snap Package (.snap)
```bash
VERSION=VERSION_NUMBER # Replace with the version shown on the release page
sudo snap install "openwhats_${VERSION}_amd64.snap" --dangerous
```

### Universal AppImage (.AppImage)
```bash
VERSION=VERSION_NUMBER # Replace with the version shown on the release page
chmod +x "openwhats_${VERSION}_x86_64.AppImage"
"./openwhats_${VERSION}_x86_64.AppImage"
```

### RPM Package (.rpm) (Fedora / RHEL / openSUSE)
```bash
VERSION=VERSION_NUMBER # Replace with the version shown on the release page
sudo rpm -i "openwhats_${VERSION}_x86_64.rpm"
# or
sudo dnf install "./openwhats_${VERSION}_x86_64.rpm"
```

## Development

To run this application locally, you will need [Node.js](https://nodejs.org/) installed on your machine.

1. Clone the repository:
   ```bash
   git clone https://github.com/kevelino/openwhats.git
   cd openwhats
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the application:
   ```bash
   npm start
   ```

## Building

To build the application for your local machine, run:

```bash
npm run build
```

This will create the executables in the `dist` directory.

## Publishing a Release

`npm run release` builds the AppImage, Debian (`.deb`), and RPM (`.rpm`) packages locally without uploading them. To publish a release, update the version in `package.json` and synchronize `package-lock.json`, commit and push the changes to `kevelino/openwhats`, then create and push a tag matching the package version:

```bash
git tag v<version>
git push <remote-pointing-to-kevelino-openwhats> HEAD
git push <remote-pointing-to-kevelino-openwhats> v<version>
```

GitHub Actions checks that the pushed tag matches the version in `package.json`, then publishes those three packages to GitHub Releases using its `GITHUB_TOKEN`. No personal access token or local upload is needed. Snap Store publishing remains a separate manual process.

## License

This project is licensed under the [MIT License](LICENSE).
