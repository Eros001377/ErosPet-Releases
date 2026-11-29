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
```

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
