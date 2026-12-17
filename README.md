# 发财

你的建模搭子

![发财挥手、跳跃、捏造型和扶墨镜检查细节的动作预览](preview.gif)

## 换一台电脑

先在桌面端的「设置 → 宠物」里找 **发财**。如果已有，直接选中，不需要重复安装。

如果列表里没有，复制下面一整行。Windows 按 **Win + R**，粘贴并回车；macOS 可在浏览器地址栏粘贴并打开。允许打开 Codex，确认安装后选中「发财」。

```text
codex://pets/install?name=%E5%8F%91%E8%B4%A2&description=%E4%BD%A0%E7%9A%84%E5%BB%BA%E6%A8%A1%E6%90%AD%E5%AD%90&spriteVersionNumber=2&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2Ffacai0527%2Fxiaofacai%2Fmain%2Fspritesheet.png
```

这是 [Codex 的桌宠安装链接](https://learn.chatgpt.com/docs/app/commands#pets)，只引用本仓库的 [V2 透明图集](spritesheet.png)。如需显示或隐藏桌宠，在桌面端输入 `/pet`。

## Codex 终端版

1. [下载 ZIP](https://github.com/facai0527/xiaofacai/archive/refs/heads/main.zip) 并解压。
2. 将 [cli/xiaofacai](cli/xiaofacai) 整个文件夹放入 `~/.codex/pets/`。如果设置了 `CODEX_HOME`，改用该目录下的 `pets/`。如已安装，先核对同名文件，不要直接覆盖。
3. 在支持图像的终端里打开 Codex，输入 `/pets` 并选择「发财」。也可在用户配置 `config.toml` 的 `[tui]` 下设置 `pet = "custom:xiaofacai"`。

## 文件说明

| 版本 | 文件 | 内容 |
| --- | --- | --- |
| 桌面 V2 | [pet.json](pet.json) · [spritesheet.png](spritesheet.png) | 1536 × 2288，9 组动作和 16 个视线方向，共 73 帧 |
| 终端兼容 V1 | [pet.json](cli/xiaofacai/pet.json) · [spritesheet.png](cli/xiaofacai/spritesheet.png) | 1536 × 1872，保留前 9 行共 57 帧，不含视线行 |

两版都使用 192 × 208 像素的单帧。终端版直接截取桌面版前 9 行，没有缩放或重新绘制。GIF 仅用于预览，不是安装文件。

[宠物使用说明](https://learn.chatgpt.com/docs/pets) · [Codex CLI 自定义桌宠格式](https://github.com/openai/codex/blob/rust-v0.177.4/codex-rs/tui/src/pets/model.rs)
