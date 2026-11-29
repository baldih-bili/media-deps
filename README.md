# RBMK 显示屏 · 多媒体依赖包

《RBMK 显示屏》的媒体屏（视频播放）需要 JavaCV + FFmpeg 的本地库。
mod 本体不带这些库，按系统下载对应的一个，解压后把里面的 jar 全部丢进 `.minecraft/mods/`。

| 系统 | 文件 |
|---|---|
| Windows (x86_64) | `RBMK-Media-Deps-Windows.zip` |
| macOS Apple Silicon (M1/M2/M3) | `RBMK-Media-Deps-Mac-ARM.zip` |
| macOS Intel (x86_64) | `RBMK-Media-Deps-Mac-Intel.zip` |
| Linux (x86_64) | `RBMK-Media-Deps-Linux.zip` |

每个包里恒定 5 个 jar：

```
javacv-1.5.8.jar                     JavaCV 核心 API
javacpp-1.5.8.jar                    JavaCPP 核心
javacpp-1.5.8-<platform>.jar         JavaCPP 平台本地库
ffmpeg-5.1.2-1.5.8.jar               FFmpeg 绑定 API
ffmpeg-5.1.2-1.5.8-<platform>.jar    FFmpeg 本地库（解码器本体）
```

## 说明

- **只下你系统那一个**，不用全下。
- 可选依赖：不装也能进游戏，只是媒体屏播不了视频（会提示「解码器未就绪」）。
- 服务端不用装，媒体播放是纯客户端的。
- 装完重启游戏。

## 版本

JavaCV 1.5.8 / FFmpeg 5.1.2 / JavaCPP 1.5.8，对应 mod 18.4。

## 怎么重新生成

模组仓库里有 Gradle 任务：

```bash
./gradlew mediaDeps          # 生成四个平台的分包 zip
./gradlew copyMediaDepsAll   # 只把 jar 复制到 media-deps-all/
```

产物在 `build/media-deps/`，复制到本仓库根目录后打 tag 即可。

## 许可

jar 本身来自 Maven Central 的 `org.bytedeco` 项目（JavaCV / JavaCPP / FFmpeg），
各自遵循其上游许可（JavaCV 为 Apache-2.0 / GPL-2.0 双许可，FFmpeg 为 LGPL/GPL）。
本仓库只做分发包，不修改任何字节。
