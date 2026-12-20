# nuttx-sdk-catalog

[English](#english) | [中文](#中文)

---

## English

### Overview

`nuttx-sdk-catalog` is the official serverless static package index repository for the NuttX Typed Driver Framework SDK Manager (`nuttx-sdk-tools`). It contains only static metadata files (`README.md` and `catalog.json`) and can be mirrored directly to Gitee or an enterprise intranet Gitea server without deploying any backend service.

Default raw index URL:

```text
https://raw.githubusercontent.com/Nuttx-TypeDriverFramework/nuttx-sdk-catalog/main/catalog.json
```

### Repository Structure

```text
nuttx-sdk-catalog/
├── README.md
└── catalog.json
```

### `catalog.json` Schema (`schemaVersion: 1`)

- `schemaVersion`: Integer schema version (currently `1`).
- `mirrors`: List of available Git mirrors:
  - `id`: Unique mirror identifier (e.g. `github`, `gitee`, `gitea`).
  - `name`: Human-readable display name shown in SDK Manager.
  - `urlPrefix`: Base URL prefix ending with `/` (joined with each package's `repo`).
- `packages`: List of installable SDK package repositories:
  - `name`: Package repository name.
  - `displayName`: Display name from `csconfig-package.json`.
  - `description`: Short summary of the package.
  - `repo`: Relative Git repository path (e.g. `nuttx.git`, `ST.git`).
  - `repoUrl` *(optional)*: Absolute Git URL override. When present, SDK Manager uses `repoUrl` directly instead of combining `mirror.urlPrefix + repo`.
  - `tag`: Default release Git tag (e.g. `v1.0.0`, `v9.6.1`).
  - `modules`: Exact list of module `id`s declared in each module's `module.json`.

### Adding a Mirror (Gitee / Enterprise Gitea)

1. Mirror the package repositories (and this catalog repository) to your target Gitee organization or intranet Gitea server.
2. Append an entry to the `mirrors` array in `catalog.json`:

```json
{
  "id": "gitee",
  "name": "Gitee Mirror",
  "urlPrefix": "https://gitee.com/YourOrg/"
}
```

Or for an intranet Gitea instance:

```json
{
  "id": "gitea-internal",
  "name": "Intranet Gitea",
  "urlPrefix": "https://git.corp.local/nuttx-sdk/"
}
```

3. Point SDK Manager's catalog URL configuration to your mirrored raw `catalog.json` URL (or keep multiple primary/fallback catalog URLs).

### Integrating Third-Party Packages

To register a third-party vendor package hosted outside the official organization, add a package entry with an absolute `repoUrl` field:

```json
{
  "name": "VendorSensors",
  "displayName": "Vendor Sensor Drivers",
  "description": "Third-party I2C/SPI sensor drivers for NuttX Typed Driver Framework.",
  "repo": "vendor-sensors.git",
  "repoUrl": "https://github.com/example-vendor/nuttx-vendor-sensors.git",
  "tag": "v1.0.0",
  "modules": [
    "Vendor.bme280"
  ]
}
```

Because `repoUrl` takes precedence over `mirror.urlPrefix + repo`, the SDK Manager will clone the package directly from the vendor's repository regardless of the active mirror.

---

## 中文

### 简介

`nuttx-sdk-catalog` 是 NuttX 强类型驱动框架 SDK 管理器（`nuttx-sdk-tools`）的官方零服务器纯静态包索引仓库。仓库仅包含静态文件（`README.md` 与 `catalog.json`），无需任何后端服务，可直接镜像至 Gitee 或企业内网 Gitea。

默认索引直链：

```text
https://raw.githubusercontent.com/Nuttx-TypeDriverFramework/nuttx-sdk-catalog/main/catalog.json
```

### 目录结构

```text
nuttx-sdk-catalog/
├── README.md
└── catalog.json
```

### `catalog.json` 结构说明（`schemaVersion: 1`）

- `schemaVersion`：Schema 版本号（当前为 `1`）。
- `mirrors`：可选 Git 镜像源列表：
  - `id`：镜像唯一标识（如 `github`、`gitee`、`gitea`）。
  - `name`：SDK 管理器界面展示名称。
  - `urlPrefix`：以 `/` 结尾的仓库 URL 前缀（与包的 `repo` 拼接）。
- `packages`：可安装的 SDK 包仓库列表：
  - `name`：包名。
  - `displayName`：来自 `csconfig-package.json` 的展示名称。
  - `description`：包简介。
  - `repo`：相对 Git 仓库路径（如 `nuttx.git`、`ST.git`）。
  - `repoUrl`（可选）：绝对 Git 地址覆盖。若存在该字段，SDK 管理器优先使用 `repoUrl`，不再使用 `mirror.urlPrefix + repo` 拼接。
  - `tag`：默认发布 Git tag（如 `v1.0.0`、`v9.6.1`）。
  - `modules`：包内各模块 `module.json` 中声明的精确 `id` 列表。

### 如何新增镜像源（Gitee / 内网 Gitea）

1. 将官方各包仓库以及本索引仓库同步镜像到目标 Gitee 组织或企业内网 Gitea。
2. 在 `catalog.json` 的 `mirrors` 数组中追加一条镜像配置：

```json
{
  "id": "gitee",
  "name": "Gitee 镜像源",
  "urlPrefix": "https://gitee.com/YourOrg/"
}
```

企业内网 Gitea 示例：

```json
{
  "id": "gitea-internal",
  "name": "企业内网 Gitea",
  "urlPrefix": "https://git.corp.local/nuttx-sdk/"
}
```

3. 在 SDK 管理器中配置对应的 `catalog.json` 索引 URL（支持配置多条主备索引 URL 自动回退）。

### 如何接入第三方包

如需接入托管在官方组织之外的第三方厂商包，在 `packages` 中新增条目并显式指定绝对地址 `repoUrl`：

```json
{
  "name": "VendorSensors",
  "displayName": "Vendor Sensor Drivers",
  "description": "Third-party I2C/SPI sensor drivers for NuttX Typed Driver Framework.",
  "repo": "vendor-sensors.git",
  "repoUrl": "https://github.com/example-vendor/nuttx-vendor-sensors.git",
  "tag": "v1.0.0",
  "modules": [
    "Vendor.bme280"
  ]
}
```

由于 `repoUrl` 优先级高于 `mirror.urlPrefix + repo`，无论当前选择哪个镜像源，SDK 管理器都会直接从第三方厂商仓库拉取该包。
