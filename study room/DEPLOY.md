# 自习室预约系统部署指南

## 架构说明

- **前端**: Vercel (免费 CDN + 自动部署)
- **后端**: 腾讯云云托管 (免费额度)
- **数据库**: 腾讯云云开发数据库 或 外部 MySQL

## 项目结构

```
study-room/
├── frontend/          # 前端代码 (部署到 Vercel)
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── vercel.json
├── src/               # 后端 Java 代码
├── Dockerfile         # 容器配置
├── cloudbaserc.json   # 腾讯云托管配置
└── pom.xml
```

## 部署步骤

### 一、部署前端到 Vercel

1. **注册 Vercel 账号**
   - 访问 https://vercel.com
   - 使用 GitHub 账号登录

2. **导入项目**
   - 点击 "Add New Project"
   - 导入 GitHub 仓库
   - 选择 `frontend` 目录作为根目录
   - Framework Preset: 选择 "Other"
   - 点击 Deploy

3. **配置环境变量** (可选)
   - 在 Vercel Dashboard -> Project Settings -> Environment Variables
   - 添加 `API_BASE_URL` = 你的腾讯云托管地址

4. **更新 API 地址**
   - 部署成功后，Vercel 会分配一个域名 (如 `xxx.vercel.app`)
   - 修改 `frontend/js/api.js` 中的生产环境地址为腾讯云托管地址

### 二、部署后端到腾讯云托管

1. **注册腾讯云账号**
   - 访问 https://cloud.tencent.com
   - 完成实名认证

2. **开通云开发 CloudBase**
   - 进入云开发控制台
   - 创建新环境 (选择免费版)
   - 记录环境 ID

3. **配置数据库**
   
   **方案 A: 使用腾讯云云开发数据库 (推荐)**
   - 在云开发控制台开启 MySQL 数据库
   - 获取连接信息
   
   **方案 B: 使用外部 MySQL**
   - 确保数据库可被公网访问
   - 或者使用腾讯云 CDB

4. **安装 CloudBase CLI**
   ```bash
   npm install -g @cloudbase/cli
   ```

5. **登录腾讯云**
   ```bash
   tcb login
   ```

6. **修改配置文件**
   - 编辑 `cloudbaserc.json`，将 `envId` 改为你的环境 ID

7. **部署**
   ```bash
   tcb framework deploy
   ```

8. **配置环境变量**
   - 在腾讯云控制台 -> 云托管 -> 服务设置
   - 添加环境变量:
     - `SPRING_PROFILES_ACTIVE=prod`
     - `MYSQL_URL=jdbc:mysql://你的数据库地址:3306/studyroom?useSSL=true&serverTimezone=Asia/Shanghai`
     - `MYSQL_USERNAME=你的用户名`
     - `MYSQL_PASSWORD=你的密码`

### 三、更新前端 API 地址

1. 获取腾讯云托管服务地址
   - 在腾讯云控制台查看服务访问地址
   - 格式如: `https://xxx-xxx.service.tcloudbase.com`

2. 修改 `frontend/js/api.js`
   ```javascript
   const API_BASE = window.location.hostname === 'localhost' 
       ? 'http://localhost:8080/api'
       : 'https://xxx-xxx.service.tcloudbase.com/api';  // 替换为你的地址
   ```

3. 重新部署前端
   - 提交代码到 GitHub
   - Vercel 会自动重新部署

## 免费额度说明

### Vercel 免费版
- 带宽: 100GB/月
- 构建: 6000 分钟/月
- 无限制项目数

### 腾讯云云托管免费版
- 计算资源: 1000 核·小时/月
- 出网流量: 1GB/月
- 构建时长: 1000 分钟/月

### 腾讯云云开发数据库免费版
- 存储: 2GB
- 读操作: 50000 次/天
- 写操作: 50000 次/天

## 注意事项

1. **数据库连接**
   - 如果使用本地数据库，需要配置公网访问或使用 VPN
   - 建议使用腾讯云 CDB 或云开发数据库

2. **跨域问题**
   - 后端已配置 CORS 支持
   - 生产环境建议限制允许的域名

3. **HTTPS**
   - Vercel 自动提供 HTTPS
   - 腾讯云托管也自动提供 HTTPS

4. **域名绑定** (可选)
   - Vercel: 可以在设置中添加自定义域名
   - 腾讯云: 可以在云托管中配置自定义域名

## 故障排查

### 前端无法连接后端
1. 检查 API 地址是否正确
2. 检查后端服务是否正常运行
3. 检查浏览器控制台是否有 CORS 错误

### 后端无法连接数据库
1. 检查数据库连接信息是否正确
2. 检查数据库是否允许公网访问
3. 检查安全组规则

### 部署失败
1. 检查 Dockerfile 是否正确
2. 检查端口是否配置为 8080
3. 查看腾讯云控制台日志

## 联系方式

如有问题，请提交 Issue 或联系开发者。
