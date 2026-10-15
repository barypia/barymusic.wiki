# Windows installation

## Download

Download `BaryMusic-1.1-windows-x64.zip` from the [v1.1 release](https://github.com/barypia/barymusic/releases/tag/v1.1) and extract the archive.

Windows releases are built from the BaryMusic repository and published with an SHA-256 checksum.

## First launch

1. Double-click `Start BaryMusic`.
2. Choose a language.
3. Follow the prompts to configure the basic settings.

You can change these settings later by double-clicking `Change Settings`.

## Application data

Application data is stored outside the extracted application folder:

`%LOCALAPPDATA%\BaryMusic\`

The launcher automatically creates the server configuration file at:

`%LOCALAPPDATA%\BaryMusic\config\.env`

The listening address and port are set according to your choices during setup. You do not need to copy `server/.env.example` into the Windows release.