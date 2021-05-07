<a id="content-top"></a>

<div align="center">

<!-- <img src=https://i.imgur.com/lf2KlyN.png height=200 /> -->
[<img src=https://i.imgur.com/7P0wvEh.png />](https://xemu.app)
<br /><br />

[![Download](https://img.shields.io/badge/Download-Windows-blue?logo=Windows)](https://github.com/mborgerson/xemu/releases/latest/download/xemu-win-release.zip)
[![Download](https://img.shields.io/badge/Download-macOS-blue?logo=Apple&logoColor=white)](https://github.com/mborgerson/xemu/releases/latest/download/xemu-macos-release.zip)
[![Download](https://img.shields.io/badge/Download-Ubuntu%20PPA-orange?logo=ubuntu&logoColor=white)](https://launchpad.net/~mborgerson/+archive/ubuntu/xemu)
<br />
[![Chat Badge](https://img.shields.io/badge/Chat-xemu%20Discord%20Server-7289DA?logo=Discord&logoColor=white)](https://discord.gg/ayyjsuM)
[![YouTube Badge](https://img.shields.io/badge/Videos-YouTube-red?logo=YouTube&logoColor=white)](https://www.youtube.com/channel/UCrT8NawDTt5gJnMMe9uUg-Q/featured)

</div>

Welcome! **xemu** is an open-source, cross-platform application that emulates the hardware of the [original Xbox](https://en.wikipedia.org/wiki/Xbox_(console)) game console, allowing users to play their Xbox games on Windows, macOS, and Linux systems.

This project is focused on making significant forward progress in terms of features, performance, stability, and user experience in Xbox emulation. This project is a continuation of the [XQEMU](https://xqemu.com) project and based on the excellent [QEMU](https://www.qemu.org/) full system emulator project.

Get the latest updates and chat with other users on the [xemu Discord Server](https://discord.gg/ayyjsuM)!

```diff
---------------------------------- DISCLAIMER ----------------------------------
This project is for educational purposes only, with the goal of researching and
understanding the inner-workings of the original Xbox and its games, and then
building a platform to play those legally purchased games.

This project does not exist to endorse or promote copyright infringement of any
kind. Developers work with legal backups of their own physical media and
encourage all users to do the same. Piracy is not tolerated on any communication
channel.
```

## Jump to your platform
* [Windows](#windows)
* [macOS](#macos)
* [Linux](#linux-ubuntu)

Download
--------
Downloads are available for Windows, macOS, and Ubuntu. Please see below for how to get started. If you have questions, join the Discord server above!

### Windows

[![Download](https://img.shields.io/badge/Download-Windows-blue?logo=Windows&logoColor=white)](https://github.com/mborgerson/xemu/releases/latest/download/xemu-win-release.zip)

The latest pre-built release version is recommended. Simply download the release for Windows, extract the archive, and launch xemuw.exe.

Continue to [Getting Started](#getting-started).

#### Building from Source
If you would like to build from source, you can do so by downloading the [MSYS2 environment](https://www.msys2.org/). After installing MSYS2, you'll need to launch **"MSYS2 MinGW 64-bit"**, otherwise, you may see build failures for missing 'cc'.

```bash
pacman --needed --noconfirm -S git make \
        mingw-w64-x86_64-gcc \
        mingw-w64-x86_64-glib2 \
        mingw-w64-x86_64-libepoxy \
        mingw-w64-x86_64-libtool \
        mingw-w64-x86_64-pixman \
        mingw-w64-x86_64-pkg-config \
        mingw-w64-x86_64-SDL2 \
        mingw-w64-x86_64-libsamplerate \
        mingw-w64-x86_64-ninja \
        mingw-w64-x86_64-diffutils \
        python3
git clone https://github.com/mborgerson/xemu.git
cd xemu
./build.sh
```

### macOS

[![Download](https://img.shields.io/badge/Download-macOS-blue?logo=Apple&logoColor=white)](https://github.com/mborgerson/xemu/releases/latest/download/xemu-macos-release.zip)

**Note:** The above download is for x86-64 macOS only. Apple M1 support is coming soon.

The latest pre-built release version is recommended. Simply download the release for macOS, extract the archive, then run the application (optionally drag the *xemu* app to your Applications folder). Because the app is not signed, you will need to right-click, or hold the <kbd>control</kbd> key and click, on the app and in the context menu that appears select <kbd>Open</kbd> on first launch.

Continue to [Getting Started](#getting-started).

#### Building from Source
If you would like to build from source, you can do so by first installing the [Homebrew package manager](https://brew.sh/) and building with:

```bash
brew update
brew install glib pixman sdl2 libepoxy coreutils pkg-config dylibbundler libsamplerate ninja
git clone https://github.com/mborgerson/xemu.git
cd xemu
./build.sh
```

### Linux (Ubuntu)

[![Download](https://img.shields.io/badge/Download-Ubuntu%20PPA-orange?logo=ubuntu&logoColor=white)](https://launchpad.net/~mborgerson/+archive/ubuntu/xemu)

Users running recent versions of Ubuntu (18.04 and newer) are recommended to install through the daily build PPA repository. At the command line, run the following:

```bash
sudo add-apt-repository ppa:mborgerson/xemu
sudo apt update
sudo apt install xemu
```

You can now launch xemu through your typical launcher, or by typing `xemu` at the command line.

Continue to [Getting Started](#getting-started).

#### Building from Source

If you are not using Ubuntu, or would prefer to build from source, you can do so with:

```bash
sudo apt update
sudo apt install build-essential libsdl2-dev libepoxy-dev libpixman-1-dev libgtk-3-dev libssl-dev libsamplerate0-dev ninja-build
git clone https://github.com/mborgerson/xemu.git
cd xemu
./build.sh
```

Getting Started
---------------
xemu is a low-level, full-system emulator which emulates the actual hardware of
the Xbox; this means that in order to actually run xemu, you must have a copy
of the stuff that a real Xbox needs when it turns on:

1. [The MCPX Boot ROM image](#mcpx-boot-rom-image)
2. [The flash ROM image (aka *BIOS*)](#flash-rom-image-aka-bioskernel)
3. [A properly-formatted hard disk drive image](#hard-disk-drive-image)
4. [Game disc image(s)](#game-disc-images)

Unfortunately, distributing some of these items would violate copyright laws, so
you'll need to acquire them on your own.

```diff
---------------------------------- DISCLAIMER ----------------------------------
The xemu project does not endorse or promote piracy. We don't link to
copyrighted files, or discuss how to acquire them. The only legal way to
acquire these files is to dump them from *your real, physical Xbox*. Please
don't ask us how to get them.
```

#### MCPX Boot ROM Image

    MD5 (mcpx_1.0.bin) = d49c52a4102f6df7bcf8d0617ac475ed

If your MCPX dump has an MD5 of `196a5f59a13382c185636e691d6c323d`, you dumped
it badly and it's a couple of bytes off. It should start with `0x33 0xC0` and end
with `0x02 0xEE`.

#### Flash ROM Image (aka BIOS/Kernel)

Xbox compatible BIOS. Just like a real Xbox, running an unmodified retail BIOS will
not allow booting unofficial software.

People have reported most success using the modified retail "COMPLEX 4627" BIOS.

#### Hard Disk Drive Image

You have options:

##### Option 1: Use a pre-built Xbox HDD image (recommended)

You can use a pre-built 8G Xbox HDD image, free of any copyrighted content, and
only containing a dummy dashboard. [You can download this image from
here!](https://github.com/mborgerson/xemu-hdd-image/releases/latest/download/xbox_hdd.qcow2.zip)

**Note:** By design, this particular drive image does not contain the official Xbox
dashboard, but instead contains only a dummy dashboard. Because of this, you
may see an error message when starting xemu with an unmodified retail BIOS
image due to the system failing to find a properly signed dashboard.

If you would like to change your dashboard (perhaps to the official retail
dashboard, or any alternative dashboard), or copy additional files over to
the Xbox HDD, you can start xemu, using a modified BIOS image, and a disc
containing an alternative dashboard. Then you can either install that
dashboard, or connect to xemu using FTP to transfer your desired dashboard
files to the HDD.

##### Option 2: Image your real Xbox HDD

This is the most authentic way to do it. Unlock your drive, connect it to a
computer, and `dd` the entire contents of the drive straight to a file. This
file can be used as-is with xemu.

##### Option 3: Build a new HDD image from scratch

You can also create an Xbox hard-disk image using XboxHDM. Directions on how
to do this [can be found here](https://github.com/mborgerson/xemu-hdd-image).

#### Game Disc Images

xemu requires game discs to be in the form of ".iso" disc images. You can
backup your legally purchased games by:

* Using a real Xbox with a custom dashboard to transfer the game files to your
  computer over FTP.
* Purchasing and using a special, reflashed DVD drive. [More details here](http://wiki.redump.org/index.php?title=Microsoft_Xbox_and_Xbox_360_Dumping_Guide).

You can create an iso image using [extract-xiso](https://github.com/XboxDev/extract-xiso) (command-line only).

##### About "redump" ISOs

Redump-style ISOs contain data for both the video partition and game partition. For now,
you'll want to extract the game partition for use with xemu. You can do this by simply
extracting everything after the first 387MiB. For example, using `dd`:

```
dd if=my-redump-style-dump.iso of=my-game-partition.iso skip=387 bs=1M
```

You can then use the `my-game-partition.iso` with xemu.

I've found an issue, what do I do?
----------------------------------
Come chat on the Discord server linked at the top and we can do an early diagnosis of the issue. If necessary, we can catalog the issue for further exploration.

---
<a href="#content-top">Return to Top</a>
