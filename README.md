# dsh-gpt-web-search

Version 0.1.9 supports DSH 0.4.0-alpha.2 and retains its DSH 0.2 peer range. See [compatibility details](docs/dsh-0.2-compatibility.md).

让稳定的 web_search 工具改由 GPT 订阅模型执行联网检索。

## 安装

锁定公开仓库的提交后，通过 DSH 官方入口安装：

```powershell
pnpm dsh plugin --profile web add github:vb2250158/dsh-gpt-web-search#<commit>
```

插件包声明 `dsh.bundle`，安装后会把自己的配置层加入 profile。

## 配置

插件配置保存在 DSH profile 的 `cordis.patch.yml`。多电脑同步仓库只保存仓库地址、固定提交、启停状态和配置，不保存本仓库源码。

订阅登录来自本机 Subscriptions 登录存储。支持旧版单账户、版本 2 账户列表和多账户存储；选择启用的默认账户，默认账户不可用时按账户顺序选择。登录凭据不保存在插件仓库中。

## 验证

```powershell
pnpm install --frozen-lockfile --config.auto-install-peers=false
npm test
npm pack --dry-run
```

## 许可证

MIT

## Plugin display metadata

The plugin list shows **GPT web search** in English and **GPT 联网搜索** in Chinese, following the DSH interface language. `locale/en.json` and `locale/zh.json` provide the title and description; `icon.svg` supplies self-contained artwork. The package exports and publishes these resources. The icon is adapted from Lucide; see [ICON_LICENSE.txt](ICON_LICENSE.txt).

The icon uses a centered 36 × 36 viewBox to leave more space around the artwork inside the plugin icon frame.

> 0.1.10 的兼容目标为 DSH 0.4.0-rc.1（上游 a27af8b2726eccfcbdbffc1c79b5100248bb81bc）；测试与部署结果待单独确认。
