# gg-cli 模板注册表

此仓库是 [`gg-cli`](https://github.com/lishenchan/gg-cli) 的远程模板注册表。`gg-cli init` 会读取根目录的 `templates.json`，展示可选模板，并从对应的 GitHub 仓库下载模板代码。

## 注册表地址

发布到 GitHub 后，请在 `gg-cli` 的 `src/utils/template.ts` 中配置以下地址：

```ts
export const TEMPLATE_CONFIG_URL =
  'https://raw.githubusercontent.com/lishenchan/gg-cli-template-register/main/templates.json';
```

## 已注册模板

| 名称 | 类型 | 模板仓库 |
| --- | --- | --- |
| `main-app` | 主应用 | `lishenchan/gg-cli-template-main-app` |
| `micro-app` | 微应用 | `lishenchan/gg-cli-template-micro-app` |

## 注册模板

在 `templates.json` 中新增一个对象。每项必须包含以下字段：

```json
{
  "name": "template-name",
  "label": "模板显示名称",
  "description": "模板简介",
  "type": "main",
  "repo": "github-owner/github-repository",
  "version": "latest",
  "packageManager": "pnpm"
}
```

- `name`、`label`、`description` 和 `repo` 必须为非空字符串。
- `type` 仅支持 `main` 或 `micro`。
- `version` 可省略；填写 `latest` 时下载默认分支，也可指定 Git tag 或分支名。
- `packageManager` 可省略；仅支持 `pnpm`、`npm` 或 `yarn`。

修改后确保文件是有效 JSON，并将模板仓库设为可访问，随后提交并推送本仓库即可生效。
