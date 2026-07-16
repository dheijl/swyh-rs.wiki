# Welcome to the swyh-rs wiki!

## 1. Building swyh-rs yourself

### 1.1 Versions before 1.9.4

Except for **[fltk-rs](https://github.com/MoAlyousef/fltk-rs)** building is straightforward: installing latest stable rust, cloning this repo and running cargo build or cargo build --release is all that is needed.

However, [fltk-rs](https://github.com/MoAlyousef/fltk-rs) depends on [FLTK](https://github.com/fltk/fltk) (Fast Light Tool Kit), a C/C++ library. The swyh-rs version on GitHub will try to build this library, and for this you need C/C++ development tools (MSVC or GCC, CMake, Ninja-build), please refer to [fltk-rs - Dependencies](https://github.com/MoAlyousef/fltk-rs#dependencies) for information on this topic.
 
fltk-rs has an option (feature in Cargo.toml) to use a "bundled" version of FLTK for most platforms, and if you use this option in Cargo.toml you don't have to build FLTK and so don't need a C/C++ development environment. But be aware that this option may disappear in future versions of fltk-rs. 

To activate this feature change the following line in Cargo.toml (see [fltk-rs - Features](https://github.com/MoAlyousef/fltk-rs#features)):
```rust
fltk = { version = "0.12.0", features = ["use-ninja"] }
```
to
```rust
fltk = { version = "0.12.0", features = ["fltk-bundled"] }
```
But a C/C++ compiler is needed anyway for building libflac (FLAC support) that comes with versions 1.4 and later.

### 1.2 From versions 1.9.4 and onward you need to specify a feature, either cli or gui, for building (with "gui" being the default):

To be able to build the CLI version (swyh-rs-cli) without pulling in fltk-rs and dependencies, I had to use 2 features in Cargo.toml: "cli" and "gui" (like in the [buildall](https://github.com/dheijl/swyh-rs/blob/master/buildall) script).

- to build the cli, use: `cargo build --bin swyh-rs-cli --features cli --release --no-default-features`
- to build the gui, use: `cargo build --bin swyh-rs --features gui --release` or just `cargo build --release`

If you do not specify a feature, the "gui" version is built  (the default feature).

**For Linux** (I use Ubuntu/Debian) you have to install the prerequisites and change some firewall rules:

- install libraries to enable compiling fltk-rs:
  * `sudo apt-get install libx11-dev libxext-dev libxft-dev libxinerama-dev libxcursor-dev libxrender-dev libxfixes-dev libpango1.0-dev libgl1-mesa-dev libglu1-mesa-dev`

- install libasound2-dev to enable compiling the rust cpal sound library:
  * `sudo apt-get install libasound2-dev`

- enable ufw rules for DLNA/UPNP and swyh-rs streaming:
  * `sudo ufw allow in from 192.168.0.0/24 to any port 1900 proto udp`
  * `sudo ufw allow in from fc00::/7 to any port 1900 proto udp`
  * `sudo ufw allow in from 192.168.0.0/24 to any port 32000:60000 proto udp`
  * `sudo ufw allow in from fc00::/7 to any port 32000:60000 proto udp`
  * `sudo ufw allow in from 192.168.0.0/24 to any port 5901  proto tcp`
  * `sudo ufw allow in from fc00::/7 to any port 5901 proto tcp`
  *  `sudo ufw reload`

 
 
### 
## 2. [OBSOLETE - Use the new CLI version] Running swyh-rs without a GUI in combination with the "Auto-reconnect" option (Windows only)

User @Silun had an interesting use case (see [this issue](https://github.com/dheijl/swyh-rs/issues/26)): swyh-rs is used to stream to a Bubble-UPNP server that exposes a Chromecast as an UPNP/DLNA renderer, but once this is configured with autoreconnect @Silun wanted to get rid of the GUI completely, and devised this clever trick:

_I use this Python script which is located in the same folder as swyh-rs.exe:_

```Python
import subprocess

def startProgram(target):
    SW_HIDE = 0
    info = subprocess.STARTUPINFO()
    info.dwFlags = subprocess.STARTF_USESHOWWINDOW
    info.wShowWindow = SW_HIDE
    subprocess.Popen(target, startupinfo=info)

program = r'swyh-rs.exe'

startProgram(program)
```
_It will run swyh-rs.exe while suppressing the window completely. I put a shortcut to it in shell:startup so it will run automatically on user logon. This does what I wanted to accomplish, it just works now, without any window showing up._

@Silun has also made a small tool that allows you to hide swyh-rs in the system tray: [Trayify](https://github.com/Silun/Trayify):
_It's a small windows utility to run any program while hiding its window, and also add a tray icon to quickly toggle the window's visibility._   

## 3. Automatically downloading the latest release (Windows) 

@ksz16 made this script for downloading the latest release with a script ([issue #34](https://github.com/dheijl/swyh-rs/issues/34)):

_Maybe it will be useful for someone._
_Tested on Windows 7 with Cygwin installed and curl and grep added to PATH._

`FOR /F "tokens=*" %%G IN ('curl -s https://api.github.com/repos/dheijl/swyh-rs/releases/latest ^| grep -oP '^"tag_name^": ^"\K^(.*^)^(^?^=^"^)'') DO set LATEST=%%G`
`curl -L https://github.com/dheijl/swyh-rs/releases/latest/download/swyh-rs-%LATEST%.zip -o %TEMP%\swyh-rs-%LATEST%.zip`

@ksz16 also made **a complete setup** script that integrates the system-tray tool made by @Silun: [see issue #35](https://github.com/dheijl/swyh-rs/issues/35)
 
## 4. Using ASIO

swyh-rs is built using CPAL without ASIO support. You can still use ASIO though by using [VB-Audio HiFi Cable with ASIO Bridge](https://vb-audio.com/Cable/#DownloadASIOBridge):

According to @mg2c : _Using “Hifi Cable Asio Bridge” I can access my RME Fireface UFX II external ASIO soundcard, “connect” it to SWYH-RS and get it to play up to 192kHz/16bit to the Marantz AV7705 AV preamp. So full ASIO support is a given using this bridge._

## 5. Sonos stuttering

Some information that may help if you experience Sonos stuttering, from [@ibaraki-douji](https://github.com/ibaraki-douji):

_For some reasons i don't have the stutters anymore (updated from 1.11.6 to 1.12.6)._

_On windows i'm using (listen to a sonos device) :_
 - _FMT: Wav_
 - _unchecked 24 bits_
 - _checked Inject silence (avoid disconnect from sonos)_
 - _initial buffer : 500ms_
 - _StrmSize: NoneChunked_

_With that, no more stutter neither increase delay. (just after 8h the audio stop playing, but maybe it's the sonos itself, since it does not happen on the second setup)_

_On linux i'm using (ffmpeg listen and play the .wav served by SWYH) :_
  - _FMT: Wav_
  - _checked 24 bits_
  - _checked Inject silence (silence was stopping the ffmpeg listen without stopping the CLI)_
  - _initial buffer : 0ms_
  - _StrmSize: U32maxNotChunked_

## 6. Using an internet hotspot and Windows ICS (Internet Connection Sharing) with Sonos, by @ebizmarket (Kelly Guzman)

My edge case: Sonos Beam, no home router, internet is a phone hotspot only. Client isolation on the hotspot meant SSDP discovery was dead on arrival - the Beam and PC could both see the internet but never each other. Every "just open the Sonos app" guide was useless.

The workaround that actually worked: ethernet cable straight from PC to Beam, then Windows ICS sharing the Wi-Fi (hotspot) connection to the ethernet adapter. PC becomes the Beam's router at 192.168.137.1, Beam grabs DHCP, swyh-rs found it in seconds after weeks of nothing.

Gotchas along the way:
-Windows tags the ICS link "Unidentified network" = Public firewall profile. With only the Private box checked for swyh-rs, you get the maddening AV Start/Stop loop and "Streaming to x has ended" over and over. Check Public.
-LPCM closed instantly on the Beam, exactly as described up-thread. WAV 16-bit + Inject Silence = rock solid.
-v1.20.5, Windows 11.

Full runbook: https://github.com/ebizmarket/cybersecurity-portfolio/blob/main/06-applied-projects/sonos_beam_runbook.pdf

