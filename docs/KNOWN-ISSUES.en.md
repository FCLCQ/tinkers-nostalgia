# Known issues

[中文](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/KNOWN-ISSUES.md)

Every item below comes from an actual run log, ordered by reach.

## Rendering

Mobile defaults to the OpenGL path (`render_backend_sdl_gpu` is `false` in `config/actinium-options.json`). The SDL_GPU/Vulkan backend peaks much higher while loading: on an Adreno 750 device with 16 GB RAM, RSS climbed from 324 MB to 1,882 MB in about 35 seconds between launch and the 4096x4096 texture atlas, and the process was killed by the system right after the atlas upload. Desktops with more memory are not affected.

With SDL_GPU off, Actinium's shader pipeline still disables itself on MobileGlues because a framebuffer stays incomplete:

```
[ActiniumShaders]: Failed to create shader rendering pipeline, disabling shaders!
java.lang.IllegalStateException: Unexpected error while creating framebuffer: status=0x8CD7
  (INCOMPLETE_MISSING_ATTACHMENT)
  drawBuffer[0]: colortex1 format=RGB8_SNORM size=600x270
```

The `RGB8_SNORM` attachment cannot be bound, so shader effects are unavailable; terrain and entity rendering are fine.

Twilight Forest's custom shaders fail to compile on MobileGlues (`standard_texcoord.vert`, `camera_fixed.vert` and several fragment shaders), affecting only that mod's effects. Botania and Twilight Forest also report undeclared `actinium_TexCoord`, `texCoord` and `center` shader inputs from the same cause.

## Sound

Dynamic Surroundings 4.0.1 throws while querying the ALC mono source count under Outlands:

```
java.lang.NoSuchMethodError: 'org.lwjgl.openal.ALCdevice org.lwjgl.openal.ALCdevice.wrap(long)'
  at net.minecraftforge.lwjgl.legacy.L2Adapters.getDevice(L2Adapters.java:95)
  at org.orecruncher.dsurround.client.sound.SoundEngine.configureSound(SoundEngine.java:489)
```

Outlands' LWJGL adapter does not provide that method. The mod catches the exception and falls back to the configured counts (`Sound channels: 28 normal, 4 streaming`). Ambient, rain, footstep and water sounds work; only the automatic channel sizing is lost.

Vanilla streamed sounds log `Leaked resource` warnings with a stack trace from `SoundManager`'s deferred close, which is 1.12.2 behaviour.

## Models

Tinkers' armour modifier models fail to load (`Cannot load modifier-model conarm:models/item/modifiers/tconevo.*`, `Could not load multimodel tt2:armor/*.conarm#inventory`). The missing files are modifier models that Tinkers' Evolution and Tinkers' Tactical Toughness provide for armour; inventory preview textures are affected, equipment stats are not.

## Log noise

On Android the game process cannot read `/proc/stat`, so Actinium's performance indicator keeps logging `File not found or not readable: /proc/stat`. The indicator is off by default (`performance_indicator.enabled` is `false`).
