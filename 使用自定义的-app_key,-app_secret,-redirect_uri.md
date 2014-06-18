在 WeCase 配置文件[^path] 的 `[login]` 部分中，添加

    app_key = xxxxxxxx
    app_secret = xxxxxxxxx
    redirect_uri = xxxxxxxxx

注意，不需要为字符串添加引号。`redirect_uri` 需要与应用设置的回调地址相匹配。默认值为 `https://api.weibo.com/oauth2/default.html`，如果你的应用也使用此地址，可省略不写。

[^path]: On Linux, ~/.config/wecase/config_db