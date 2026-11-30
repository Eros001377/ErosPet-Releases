# ErosPlugin 分发仓

本仓库**不含源码**，只提供构建产物与素材资源。源码在私有仓库维护。

## 安装

在卫月（XIVLauncherCN）里添加第三方插件源，地址填：

```
https://raw.githubusercontent.com/Eros001377/ErosPet-Releases/main/pluginmaster.json
```

然后在插件列表里找到 `ErosPlugin` 安装。

不通过插件源时，也可以直接下载压缩包，解压到 `%APPDATA%\XIVLauncherCN\devPlugins\ErosPlugin\`：

```
https://raw.githubusercontent.com/Eros001377/ErosPet-Releases/main/plugins/ErosPlugin/latest.zip
```

## 目录

```
pluginmaster.json                卫月插件索引
plugins/ErosPlugin/latest.zip    插件本体（DLL + 清单）
pets.json                        桌宠素材目录
themes.json                      云端主题目录
themes/                          主题包（数据主题 JSON 与程序集主题 zip）
```

## 主题目录

`themes.json` 是本插件「主题」页读取的云端主题列表，地址填：

```
https://raw.githubusercontent.com/Eros001377/ErosPet-Releases/main/themes.json
```

主题分两类：数据主题只描述色板与圆角；程序集主题可自带自绘控件、动效与配色档位。
数据主题是单个 `theme.json`：

```json
{
  "id": "night",
  "name": "夜间",
  "author": "Eros",
  "version": "1.0.0",
  "description": "深色面板 + 金色强调",
  "tags": ["深色"],
  "palette": {
    "background": "#101014", "sidebar": "#1E1E27", "panel": "#191920",
    "control": "#2A2A36", "controlHover": "#353544", "edge": "#2C2C38",
    "text": "#E9E7E2", "textMuted": "#82808D", "accent": "#D8B36A"
  },
  "metrics": { "cardFillAlpha": 0.85, "cardShadowAlpha": 0 }
}
```

现有数据主题：`themes/night.json`、`themes/day.json`、`themes/harness.json`。
现有程序集主题：`themes/nightfall.zip`、`themes/eva.zip`（EVA 含 NERV终端 / 初号机 / 二号机 三套配色）。

### 程序集主题（能力与内置一致）

需要自绘控件、动效或着色器的主题，打成 zip 上传，内含 `manifest.json` 与程序集：

```json
{
  "id": "nightfall",
  "name": "夜巡",
  "author": "Eros",
  "version": "1.0.0",
  "description": "深墨底 + 冷青强调",
  "tags": ["深色"],
  "api": 1,
  "assembly": "ErosTheme.Nightfall.dll",
  "entry": "ErosTheme.Nightfall.NightfallSkin"
}
```

目录里对应条目的 `download` 指向该 zip 即可，安装后自动加载并启用。
`api` 目前只支持 1；程序集引用本插件时按简单名解析，不必随插件版本重编译。

程序集实现可选的 `ISkinVariants` 契约后，主题页会显示由主题自绘的配色档位选择器；档位由宿主存档同步，切换后下一帧全量生效。EVA 主题即以此实现三套配色。

## 素材目录

`pets.json` 是本插件「桌宠 → 素材来源 → 目录地址」读取的文件，地址填：

```
https://raw.githubusercontent.com/Eros001377/ErosPet-Releases/main/pets.json
```

格式：

```json
{
  "packs": [
    {
      "id": "pack-id",
      "name": "素材名",
      "author": "作者",
      "version": "1.0.0",
      "description": "一句话说明",
      "tags": ["像素", "粉发"],
      "preview": "https://.../preview.png",
      "download": "https://.../pack.zip"
    }
  ]
}
```

`download` 指向的压缩包里需要有 `<动作>_<序号>.png` 命名的帧（例如 `idle_a_00.png`），
可选的 `pack.json` 与 `preview.png` 会被一并读取。

当前列表为空：素材授权未确认的包不会放到公开仓。
