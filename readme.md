
# Xash-RT Adaptations

### This is a collection of my Half-Life mod adaptations to the [Xash-RT](https://github.com/sultim-t/xash-rt) engine.
### These will never be perfect (Most of them are passion projects, and I am not a professional), but they should be playable and enjoyable by most.


## Question: Why do I need this?
### Short Answer: You don't, BUT
### Long answer: Nothing is stopping you from downloading 64-bit DLL files for your favourite mod and running it in the engine as is - You will however notice quite a bit of issues: Broken lighting, Improper textures and overall playability issues. These ports aim to fix all of these issues.


## Usage/Installation
#### Every mod has its own branch that contains the necessary files and instructions to run it.

1. **Install the actual mod:** Either from ModDB or some other source, this is the stock mod files that are capable of running on regular GoldSource
2. **Install Xash-RT:** Download the latest [release](https://github.com/sultim-t/xash-rt/releases) and follow the installation instructions
3. **Download branch of the mod you want to play:** Either clone or download as a .zip from github.
4. **Place the files from the archive into your Half-Life directory:** E.g `D:/SteamLibrary/steamapps/common/Half-Life`
5. **Go into rt_bin and run the corresponding .bat file:** E.g 
`Crack Life Campaign_rt.bat`
6. **Play the mod :)**

## Most mods you download will not be compatible out of the box, as they are compiled for a 32 bit engine version, while Xash-RT requires a 64 bit mod DLL to function, if this is the case, follow instructions below.

1. **Every mod has the link to its [hlsdk-portable](https://github.com/FWGS/hlsdk-portable) branch in its README**
2. **Open the latest workflow run from the branch**: ![Visual walkthrough](https://i.imgur.com/WKVXFry.png)
3. **Go to the main page of the workflow:** ![Visual walkthrough 2](https://i.imgur.com/1LZZvUq.png)
4. **Scroll down until you find the Artifacts section and click the artifact that corresponds to the required platform, in this case it is windows_x64:**![Visual walkthrough 3](https://i.imgur.com/LKuu4Ic.png)
5. **You will receive a .zip file containing the required DLL files, drop the *cl_dlls* and *dlls* folders into the mod folder.**
6. **The files should be correctly placed and now you can play the mod.**
