# **大狗集成，集中于拼音输入法方案继承，包含可以自由选用词库及布局。**

目前支持的键盘布局：
- 带调标准汉语拼音
- 带调双拼
  - 自然码双拼
  - 小鹤双拼
  - 拼音加加双拼
  - 汉心龙双拼
  - 自然龙双拼
- 帶聲調華語通用拼音
- 國語注音符號第二式，國音二式
- 注音輸入法（大千鍵盤佈局）
- 國語羅馬字

目前支持的词库：
- [地球拼音词库](https://github.com/rime/rime-terra-pinyi)（搭配[八股文语言模型](https://github.com/lotem/rime-octagram-data/tree/hant)）
- [冰雪拼音词库](https://github.com/rimeinn/rime-snow-pinyin/releases/latest)（搭配[万象通用模型](https://github.com/amzxyz/RIME-LMDG/releases/tag/v2n3)）
- [万象原子词库](https://github.com/amzxyz/RIME-LMDG/releases/tag/dict-nightly)（搭配[万象原子模型](https://github.com/amzxyz/RIME-LMDG/releases/tag/LTS)）

## 核心版本和体验版本的差异

- 核心版专注于最核心的打字功能，包括对词库、语法模型、输入布局的处理，同时以最小所需内容来保证输入法能够正常出字，其它内容均以各 RIME 前端默认配置为准，侵入性小，容易配置。
- 体验版则在核心版的基础上添加功能，在尽可能低侵入性的情况下添加功能（需 Lua 功能待定考虑），并且对 RIME 各前端的体验不足进行补正、调整达到各端一致的使用体验。

核心版与体验版大体上使用同一套文件，但所需文件分支有所不同。核心版出场即稳定，而体验版会随时间变化而调整功能。
