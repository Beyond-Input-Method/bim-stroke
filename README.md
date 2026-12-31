# bim-stroke

超越输入法的笔画方案仓。主方案是 `bim-stroke`，用 `h`、`s`、`p`、`n`、`z` 分别表示横、竖、撇、捺、折。方案由 Rime / BIMKit 加载，客户端方案选单直接读取 `bim-stroke.schema.yaml` 里的 `switches` 文案。

本仓是方案源。运行时还会叠加共享资源仓 [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)，包括反查拼音、OpenCC 词表和公共配置。

## 启用方案

`default.custom.yaml` 当前只启用一个方案：

| schema_id | 名称 | 说明 |
|---|---|---|
| `bim-stroke` | 笔画 | 五笔画输入，候选页大小为 9 |

## 方案选单

开关顺序与拼音产品的前五项对齐：

| 顺序 | name | 菜单文案 |
|---|---|---|
| 1 | `ascii_mode` | 中文输入 / 英文输入 |
| 2 | `ascii_punct` | 中文标点 / 英文标点 |
| 3 | `traditionalization` | 简体 / 繁体 |
| 4 | `emoji` | 关闭表情 / 开启表情 |
| 5 | `full_shape` | 半角 / 全角 |

简繁由 `simplifier@traditionalize` 处理，OpenCC 配置为 `s2t.json`。表情由 `simplifier@emoji` 处理，词表为 SharedSupport 中的 `opencc/emoji.json`。`default.custom.yaml` 会记住 `ascii_punct`、`traditionalization`、`emoji`、`full_shape`。

## 目录结构

```
bim-stroke/
├── default.custom.yaml      # 启用方案与选单记忆
├── bim-stroke.schema.yaml   # 笔画方案
└── bim-stroke.dict.yaml     # 笔画码表
```

`build/`、`user.yaml` 是部署产物，不要当作方案源修改。

## 输入约定

- 编码字母是 `hspnz`，分别对应横、竖、撇、捺、折。
- `d` 视为捺（归入点部），`t` 视为横（归入提部）。
- `j` `k` `l` `u` `i` 以及小键盘 `1` 到 `5` 兼容常见笔画键位。
- 候选注释使用康熙部首 `⼀⼁⼃⼂ㄥ` 显示笔画。
- 方案声明了拼音反查：前缀为 `` ` ``，词典为 `luna_pinyin`。当前 engine 里的 `reverse_lookup_translator` 仍是注释状态，反查是否生效取决于后续是否打开该翻译器。
- 方案启用了上下文联想，语言模型配置为 `wanxiang-lts-zh-hans`。

## 部署

方案目录作为 Rime 用户目录，SharedSupport 作为共享目录。可用仓库中的 `rime_deployer` 编译：

```bash
rime_deployer --build <bim-stroke 目录> <SharedSupport 目录> <bim-stroke 目录>
```

部署前确认 SharedSupport 已包含：

- 反查所需的拼音方案与词典
- `opencc/emoji.json`、`emoji.txt`、`others.txt`
- `opencc/s2t.json`

修改方案、码表或 `default.custom.yaml` 后需要重新部署，客户端才会读到新的选单和候选。

## 相关仓库

- [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)：共享方案、OpenCC、Lua
- [space](https://github.com/Beyond-Input-Method/space)：主题、默认方案入口
- [bim-pinyin](https://github.com/Beyond-Input-Method/bim-pinyin)：拼音方案，开关基准
