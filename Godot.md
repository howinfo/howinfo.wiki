[3D](3D)

[Amiga](Amiga)

[Game](Game)

[Redot](Redot)

## Porting my 1993 Amiga game to Godot, with an LLM reading the 68000 assembly 

- https://babyloniantwins.com/blog/porting-a-1993-amiga-game-to-godot/
- https://news.ycombinator.com/item?id=49550375

## Godot will no longer accept AI-authored code contributions

- https://www.pcgamer.com/gaming-industry/open-source-game-engine-godot-will-no-longer-accept-ai-authored-code-contributions-we-cant-trust-heavy-users-of-ai-to-understand-their-code-enough-to-fix-it/
- https://news.ycombinator.com/item?id=48743472

## Godot 4.7 Beta with HDR Output, Ray-Tracing Improvements and Editor Enhancements

- https://www.phoronix.com/news/Godot-4.7-Beta
- https://news.ycombinator.com/item?id=47907350

## Claude Tips for 3D Work

- https://www.davesnider.com/posts/claude-3d
- https://news.ycombinator.com/item?id=47365299

## Show HN: Claude Code skills that build complete Godot games

- https://github.com/htdt/godogen
- https://news.ycombinator.com/item?id=47400868

## Web .NET Prototype – Godot Engine

- https://godotengine.org/article/live-from-godotcon-boston-web-dotnet-prototype/
- https://news.ycombinator.com/item?id=43944636

## Xogot – Godot for iPad

- https://xogot.com
- https://news.ycombinator.com/item?id=42161223

## Finnish translations

- https://hosted.weblate.org/projects/godot-engine/godot/fi/
- https://docs.godotengine.org/en/latest/contributing/documentation/editor_and_docs_localization.html

## Godot 3 and Third-Person Shooter Demo

Godot 3 has 3D game: Third-Person Shooter Demo.

At 2025-02-13, works at both Godot 3 and Godot 4.

After starting Third-Person Shooter Demo, at Settings,
usually you need to disable "Global Illumination",
to be able to see the game properly,
because that feature only works on some graphics cards.

If "Global Illumination" is enabled, usually it is too dark at game to be able to see anything. 

## SW:Ubuntu Asahi Godot

Tested on Ubuntu 22.10 Asahi on M1 Air.

https://godotengine.org

Building Godot 3.5, because currently 4.x seems to crash when starting.

https://docs.godotengine.org/en/latest/development/compiling/compiling_for_linuxbsd.html

```
sudo apt -y install build-essential scons \
pkg-config libx11-dev libxcursor-dev libxinerama-dev \
libgl1-mesa-dev libglu-dev libasound2-dev \
libpulse-dev libudev-dev libxi-dev libxrandr-dev

git clone --branch 3.5 --depth 1 https://github.com/godotengine/godot.git

cd godot

scons -j$(nproc) platform=linuxbsd

cd bin

# ./godot.x11.tools.64
```
If you don't have hardware acceleration version of Asahi,
you can use slower software GL:
```
LIBGL_ALWAYS_SOFTWARE=1 ./godot.x11.tools.64
```

## Free Godot Engine for Official Nintendo Switch Developers

- https://www.rawrlab.com/godot_nintendo_switch_free_port.html
- https://news.ycombinator.com/item?id=39102002
