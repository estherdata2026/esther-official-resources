# 2. 安装与授权


DataZhagu 按三种 SKU 交付：**个人版**（Windows 单机安装包）、**企业版**（服务端部署）与 **OEM 版**（SDK 定制分发）。三档授权流程一致：注册 → 领券试用 → 控制台提交机器指纹 → 下载授权文件 `esther.lic`。

### 2.1 个人版：Windows 单机安装包

- 从官网 [shumai-data.com](https://shumai-data.com) 注册并登录控制台，领取通用试用券（试用时长以券面为准），即可获取 Windows 单机安装包；
- 安装包**内嵌浏览器界面，开箱即用**：启动后自动打开本地页面，无需自行部署 Web 服务；
- API 仅本机访问，适合个人电脑上的单机分析场景；
- 运行数据自动创建在程序目录的 `data/` 下（SQLite + Kuzu 图数据库），无需额外安装数据库；首次启动会自动创建管理员账号 **admin**（初始密码 **admin123**），请登录后妥善保管；
- **修改端口**：设置环境变量 `ESTHER_PORT` 后重启程序。

### 2.2 企业版：服务端部署

1. 服务器准备 Python ≥ 3.10 环境；
2. 安装服务端 Python 包 `esther`（含 REST API 服务组件）；
3. 启动服务：`python -m uvicorn esther.server.api.main:app --port 8000`（默认端口 `8000`；可用环境变量 `ESTHER_PORT` 或配置文件 `[server] port` 调整，见 [第 11 章](11-configuration.md)）；
4. 浏览器打开 `http://<服务器IP>:8000`，登录后即可使用；
5. 业务对接：脚本化批量分析用 `esther-cli` 命令行（见 [第 10 章](10-cli.md)），系统集成走 REST API（见 [第 9 章](09-rest-api.md)）。

### 2.3 OEM 版：SDK 定制分发

OEM 版以 SDK 形式做定制分发，安装与部署参考[企业版](#22-企业版服务端部署)流程，交付物与集成细节由商务对接提供。

### 2.4 授权（License）

- **启动需要有效授权**：首次部署需申请授权文件 `esther.lic`；未检测到有效授权时服务不会启动。
- **领取试用授权**：新用户注册即领通用试用券（试用时长以券面为准）：
  1. 访问官网 [shumai-data.com](https://shumai-data.com) 注册账号，登录控制台自动领取试用券；
  2. 命令行执行 `esther-cli license fingerprint` 获取本机指纹（64 位），在控制台「License 管理」提交指纹并下载授权文件 `esther.lic`；
  3. 将 `esther.lic` 放到程序目录即可；也可调用 REST 接口 `POST /api/license/activate` 直接导入 `esther.lic` 文本，校验通过后**热生效**（无需重启服务，见 [9.4](09-rest-api.md#94-授权接口激活前无需登录-token)）。
- **查看授权状态**：`esther-cli license status`（授权模式 / features / 档位 / 方言·ETL·ORM 白名单 / 有效期 / 指纹），或调用接口 `GET /api/license`。
- **到期与换机**：授权到期后服务停止启动，续费后立即恢复；授权与机器指纹绑定，换服务器 / 换机器请联系管理员换绑（控制台工单或邮件 support@shumai-data.com）。

> 未完成授权时启动服务会直接退出，并提示获取机器指纹、联系厂商申请授权——这是预期行为，完成上述申请流程后再启动即可。

### 2.5 安全提示

- 程序为 Nuitka 原生编译产物，部分杀毒软件可能误报，请加入白名单；依赖已静态链接，无需安装 VC++ 运行库。
- `POST /api/analyze` 接口当前未启用鉴权，请将服务部署在**内网**环境中使用；`/api/v1/*` 系列接口需要登录后携带 Token 访问。

---
