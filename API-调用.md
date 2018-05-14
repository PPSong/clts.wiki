权限相关接口调用:<br>
登录账户: [POST] http://localhost:3300/auth/signin (参数 username, password)<br>
检查token是否过期: [GET] http://localhost:3300/auth/check    (如果返回code=1说明token可用, -1表示token已过期)<br>

restful 接口调用:<br>
获取某表一条数据: [GET] http://localhost:3300/api/:table/:id<br>

在前端代码中调用:
```javascript
try {
    const data = await callAPI('xxx/xxx', { a, b, c });
} catch (err) {
    console.error("error code: ", err.code);
    console.error("error msg: ", err.message);
}
```