[Git Bash 的一些操作](http://blog.csdn.net/qq_22227087/article/details/79573763)

#### GitHub登录
1、跳转到授权页 `https://github.com/login/oauth/authorize?`   
2、认证通过后自动跳转到回调地址，并携带 `code`  
3、使用 `code` 请求 `https://github.com/login/oauth/access_token` 来获取 `access_token` ，有个小坑是，在想使用 JSON 返回值时，需要在请求头里添加 `'Accept': 'application/json'`  
4、使用 `access_token` 请求 `https://api.github.com/` 获取用户信息：  
* id - 唯一标识
* name - 显示名称
* avatar_url - 用户头像

参考链接：https://developer.github.com/apps/building-oauth-apps/authorization-options-for-oauth-apps/  