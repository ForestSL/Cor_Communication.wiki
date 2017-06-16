# 小记录

- 后端持续部署：目前通过进入/home/backend/下执行./auto_build.sh获取github代码启动项目，实际应该通过node webhook.js执行自动感知更新执行项目。但是目前这种方法能获取最新代码，可是执行结果一直是第一次的版本。之后需要修改，并且**更改auto_build.sh文件中的WEB_PATH路径**。

- 工作流activiti-rest：war包已经部署到服务器（115.159.38.100:8081）,但是还在学习如何使用api走流程，前端也要学form表单提交。

- 权限验证：通过session实现用户登录记录，API使用权限认证。（npm install express-session/connect-mongo）。但是还要**针对web端修改**，返回值是登录提示时应该转向登录界面（app之后在要求）。

- 代码风格：不好，待修改（promise的使用）


