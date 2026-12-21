# 浏览器自动化

基于 Chrome DevTools Protocol（CDP）的二期浏览器自动化库：单浏览器、单页面、请求串行。

- 版本：1.0.1
- 地址：`github.com/cjxpj/nebula-browser`

## 引入

```n
$引入 浏览器自动化$

[f]main
$浏览器自动化.启动浏览器 C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe$
会:$浏览器自动化.打开页面 https://example.com/$
值:$浏览器自动化.执行脚本 %会% document.title$
$浏览器自动化.截图 %会% private/page.png$
$浏览器自动化.关闭页面 %会%$
$浏览器自动化.关闭浏览器$
```

## 能力与安全边界

- 必须使用 `创建终端` 异步拉起浏览器（`启动进程` 会阻塞并超时杀进程树），以及 `WS连接` 连接 CDP；沙箱下 `WS连接` 按「网络出」能力 + `ALLOW_NET` 校验，`创建终端` 需执行器开启 `进程执行`。
- 固定使用 `--remote-debugging-address=127.0.0.1`、随机空闲端口、独立临时 `--user-data-dir`，退出时结束子进程并清理临时目录；绝不使用用户日常浏览器 profile。
- 额外参数禁止 `--no-sandbox`、`--disable-web-security`、覆盖调试端口/地址/user-data-dir 等危险项。
- **子进程（浏览器）自身的网络访问不受引擎 `ALLOW_NET` 约束**；CDP 可执行任意 JS，请只对可信脚本使用，并在不需要时关闭浏览器。
- 需要浏览器支持 CDP（Edge / Chrome）；页面截图 Base64 不打印到日志。
- 详见库文档：`管理面板/文档/`。
