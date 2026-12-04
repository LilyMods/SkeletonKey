<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-white.png">
    <img src="images/logo-black.png" alt="Skeleton Key" width="320">
  </picture>
</p>

<p align="center">A posing and prop tool for Warhammer 40,000: Darktide.</p>

<p align="center">Pose any character in the world, save their poses as keyframes and then as entire animation sets. Move, copy and place level props and export anything you make as files that your own mod can ship with.</p>

<p align="center"><b>This is a beta.</b> Expect rough edges, and please report what you find.</p>

<p align="center"><img src="images/screenshot.webp" alt="Skeleton Key posing a guardsman, with the Animations, Keyframes and Skeleton Key panels open"></p>

## Install

1. Install the [Darktide Mod Framework](https://www.nexusmods.com/warhammer40kdarktide/mods/8).
2. Put this folder in your `mods` folder as `SkeletonKey`, so the path reads `mods/SkeletonKey/SkeletonKey.mod`.
3. Add `SkeletonKey` to `mods/mod_load_order.txt`.
4. In game, open the mod options and bind a key to Open Skeleton Key.

## Using it

Open the panel with your assigned key.

Click a person to pose them.

Click a prop to hold it in Object Key.

Hold the right mouse button to fly the camera with WASD and the mouse. Shift doubles your speed and mouse wheel adjusts it.

Escape hides the panels, and a second Escape closes the tool and brings the camera back to your character.

Hold K to see every keybind and what it does.

Press CHAT to type in chat, or run a /command, without closing the tool.

Include Collision, in the bar at the top, makes hiding or moving a prop take its collision with it. It works in games you host.

Mod Options has a Panel Layout choice: Two Panels, or Three Panels. In Three Panels, WIDE stretches the bottom dock to show more keyframes.

The camera hides the HUD while it's out. Crosshair With the Camera, in Mod Options, keeps the crosshair. Turn it off for clean screenshots.

Your work is saved in `%APPDATA%\Fatshark\Darktide\SkeletonKey`, beside the game's own settings, so updating the mod never deletes saved work.

## For mod makers

Play a saved set on any unit:

```lua
local sk = get_mod("SkeletonKey")

sk.play_set(unit, "name", loop)
sk.stop_playing()
sk.is_playing()
```

Export a group of props from the Groups page, put the file in your mod, and place it with:

```lua
local group = mod:io_dofile("YourMod/your_file")
local units = group.place()
group.solid(mod, units)
group.remove(units)
```

`group.solid(mod, units)` makes the props block the player, even on servers you do not host. Pass your own mod object as `mod`. Leave the line out and they are decoration with no collision on server instances.

The exported file needs nothing else, and Skeleton Key does not have to be installed for it to work.

## Contributing

Issues and pull requests are welcome.

There is no build step. The mod is plain Lua that the game loads as it is.

## Licence

Skeleton Key is free software under the GNU General Public License v3.0. You may use, change and share it, and anything you share that is built from it must stay open under the same licence. See [LICENSE](LICENSE).
