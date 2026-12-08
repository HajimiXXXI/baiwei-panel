# baiwei-panel

「白帷云洋」SillyTavern 角色卡的前端外链文件（状态面板 + 开局表单），经 jsDelivr CDN 分发。

- `panel.html` — 状态面板（楼尾渲染，六维/钱袋/行囊/记事/世界钟/势力关系/名册）
- `opening.html` — 开局表单（四步向导）

卡内正则通过 jQuery `load()` 引用本仓库文件，导入卡即用，无需手动放置文件。

由 jsDelivr 提供加速：`https://testingcf.jsdelivr.net/gh/HajimiXXXI/baiwei-panel@main/<文件>`
