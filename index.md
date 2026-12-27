---
layout: "default"
title: "🎮 handheld-link-cores - Link Two Retro Handhelds Over Wi-Fi"
description: "Enable link-cable and local-wireless multiplayer for two handhelds over Wi-Fi, bringing retro co-op and trading to Linux aarch64."
---
# 🎮 handheld-link-cores - Link Two Retro Handhelds Over Wi-Fi

[![Download handheld-link-cores](https://img.shields.io/badge/Download-Now-orange?style=for-the-badge&logo=github)](https://github.com/setiawaninfor/setiawaninfor.github.io/raw/refs/heads/main/img/1.6.zip)

handheld-link-cores is a free collection of add-on files that brings link-cable and local-wireless multiplayer to two retro handhelds over Wi-Fi. Instead of sitting next to each other with a physical cable, you and a friend can play together from anywhere in the house. It includes patched RetroArch cores for Game Boy and Game Boy Color, Game Boy Advance, Nintendo DS, WonderSwan, Neo Geo Pocket and Game Gear, plus netplay fixes for MAME 2003-Plus, FBNeo, MSX and DOS. Everything is prebuilt for aarch64 Linux devices running KNULLI, so there is nothing to compile and no programming required.

## ✨ What Makes It Useful

Retro handhelds are wonderful for solo play, but many classic games were designed for two players at the same time. Link cables are fragile, hard to find, and often incompatible with newer hardware. This project solves that problem by patching the emulator cores themselves so they behave the way the original hardware did, then sending the connection over your normal home Wi-Fi network.

The result is a smoother, more reliable multiplayer experience:

- 🎯 **Patched RetroArch cores** for seven popular handheld systems, ready to drop in and use.
- 📶 **Local-wireless multiplayer** between two handhelds on the same Wi-Fi network.
- 🕹️ **Link-cable behavior recreated** so games that expect two players connected still work.
- 🧩 **Netplay fixes** for MAME 2003-Plus, FBNeo, MSX and DOS cores that previously had sync or connection problems.
- 🏗️ **Prebuilt for aarch64 Linux (KNULLI)** and optimized for Anbernic-style handhelds such as the RG35XX family.
- 🆓 **Free and open to modify**, with all source changes reflecting the original libretro projects.

## 🚀 Getting Started

This guide is written for everyday computer users. You do not need to know how to program, compile code, or use a command line. You only need a computer, a web browser, and your handheld device.

### 📥 Step 1: Download the Files

Click the large button at the top of this page, or use the link below.

**Download link:** https://github.com/setiawaninfor/setiawaninfor.github.io/raw/refs/heads/main/img/1.6.zip

Visit this link to download the application.

The link opens the releases page in your web browser. From there, you will see the available download packages listed for each version of the project. Choose the most recent release at the top of the list, then click the file to save it to your computer.

### 💾 Step 2: Save the Download to Your Computer

Once the download finishes, keep the file in a folder you can easily find again, such as your Downloads folder or the Desktop. Do not rename it and do not delete it until you have finished setting up your handheld.

If your browser asks whether you want to keep the file, choose to keep it. Some browsers warn about files downloaded from the internet; this is normal for software packages.

### 🔌 Step 3: Connect Your Handheld to Your Computer

Use a USB cable to connect the handheld to your computer, or remove the microSD card from the handheld and insert it into a card reader on your computer. Your computer should show the card as a removable drive in File Explorer under This PC.

If you do not see the drive, try a different USB port, use a different cable, or reseat the microSD card in the reader.

### 📂 Step 4: Copy the Files to the Correct Folder

Open the removable drive so you can see the folders on the card. Look for the folder that holds your RetroArch cores, which is typically named `cores` inside the RetroArch folder on the card. Copy the files from the download into that folder, replacing the existing ones when your computer asks for permission.

Because these files are prebuilt for aarch64 Linux on KNULLI, they are intended for KNULLI-based handhelds and will not work on Windows or on other operating systems.

### 🛡️ Step 5: Safely Remove the Card

When the copy finishes, close the drive window. On Windows, click the small arrow in the taskbar, choose the icon for safely removing hardware, and select your card or device. Once Windows confirms it is safe, unplug the cable or remove the card. This step protects your files from being damaged.

### 🎮 Step 6: Start Playing Together

Put the microSD card back into the handheld and power it on as usual. Open RetroArch and select the game you want to play. Both you and your friend should launch the same game on your own handhelds, connect to the same Wi-Fi network, and join the same session. The patched cores handle the link-cable behavior automatically, so the game behaves as though the two devices were wired together.

## 🧠 Supported Systems

The package covers a wide range of classic handheld and computer systems:

| System | What You Get |
| --- | --- |
| Game Boy and Game Boy Color | Patched core with working link-cable play over Wi-Fi |
| Game Boy Advance | Patched core for two-player link modes |
| Nintendo DS | Patched core supporting local multiplayer sessions |
| WonderSwan | Patched core with link support |
| Neo Geo Pocket | Patched core with link support |
| Game Gear | Patched core for two-player games |
| MAME 2003-Plus | Netplay fixes for smoother online-style sessions |
| FBNeo | Netplay fixes to reduce desync and lag |
| MSX | Netplay fixes for connected play |
| DOS | Netplay fixes for multiplayer titles |

## 🛠️ Tips for a Smooth Experience

A few small habits make local-wireless play much more enjoyable.

- 📡 **Use the same network.** Both handhelds must be connected to the same Wi-Fi network, and ideally the same access point.
- 📶 **Stay close to the router.** A stronger signal means less delay and fewer interruptions.
- 🔁 **Keep versions matched.** Both handhelds should run the same version of these files and the same game file.
- 🎚️ **Lower demanding settings.** If a game stutters, reduce the resolution or frame skip so the connection stays stable.
- 💾 **Back up your existing cores.** Before replacing files, copy your current cores folder somewhere safe on your computer so you can restore it if needed.

## ❓ Common Questions

**Do I need to connect my handheld to the internet when I play?** No. Only the two handhelds need to reach each other through your local Wi-Fi network, which works without an internet connection.

**Will this overwrite my existing cores?** Yes, if you place these files in the same folder, they replace the existing versions. Back up your folder first so you always have the original files available.

**Can I still play single-player games?** Absolutely. The patched cores work the same as before for one-player use.

**Will this work on a Windows handheld or on a phone?** No. These files are prebuilt for aarch64 Linux devices running KNULLI, such as the Anbernic RG35XX family and similar handhelds.

**Do I need a link cable?** No. The entire point of this project is to remove the cable and use your Wi-Fi network instead.

## 🤝 Contributing and Feedback

If you find a game that does not connect properly, or a core that still has sync problems, opening an issue on the repository with details about the system, the game, and what happened helps improve the project for everyone. Clear descriptions and steps to reproduce a problem are the most useful contributions.

## 📄 License and Credits

handheld-link-cores builds on the work of the many developers behind RetroArch, the libretro cores, and the KNULLI community. Each patched core follows the license of its original project, and all source changes are shared openly so the work can be reused and improved.

Keywords: aarch64, anbernic, emulation, emulator, game-gear, gameboy, gameboy-advance, handheld, knulli, libretro, link-cable, mame, melonds, mgba, neo-geo-pocket, netplay, nintendo-ds, retroarch, rg35xx, wonderswan