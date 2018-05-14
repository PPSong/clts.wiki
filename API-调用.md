权限相关接口调用:<br>
登录账户: 
```javascript
// 参数 username, password
[POST] http://localhost:3300/auth/signin
```
检查token是否过期: 
```javascript
// 如果返回code=1说明token可用, -1表示token已过期
[GET] http://localhost:3300/auth/check
```

restful 接口调用:<br>
获取某表一条数据: 
```
[GET] /api/:table/:id
```
获取某表列表数据: 
```
// curPage 当前页码, 0表示第一页
// perPage 每页获取的个数
[GET] /api/User?curPage=0&perPage=20
```

在前端代码中调用:
```javascript
try {
    const data = await callAPI('xxx/xxx', { a, b, c });
} catch (err) {
    console.error("error code: ", err.code);
    console.error("error msg: ", err.message);
}
```

接口返回数据结构:
```javascript
{
    code:1,      //结果码，1表示正确，-1表示无权限
    data: {...},      //业务数据，可能是字符串/字典对象/数组对象
    msg: '消息内容'     //消息内容字符串，有的接口可能叫做 message
}
```