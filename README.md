# 维度动画 · 更新源

**这里不是源码仓库，只放发布产物。** 源码在私有仓库里。

- `manifest.json` —— 当前版本的全量文件指纹（路径 → sha256 + 字节数）
- `files/<前2位>/<sha256>` —— 内容寻址的文件块，只放**变更过**的文件

客户端读 `manifest.json`，与本地文件逐个比对 sha256，只下载指纹不一致的那些。
没上传过的文件说明它自基线版本起没变过，客户端本地本来就有。

## 读取地址（勿用 raw.githubusercontent.com，国内会被重置）

- 发现最新版本：`https://api.github.com/repos/1010003460-art/MGgengxing/tags`
- 清单：`https://fastly.jsdelivr.net/gh/1010003460-art/MGgengxing@v<版本>/manifest.json`
- 文件块：`https://fastly.jsdelivr.net/gh/1010003460-art/MGgengxing@v<版本>/files/<前2位>/<sha256>`

**必须走 `@v<版本>` 而不是 `@main`**：jsDelivr 对已存在的文件有缓存，
`@main` 里被改过的文件会持续返回旧内容（实测改完 30 秒仍是旧版）。
`@v<版本>` 不可变，缓存反而有利。

不要手动改这里的文件；请用项目里的 `scripts/publish-update.mjs` 发布。
