# Static File Server — electerm 自定义 widget

[English](README.md) | 中文 · [Electerm 文档](https://docs.electerm.org)

把本地一个目录用 HTTP 分享出去。`type: "instance"`：启动后是一个可停止的实例，面板里能看到地址、也能读访问日志。

内置 Static File Server（`src/app/widgets/widget-local-file-server.js`）的用户 widget 版，契约完全一致：`widgetRun(config, ctx)` 返回 `{ instanceId, start, stop }`，`start()` 返回 `{ serverInfo, msg }`。

## 安装

**Settings → Widgets → Import**，粘贴

```
electerm/electerm-widget-static-server
```

或者完整地址 `https://github.com/electerm/electerm-widget-static-server`。导入会下载这个仓库并复制到 `<data dir>/widgets/static-server/`。

从仓库导入需要 electerm **v5.8.0+**。导入是复制不是链接：之后改本仓库不影响已安装的那份，要更新就重新导入并确认覆盖。

`express` 故意提交在 `node_modules`（约 4MB）里：导入过程不会跑 `npm install`，依赖必须在仓库里。本地开发就 `git clone` 下来，在同一个对话框里用 **Import folder** 按钮选目录。

## 用法

1. 选 **Folder to serve**（留空 = home 目录）
2. **Bind address** 默认 `127.0.0.1`，只本机可访问；要给别人用改 `0.0.0.0`（注意防火墙和 `.env` 之类的文件）
3. **Port** 默认 3456，被占用会直接报错在实例日志里
4. 点 **Start widget** → 实例出现在运行列表，`serverInfo.url` 就是地址
5. 停止：实例行上的停止按钮；访问日志写在实例日志里（每个请求一行，含状态码与耗时）

其余选项：`Index file`（默认 `index.html`）、`Dotfiles`（allow/deny/ignore）、`Cache max-age`（0 = 不设 Cache-Control）、`Auto run`（随 app 启动）。

## 注意

- 没有目录列表页（express.static 默认行为），访问目录需要 index 文件或直接给完整路径
- `0.0.0.0` + `Dotfiles: allow` 等于把目录里的 `.env`、`.git` 暴露给同网段，按需收紧
- 只是静态文件；要反向代理/改写请用 nginx
