This repository's wiki discusses how to build FNF on Linux.

The first thing you'll need is Haxe.

As of `>=dev-lang/haxe-4.2.5-r1`, the Haxe ebuild will install Haxe without further stripping the binaries; this restores the functionality of the Haxe Library Manager (haxelib). This means you can finally build FNF on Gentoo without compiling and installing Haxe directly from source.

On other distributions, Haxe may either be in the distribution's repositories, or it may not be, in which case you'd need to compile Haxe from source. Below is a list of distributions that package Haxe along with how to install Haxe on them:

- Debian/Ubuntu and derivatives: `sudo apt install haxe`
- Fedora, RHEL, and derivatives: `sudo dnf install haxe`
- openSUSE and derivatives: `sudo zypper in haxe`
- Arch and derivatives: `sudo pacman -S haxe`
- Solus and derivatives: `sudo eopkg install haxe`
- NixOS: You may either add `pkgs.haxe` to your configuration, or use `nix-env -iA haxe`

For distributions that *don't* package Haxe (such as Alpine, KISS, or Slackware), you should compile it and Neko from source, installing dependencies as needed (i.e. Ocaml and miscellaneous Ocaml dependencies; the Haxe ebuild provides a list to translate from):

- `wget https://github.com/HaxeFoundation/neko/archive/refs/tags/v2-3-0.tar.gz && tar xf v2-3-0.tar.gz`
- `wget https://github.com/HaxeFoundation/haxe-debian/archive/refs/tags/upstream/4.2.5.tar.gz && tar xf 4.2.5.tar.gz`
- `cd neko-2-3-0 && mkdir build && cd build`
- `cmake .. && make && sudo make install`
- `cd ~/haxe-debian-upstream-4.2.5`
- `make && sudo make install`

With Haxe installed, you should immediately set up the Haxe library repository:

`haxelib setup /usr/share/haxe/lib && sudo !!`


With this out of the way, we can finally move onto compiling the base game.


FNF requires the following to compile:

- HaxeFlixel 4.11.0 (`sudo haxelib install flixel 4.11.0`)
- Lime 7.8.0+ (`sudo haxelib install lime`)
- OpenFL 9.0.0+ (`sudo haxelib install openfl`)
- HXCPP 4.2.1 (`sudo haxelib install hxcpp`)
- Newgrounds API for Haxe, version 1.1.5 (`sudo haxelib install newgrounds 1.1.5`)
- The HaxeFlixel UI and Addons libraries (`sudo haxelib install flixel-ui && sudo haxelib install flixel-addons`)
- Polymod <=1.6.0 (`sudo haxelib install polymod 1.6.0`)
- Discord RPC for Haxe (`sudo haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc`)

Once the libraries have been installed, you can pull down my fork of FNF, which has been improved to run better on Linux:

`wget https://github.com/MagelessMayhem/Funkin/releases/download/v0.2.7.1-vf-vanilla/Funkin-VF.tar.gz && tar xf Funkin-VF.tar.gz`

We can now build the game for Linux:

`cd Funkin && haxelib run lime build linux -v`

If you are building *mods*, please keep the following in mind:

- The grand majority of mods have only been tested on Windows/MacOS and may require tweaking to work well on Linux.
- Not all mod source repositories are stable. When the mod in question is built, it may crash unexpectedly. (Although, most of these tend to be Psych Engine mods.)
- Mods will require additional libraries. If they're based on Kade Engine, for example, you'll need to install whatever Kade Engine depends on that the base game doesn't. (This list can be viewed [here.](https://github.com/KadeDev/Kade-Engine/blob/stable/docs/building.md)).