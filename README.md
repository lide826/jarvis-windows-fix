# 贾维斯 Windows 修复包

贾维斯 2.0.4（上游 [GDDXX-Jarvis](https://github.com/shitoudaidi/GDDXX-Jarvis)，GPL-3.0）在 Windows 上的**开箱可用补丁**：中英双语语音、真实天气、能点动的设置面板、九套皮肤，以及一批 Windows 专有的崩溃修复。

> 本仓库只放补丁脚本与文档，**不含**上游源码副本、语音模型和安装包。

## 下载

👉 **[点这里下载最新版](../../releases/latest)**（附件名：`jarvis-windows-fix-2.0.4.zip`，约 0.9 MB）

- 国内访问慢的话，在链接前加 `https://gh-proxy.com/` 再打开
- 也可以直接点右侧 **Releases** 进入下载页

## 一键安装（3 步）

1. 解压 zip
2. 打开 `安装说明.md` 看一遍
3. 双击 `一键修复.cmd`（自动检测安装目录与自带 Python，按顺序打补丁）

装坏了不要慌：每个补丁脚本都支持 `--revert`，回滚步骤见 `安装说明.md` 的 FAQ。

## 修了什么（11 项）

| # | 项目 | 说明 |
|---|---|---|
| 1 | 中英双语 | 唤醒和回答跟随语种；说「切换英文模式」立即切英文并换英文音色 |
| 2 | 双语 TTS | 中文用豆包「小何2.0」，英文用 piper `jarvis-high`（原版视频同款音色） |
| 3 | 语音延迟 | 本地 ASR 优先（短句约 0.4 秒），VAD 尾音阈值 0.45→0.28 |
| 4 | 天气 | 3293 城本地地理表 + 免费 Open-Meteo，不填高德 Key 也能用 |
| 5 | 设置按钮 | 原版右上角齿轮是装饰图标，已接上真实设置面板（语音/皮肤/3D 拆解/流浪地球/大脑） |
| 6 | 皮肤 | 九套主题，按 `T` 键轮换，HUD 即时生效 |
| 7 | HUD | 修正 DPI 缩放导致的右侧被裁、点击错位问题 |
| 8 | Windows 兼容 | 修 requirements.txt 编码崩溃、cmd.exe 换行截断任务正文、gbk 解码崩溃 |
| 9 | 大脑 | DSH headless 兜底（ACP 25 秒无响应自动切换），修复 MCP 启动参数 |
| 10 | 联网容错 | LLM / ASR / TTS 失败自动重试与降级，不再一句话哑掉 |
| 11 | 豆包语音 | 修音色资源映射、分句导致的 `45002001 No readable text` |

## 环境要求

- Windows 10 / 11 x64
- 已安装贾维斯 2.0.4（官方安装包）
- 系统自带 `curl`（Win10 1803 及以上自带）

## 常见问题

| 问题 | 解决 |
|---|---|
| 装完设置按钮还是点不动？ | 确认 `一键修复.cmd` 跑完了 `patch_settings.py` 这一步，重启贾维斯 |
| 天气一直显示上海？ | 无 Key 时按 IP/时区兜底；对它说「杭州天气」，HUD 会跟随最近问的城市 |
| 语音没声音？ | 看 `%USERPROFILE%\.jarvis\voice.log`，常见是麦克风/扬声器选错设备 |
| 报错 `MISSING_CREDENTIAL` | 大脑需要 DeepSeek API Key，在设置里「接入大脑」填一次 |
| 想还原原版 | 按 `安装说明.md` 的 `--revert` 逐个还原 |

## 目录结构

```
安装说明.md          11 项对照表 + 5 步安装 + FAQ + 回滚
一键修复.cmd         一键打补丁入口
jarvis-fix.py        主补丁（清单修正/依赖/配置）
reapply_patches.py   代码补丁汇总（可重复执行）
patch_*.py           各功能补丁（设置/天气/延迟/大脑/语音等）
china_cities.json    3293 城本地地理表
settings.js          设置面板前端
教程/                 总览、视频脚本、运营建议、语音延迟、高德 Key、设置按钮
截图/                 HUD、设置面板、3D 拆解库、乌海天气
NOTICE-GPL.md        许可与修改清单
```

## 许可与致谢

上游 [GDDXX-Jarvis](https://github.com/shitoudaidi/GDDXX-Jarvis) 采用 **GPL-3.0**，本项目是其衍生修改，同样以 GPL-3.0 分发：请保留 `NOTICE-GPL.md`，**禁止收费分发**，禁止打包上游安装包与语音模型。

感谢：GDDXX-Jarvis、sherpa-onnx、piper、kokoro、Open-Meteo、火山引擎豆包语音。

## 更新日志

- **v2.0.4-fix.1**（2026-12-14）：首个公开发布，11 项修复
