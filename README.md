# dsh 对话页面美化

DSH（DeepSeek Harness）的对话页美化插件：壁纸 + 8 套内置样式 + 本地图片 + 遮罩调节，支持“整个窗口”和“对话列”两种范围。

## 目录

```
dsh-wallpaper/          插件本体（已链接安装到本机 desktop profile）
├─ package.json         插件清单：bundle patch + client 入口
├─ cordis.patch.yml     插入 dsh-wallpaper 这一行
├─ index.js             Host 半边（空实现）
├─ client.js            浏览器半边（样式、调色板按钮、状态）
├─ assets/wallpapers/   壁纸源文件（构建时内联进 client.js）
├─ locale/              插件名与描述（中/英）
├─ docs/DETAIL.md       插件详情页
├─ icon.svg             插件图标
└─ scripts/             构建与测试脚本
dsh对话页面美化.zip      可分发安装包
```

## 构建

```sh
cd dsh-wallpaper
node scripts/build-client.cjs    # 把 assets/wallpapers/*.webp 内联进 client.js
node scripts/smoke-client.cjs    # 伪 DOM + 伪 Cordis 服务的离线冒烟测试
```

重新生成内置壁纸（可选，需要 Python + numpy + Pillow）：

```sh
python dsh-wallpaper/scripts/make_wallpapers.py
node dsh-wallpaper/scripts/build-client.cjs
```

## 安装 / 卸载

- 安装：DSH 设置 → 插件 → 添加插件 → 选择 `dsh-wallpaper` 目录，然后刷新页面。
- 卸载：设置 → 插件 → 停用“dsh对话页面美化”。

更多使用说明见 `dsh-wallpaper/docs/DETAIL.md`。
