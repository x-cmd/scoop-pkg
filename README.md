# x-cmd/scoop-pkg

> **本仓由 CI 自动生成 —— 不要手改。** 任何手工提交都会在下次构建时被覆盖。

x-cmd 全量 pkg 生态的 Scoop bucket。包体来自各 pkg 的预编译产物，本仓只负责渲染
bucket manifest 与索引。

## 用法

```powershell
scoop bucket add x-cmd https://github.com/x-cmd/scoop-pkg
scoop install x-cmd/<name>
```

## 生成流程

- 单一数据源：pkg Metadata
- 渲染器与流水线：`x-cmd-pkg/mneme`（私有母版）
- 大小阈值：包体 < 18MB 用 jsDelivr（锁定版本 tag），≥ 18MB 直指 GitHub Releases
