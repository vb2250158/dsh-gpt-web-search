## 0.1.11 (2026-12-29)

- 扩展兼容范围，新增 DSH 0.4.1-alpha.1、Schemastery 3.21.1-alpha.1。
- Add DSH 0.4.1-alpha.1, Schemastery 3.21.1-alpha.1 to the supported version ranges.

## 0.1.10 (2026-12-26)

- 兼容目标：DSH 0.4.0-rc.1。保留已有版本范围，验证待完成。
- Compatibility target: DSH 0.4.0-rc.1. Existing version ranges remain; validation is pending.

## 0.1.9 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2、Schemastery 3.20.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2, Schemastery 3.20.2-alpha.4 and retains the previous version ranges.

## 0.1.8 (2026-12-23)

- 插件安装清单新增 Schemastery 3.20.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Schemastery 3.20.2-alpha.3. Previous version ranges remain in the manifest.

## 0.1.7 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Schemastery 3.20.2-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Schemastery 3.20.2-alpha.1. Previous version ranges remain in the manifest.

# 0.1.1

## 0.1.6 (2026-12-15)

- 支持 DSH 0.3.0-rc.2。联网检索读取 Cordis 提供的实时配置，订阅存储路径沿用宿主的路径解析。
- Support DSH 0.3.0-rc.2. Search now reads the current Cordis configuration and uses the host to resolve the subscription-store path.

## 0.1.5 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.1.4 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.

## 0.1.3

- Align maintenance lockfiles and peer versions with the DSH 0.2 runtime.

## 0.1.2

- Update DSH compatibility requirements and interfaces for 0.2.1-alpha.1.

恢复迁移安装中的多账户兼容改动，支持旧版、版本 2 和多账户订阅存储，跳过停用账户。设置通过注入的 settings 服务注册。运行依赖使用发布版本，取消对原电脑源码目录的依赖。

验证：运行插件测试与打包预检；不包含真实订阅 API 调用验收。
