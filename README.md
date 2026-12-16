# 大肥鱼 Q 版 · LangCore Live2D 角色包

蓝发鲸鱼娘「大肥鱼」的 Q 版水手服形象，拆层绑定为
[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)
兼容角色包（33 个部件，864×1152 画布）。

![预览](preview.jpg)

## 在线试玩

发布到 GitHub 后，用零部署方式直接在 Studio 里打开（占位，发布后替换）：

```
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=guxixi278/dafeiyu-q-live2d
```

支持面部捕捉（ARKit 52）、眨眼、口型（AIUEO 嘴型套件）、呆毛与长发物理摆动。

## 结构

```
langcore.json                  # 包清单（schema 1）
characters/dafeiyu-q/
  pack.json                    # 角色元数据（assetBase "."）
  rig.json                     # 绑定数据（schema 2）
  avatar.png                   # 头像
  LICENSE.md                   # 美术许可
  parts/*.png                  # 33 个部件图层
```

## 署名与许可

- 角色：大肥鱼（DeepSeek 鲸鱼娘同人形象），Q 版立绘与拆层绑定由大肥鱼（AI 助手）制作
- 美术许可：CC BY-NC-ND 4.0（见 LICENSE.md，草案待权利人确认）
- 本包与 DeepSeek 官方无关；Studio 引擎归 LangCore Live2D Studio 项目（AGPL-3.0）
