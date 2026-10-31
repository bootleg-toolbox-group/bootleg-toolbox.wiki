## Download and run

Download the file for your system from the [Releases page](https://github.com/bootleg-toolbox-group/bootleg-toolbox/releases). There is nothing to install.

**Windows.** Run `bootleg-toolbox.exe`. The program is not code-signed yet, so Windows SmartScreen may warn you the first time ("Windows protected your PC"). Click **More info**, then **Run anyway**.

**Linux.** Make the file executable, then run it:

```
chmod +x bootleg-toolbox && ./bootleg-toolbox
```

## Check your download

Each release lists the SHA-256 checksum of every file. To compare it with your download:

- Windows (PowerShell): `Get-FileHash .\bootleg-toolbox.exe -Algorithm SHA256`
- Linux: `sha256sum bootleg-toolbox`

Every release is also built by GitHub Actions with a build provenance attestation. With the GitHub CLI, you can check that a file really comes from this repository's build:

```
gh attestation verify bootleg-toolbox.exe --repo bootleg-toolbox-group/bootleg-toolbox
```

## First steps

![The empty window, ready for a drop](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/start.png?v=2)

Bootleg Toolbox is a single file: run it, and drop show folders or audio files on the window. A new drop replaces the list; hold **Ctrl** while dropping to add to it instead.

![The Add menu](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/add-menu.png)

The **Add** menu does the same from a file dialog: **Add folder…**, **Add files…** and **Add DVD…** (a `VIDEO_TS` folder). **Clear list** empties the list. Nothing on disk is touched by any of these.

Next: [The main window](The-Main-Window).
