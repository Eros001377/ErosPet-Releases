# ErosPlugin 分发仓

本仓库**只提供插件本体构建产物**，不含源码，也不含素材资源。源码在私有仓库维护；桌宠素材包、主题包、卡池与更新清单全部托管在自建后端 `https://api.metladesign.top`，由插件按需下载。

## 安装

在卫月（XIVLauncherCN）里添加第三方插件源，地址填以下任一个（内容相同）：

```
https://api.metladesign.top/api/v1/manifest/pluginmaster.json
https://raw.githubusercontent.com/Eros001377/ErosPet-Releases/main/pluginmaster.json
```

然后在插件列表里找到 `ErosPlugin` 安装。

不通过插件源时，也可以直接下载插件本体压缩包，解压到 `%APPDATA%\XIVLauncherCN\devPlugins\ErosPlugin\`：

```
https://api.metladesign.top/files/plugins/ErosPlugin/latest.zip
```

## 仓库内容

```
pluginmaster.json                卫月插件索引（下载地址指向自建后端）
plugins/ErosPlugin/latest.zip    插件本体（ErosPlugin.dll + ErosPlugin.json）
```

压缩包根目录即 `ErosPlugin.dll` 与 `ErosPlugin.json`，无需再解一层。

## 资源地址

素材与主题已全部迁至自建后端，本仓不再保留：

```
https://api.metladesign.top/api/v1/manifest/pets.json        桌宠素材目录
https://api.metladesign.top/api/v1/manifest/themes.json      主题目录
https://api.metladesign.top/files/                          资源包与预览图
```

插件默认读取以上地址。旧配置里若仍填着 GitHub raw 地址，启动时会自动迁移到自建后端；手动填写时请使用上面的地址。
