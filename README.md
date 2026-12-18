# VR剧本杀（VRMurderMystery）

多人联机的沉浸式 VR 剧本杀应用，面向 PICO 头显。玩家以虚拟形象进入同一个场景，用实时语音交流，读本、搜证、讨论。

- 包名：`com.qingdu.VRMurderMystery`
- 版本：V1.0.0
- 引擎：Unity 6（6000.3.14f1），URP，OpenXR + PICO Unity SDK
- 联机：Mirror；语音：Dissonance；虚拟形象：VRM
- 开发者：学生个人开发，来自日本大阪大学

## 这个仓库是什么

这是从 Unity 工程导出的安卓 Gradle 工程，供 PICO VibeLab 云端直接编译成安装包。

| 路径 | 内容 |
| --- | --- |
| `launcher/` | 应用模块：清单、图标（含 PICO 分层图标）、应用名 |
| `unityLibrary/` | Unity 运行库、游戏资源（`src/main/assets`）、原生库（`src/main/jniLibs/arm64-v8a`） |
| `shared/` | 导出工具生成的公共配置 |
| `.vibelab-prebuilt.json` | 预编译原生库的校验记录 |
| `vibelab.yaml` | VibeLab 上架信息 |

游戏代码已经预先编译成 `unityLibrary/src/main/jniLibs/arm64-v8a/libil2cpp.so` 放在仓库里，编译时不需要安装 Unity，`buildIl2Cpp` 这一步会被跳过。

## 构建

环境：JDK 17、Android SDK（平台 36、构建工具 36.0.0）、Gradle 8.11.1 或更新版本。只支持 arm64-v8a，最低安卓 10（API 29）。

在仓库根目录执行：

```bash
gradle --no-daemon assembleRelease
```

产物：`launcher/build/outputs/apk/release/launcher-release.apk`。

仓库里不含签名文件，本地编出的包用调试签名；正式签名由 VibeLab 云端完成。

## 运行条件

- PICO 头显和一对手柄。
- 需要联网：应用启动后连接游戏服务器，地址和端口在连接页已填好，直接点「连接」即可。
- 目前正在运行的服务器：`43.142.154.121`，端口 `7777`（和本版本配套）。
- 麦克风权限：只用于房间内语音。
- 不需要账号。单人可进入房间浏览全部内容，多人同场需要两台以上设备。

## 操作

| 按键 | 作用 |
| --- | --- |
| 左摇杆 / 右摇杆 | 移动 / 转向，右摇杆前推传送 |
| 握把 | 拿起物品 |
| 扳机 | 点击界面、进门、把手里的物品收进背包 |
| 左手 X | 开关麦克风 |
| 左手 Y | 点一下开玩家手册，按住半秒开主持台（主持人） |
| 右手 B | 点一下开系统设置，按住半秒开动作面板 |
| 右手 A | 跳 |

## 维护

本仓库的内容由工具生成，不要直接手改 `unityLibrary/` 里的文件。更新版本的流程：

1. 在 Unity 工程里修改并提高版本号。
2. 用 PICO 官方的 VibeLab 导出脚本重新导出到本仓库（会替换除 `.git` 以外的全部内容）。
3. 重新生成 PICO 分层图标：`pico-cli project icon create --dir . --target-module :launcher --image <图标> --format json`。
4. 放回 `vibelab.yaml` 和本文件，在根目录按上面的命令编译一遍确认通过。
5. 提交并推送，把新的 Commit ID 交给 VibeLab。
