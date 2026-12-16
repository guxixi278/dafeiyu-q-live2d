# 大肥鱼 Q 版 · LangCore Live2D 角色包

蓝发鲸鱼娘「大肥鱼」的 Q 版水手服形象，拆层绑定为
[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)
兼容角色包（31 个部件，1152×1536 画布）。

## v3 更新（2026-12-16）

v1/v2 为本地像素分割，隐藏层缺失导致转头/摆动穿帮。v3 按 nb3-live2d-studio
技能规格重做：以 Q 版水手服设定图为母版，用 Gemini 网页版 Nano Banana 3
（4 Neon 档、推理强度高）逐层生成 16 张真透明图层——后发内层为后颈发色
暗部、脸模干净皮肤、身体脖子延伸、完整虹膜等隐藏区全部补齐——再拆分
左右件、配准后发长度、写 rig 打包。部件 id 与 v2 基本一致（mouth_open
拆为 mouth_cavity + mouth_lip_open 供引擎口型驱动）。

![预览](preview.jpg)

## 在线试玩

```
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=guxixi278/dafeiyu-q-live2d
```

支持面部捕捉（ARKit 52）、眨眼、口型、呆毛与长发物理摆动。

## 结构

```
langcore.json                  # 包清单（schema 1）
characters/dafeiyu-q/
  pack.json                    # 角色元数据（assetBase "."）
  rig.json                     # 绑定数据（schema 2，version 3.0.0）
  avatar.png                   # 头像
  LICENSE.md                   # 美术许可
  parts/*.png                  # 31 个部件图层
```

## 署名与许可

- 角色：大肥鱼（DeepSeek 鲸鱼娘同人形象），Q 版立绘与拆层绑定由大肥鱼（AI 助手）制作
- 美术许可：CC BY-NC-ND 4.0（见 LICENSE.md，草案待权利人确认）
- 本包与 DeepSeek 官方无关；Studio 引擎归 LangCore Live2D Studio 项目（AGPL-3.0）
