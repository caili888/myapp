# 云端功能块直连索引

这是清理旧应用后重建的空白功能块仓库，仅保留一个空索引和本说明；不包含旧「拾集」应用的代码、功能块、资源或历史提交。

## 直连地址

- 主索引（jsDelivr）：`https://cdn.jsdelivr.net/gh/caili888/myapp@main/registry.json`
- 备用索引（GitHub Raw）：`https://raw.githubusercontent.com/caili888/myapp/main/registry.json`
- 备用 CDN：`https://gcore.jsdelivr.net/gh/caili888/myapp@main/registry.json`
- 单块 URL 模板：`https://cdn.jsdelivr.net/gh/caili888/myapp@main/blocks/<block-id>/block.json`
- 图标 URL 模板：`https://cdn.jsdelivr.net/gh/caili888/myapp@main/blocks/<block-id>/icon.svg`

当前 `blocks` 是空数组，不提供任何旧功能块。

## 索引格式

```json
{
  "schemaVersion": 1,
  "app": "generic",
  "name": "function-blocks",
  "generatedAt": "2026-12-19T08:30:00Z",
  "version": "1.0.0",
  "baseUrl": "https://cdn.jsdelivr.net/gh/caili888/myapp@main/",
  "blocks": []
}
```

## 后续使用

- 这是只读静态分发地址；新增或替换功能块需要仓库写权限。
- 发布后可用 `https://purge.jsdelivr.net/gh/caili888/myapp@main/<path>` 刷新 jsDelivr 的分支缓存。
- 建议每次发布使用新的版本标签，不要覆盖已经发布过的标签；jsDelivr 会长期保留已访问版本的不可变副本。
- jsDelivr 与 GitHub Raw 只分发静态文件，不提供账号、数据库或上传接口；请勿放入密钥或用户数据。