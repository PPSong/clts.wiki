本地开发环境配置  
1. git clone  
2. yarn  
3. 在mysql中新建数据库 cltp，可执行以下sql脚本:  
```sql
CREATE DATABASE cltp CHARACTER SET utf8 COLLATE utf8_general_ci
```

4. 运行程序<br>
在webstorm中使用IDE运行:  
增加一个node运行配置，把node interpreter设置为:  
```javascript
项目根目录/node_modules/.bin/babel-node
```  
把Javascript file设置为:  
```javascript
bin/www
```
在命令行中运行:  
```cmd
yarn run babel-node
```  