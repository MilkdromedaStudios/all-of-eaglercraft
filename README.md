<<<<<<< HEAD
# all-of-eaglercraft

A collection of single-file, offline Eaglercraft builds and clients. Download any `.html` file and open it in a recent Chrome, Edge or Firefox; no server or other files are needed. WASM builds need a browser with WebAssembly GC support.

## Sources of the files added in the December 2026 update

Every file below is self-contained: it has no references to local `.js`, `.epk` or `.wasm` files. None is an exact or near copy of a file that was already in the repository.

### Clients

| File | Base | Source |
| --- | --- | --- |
| `Aerospace Client 26.3.html` | Eaglercraft 26.3 | [MilkdromedaStudios/Aerospace-Client](https://github.com/MilkdromedaStudios/Aerospace-Client) (`docs/index.html`) |
| `ForestX Client.html` | Eaglercraft 26.3 | [v0-forestx.vercel.app](https://v0-forestx.vercel.app/) (`/forestx.html`) |
| `Resent Client 1.8 JS.html` | EaglercraftX 1.8 | [sillysausage892/eaglercraft-version-list](https://github.com/sillysausage892/eaglercraft-version-list) |
| `Resent Client 1.8 WASM.html` | EaglercraftX 1.8 | [sillysausage892/eaglercraft-version-list](https://github.com/sillysausage892/eaglercraft-version-list) |
| `Resent Client v5 WASM.html` | EaglercraftX 1.8 | [TheCookeringYT/resent-v5](https://github.com/TheCookeringYT/resent-v5) |
| `Starlike Client.html` | EaglercraftX 1.8 | [JosiahAppsInc/Starlike-Client](https://github.com/JosiahAppsInc/Starlike-Client) (archive of zumbiepig's client) |
| `Shadow Client 4.0.html` | EaglercraftX 1.8 | [PeytonPlayz595/Shadow-4.0](https://github.com/PeytonPlayz595/Shadow-4.0) |
| `Precision Client 1.5.2.html` | Eaglercraft 1.5.2 | [neon443/precision152](https://github.com/neon443/precision152), packed into one file (see below) |
| `Tuff Client 1.12 WASM.html` | Eaglercraft 1.12 | [GupGupMC/Tuff-Client-1.12.2-](https://github.com/GupGupMC/Tuff-Client-1.12.2-) |
| `Crystal Client 1.12 JS.html` | Eaglercraft 1.12 | [Emusf135/Crystal-Client-1.12](https://github.com/Emusf135/Crystal-Client-1.12) |
| `Crystal Client 1.12 WASM.html` | Eaglercraft 1.12 | [Emusf135/Crystal-Client-1.12](https://github.com/Emusf135/Crystal-Client-1.12) |
| `Pixel Client 1.8.html` | EaglercraftX 1.8 | [TheCookeringYT/pixel-client](https://github.com/TheCookeringYT/pixel-client) |
| `Pixel Client 1.12.2 WASM.html` | Eaglercraft 1.12.2 | [Penqiuno/pixelclientpenqiunomc](https://github.com/Penqiuno/pixelclientpenqiunomc) |
| `NX Eaglercraft Mobile 1.21.11 WASM.html` | EaglercraftX 1.21.11 | [exgg1453/NX-Eaglercraft-Mobile](https://github.com/exgg1453/NX-Eaglercraft-Mobile) |

### Versions

| File | Source |
| --- | --- |
| `Eaglercraft Indev.html` | [dustinhale14-max/Eaglercraft-Clients-by-Dustin-Hale](https://github.com/dustinhale14-max/Eaglercraft-Clients-by-Dustin-Hale) |
| `Eaglercraft 1.3.2.html` | [TheCookeringYT/Eaglercraft-1.3.2](https://github.com/TheCookeringYT/Eaglercraft-1.3.2) |
| `Eaglercraft 1.5.2 sp2.01.html` | eaglercraft.com downloads (final 1.5.2 release, 2025-01-18) |
| `Eaglercraft 1.5.2 Legacy.html` | [dustinhale14-max/Eaglercraft-Clients-by-Dustin-Hale](https://github.com/dustinhale14-max/Eaglercraft-Clients-by-Dustin-Hale) (older 1.5.2 offline build) |
| `EaglercraftX 1.10.2.html` | [UserArham/Eaglercraft-1.10.2](https://github.com/UserArham/Eaglercraft-1.10.2), packed into one file (see below) |
| `EaglercraftX 1.8 Official 2026-11.html` | eaglercraft.com downloads, build `867b547f` |
| `EaglercraftX 1.12 WASM Official 2026-11.html` | eaglercraft.com downloads, build `867b547f` |
| `Eaglercraft 26.2 Official 2026-11.html` | eaglercraft.com downloads, build `867b547f` |

### Packed builds

Two sources were published as a web folder (an `index.html` plus `classes.js`, `.epk` asset packs and other files) instead of an offline file. They were packed into single files like this:

- **Precision Client 1.5.2**: `classes.js` and `eagswebrtc.js` are inlined, the integrated-server worker runs from a Blob, and the asset overrides, font and background are data URIs. Five of the eleven texture packs are embedded (Default Old, Default 1.17+, Bare Bones, Nebula, Rhedd), because all eleven would put the file over GitHub's 100 MB limit. Only the pack you pick is decoded at launch. The `file://` refusal and the arc.io widget were removed. The missing `records/wait.mp3` override was dropped.
- **EaglercraftX 1.10.2**: `classes.js` is inlined and `assets.epk` is decoded from an embedded copy at launch. The `file://` refusal and the Google Analytics tag were removed.
=======
# FIND MORE AT https://drive.google.com/drive/folders/1S405_0KWmbdr4b70FosYeZx17_6zyHtr
>>>>>>> origin/main
