# Life Quest

A desktop quest tracker that turns studying and work into an RPG: finish quests, earn XP, level up
and grow skills based on how you actually work.

## Download

| Your computer | File |
|---|---|
| Windows 10 or 11 | [LifeQuest-Windows.exe](https://github.com/AddarioBach/Life-Quest/releases/latest/download/LifeQuest-Windows.exe) |
| Mac with an M chip | [LifeQuest-Mac-M.zip](https://github.com/AddarioBach/Life-Quest/releases/latest/download/LifeQuest-Mac-M.zip) |
| Mac with an Intel chip | [LifeQuest-Mac-Intel.zip](https://github.com/AddarioBach/Life-Quest/releases/latest/download/LifeQuest-Mac-Intel.zip) |
| Linux (64-bit Intel/AMD) | [LifeQuest-Linux.tar.gz](https://github.com/AddarioBach/Life-Quest/releases/latest/download/LifeQuest-Linux.tar.gz) |

Not sure which Mac you have? Apple menu → About This Mac.

## Start it

The first time, Windows and Mac warn that the app comes from an unknown developer, because it isn't
signed with a paid certificate.

- **Windows:** double-click the file. At "Windows protected your PC", choose **More info → Run anyway**.
- **Mac:** double-click the zip, move LifeQuest to Applications and open it. When it is blocked, go to
  **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.
- **Linux:** unpack it and start `LifeQuest` in the folder:

  ```bash
  tar -xzf LifeQuest-Linux.tar.gz
  ./LifeQuest/LifeQuest
  ```

  If no window appears on Ubuntu or Debian: `sudo apt install libxcb-cursor0`.

## Update

When there is a new version, a link to this page appears at the bottom of the game (from version 1.1).

Close the game, download the new version the same way and replace the old one. Your progress is kept.

## Your progress

It is stored on your own computer only, outside the app, with backups in a `backups` folder beside it:

- Windows: `%APPDATA%\LifeQuest`
- Mac: `~/Library/Application Support/LifeQuest`
- Linux: `~/.local/share/LifeQuest`

To move to another computer, close the game and copy `quests.db` from that folder.

## Licences

The Linux version uses [Qt](https://www.qt.io) and [PySide6](https://doc.qt.io/qtforpython-6/) under the
[LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html). Their files are in the `_internal` folder and can be replaced.
The fonts are under the Open Font License.
