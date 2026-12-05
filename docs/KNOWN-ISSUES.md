# 已知问题

[English](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/KNOWN-ISSUES.en.md)

以下问题均来自实际运行日志，按影响范围排列。

## 渲染

移动端默认走 OpenGL 路线（`config/actinium-options.json` 的 `render_backend_sdl_gpu` 为 `false`）。SDL_GPU/Vulkan 后端的加载期内存峰值明显更高：实测在 Adreno 750、16 GB 内存的设备上，从启动到 4096×4096 纹理图集生成完成约 35 秒内 RSS 从 324 MB 升到 1,882 MB，图集上传后进程被系统终止。桌面端内存充足时不受影响。

关闭 SDL_GPU 后，Actinium 的着色器管线在 MobileGlues 上仍会因帧缓冲不完整而整体停用：

```
[ActiniumShaders]: Failed to create shader rendering pipeline, disabling shaders!
java.lang.IllegalStateException: Unexpected error while creating framebuffer: status=0x8CD7
  (INCOMPLETE_MISSING_ATTACHMENT)
  drawBuffer[0]: colortex1 format=RGB8_SNORM size=600x270
```

`RGB8_SNORM` 目标挂不上，光影效果因此不可用；地形与实体渲染正常。

暮色森林的自定义着色器在 MobileGlues 下编译失败，涉及 `standard_texcoord.vert`、`camera_fixed.vert` 与若干片元着色器，仅影响该模组的特效。另有 Botania 与暮色森林的 `actinium_TexCoord`、`texCoord`、`center` 着色器输入未声明，同一来源。

## 声音

Dynamic Surroundings 4.0.1 在 Outlands 下查询 ALC 单声道源数量时抛出异常：

```
java.lang.NoSuchMethodError: 'org.lwjgl.openal.ALCdevice org.lwjgl.openal.ALCdevice.wrap(long)'
  at net.minecraftforge.lwjgl.legacy.L2Adapters.getDevice(L2Adapters.java:95)
  at org.orecruncher.dsurround.client.sound.SoundEngine.configureSound(SoundEngine.java:489)
```

Outlands 的 LWJGL 适配层没有这个方法。异常被模组捕获，随后回退到配置值（`Sound channels: 28 normal, 4 streaming`），实测环境音、雨声、脚步与流水音效均正常，只是无法按设备能力自动配置声道数。

原版流式音效加载会输出 `Leaked resource` 警告并附堆栈，来自 `SoundManager` 的延迟关闭机制，1.12.2 本身的行为。

## 模型

匠魂护甲的修饰符模型加载失败，日志表现为 `Cannot load modifier-model conarm:models/item/modifiers/tconevo.*` 与 `Could not load multimodel tt2:armor/*.conarm#inventory`。缺失的是匠魂进化与 Tinkers' Tactical Toughness 为护甲提供的修饰符模型文件，影响对应护甲在物品栏中的预览贴图，不影响装备与属性。

## 日志噪音

Android 上应用进程读不到 `/proc/stat`，Actinium 的性能指示器会持续输出 `File not found or not readable: /proc/stat`。该指示器默认关闭（`performance_indicator.enabled` 为 `false`）。
