# Installation

Noise Next needs no installation and no extra libraries. Download the package for your system from the **Releases** page.

## Windows (10 and 11)

1. Unzip `noisenext-<version>-windows-x64.zip` into any folder.
2. Connect the FT-891 by USB. In **Device Manager → Ports (COM & LPT)** two *Silicon Labs CP210x* ports appear. The **Enhanced COM Port** is the CAT port; note its number (for example `COM3`).
   If the ports are missing, install the CP210x driver from Yaesu or Silicon Labs.
3. Start `noisenext.exe` once and close it. This creates the settings file `%APPDATA%\noisenext\noisenext.conf`.
4. Open the settings file in Notepad and set:
   ```
   port=COM3
   baud=38400
   ```
   `baud` must match the radio's menu **05-06 CAT RATE**.
5. Start the program again.

Windows SmartScreen may warn on the first start because the program is not signed: click **More info → Run anyway**.

## Linux

```
tar xzf noisenext-<version>-linux-x86_64.tar.gz
cd noisenext-<version>-linux-x86_64
./noisenext --demo      # try it without a radio
./noisenext
```

- The settings file is `~/.config/noisenext/noisenext.conf`.
- The FT-891's Enhanced port is usually `/dev/ttyUSB0`.
- Your user must be in the `dialout` group to use the serial port:
  ```
  sudo usermod -aG dialout $USER
  ```
  Then log out and in again.

## Radio settings

Menu **05-06 CAT RATE** must be the same as `baud=` in the settings file (the default of Noise Next is 38400).

## Building from source

```
sudo apt install build-essential libx11-dev       # Linux
make

sudo apt install mingw-w64 zip                    # Windows, cross-compiled on Ubuntu
make windows
```

With Hamlib support (Linux only): see [[Hamlib]].