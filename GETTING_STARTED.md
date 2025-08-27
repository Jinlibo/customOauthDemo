# 项目启动指南

## 环境准备

### 必需软件
1. **JDK 1.8+**
   ```bash
   java -version
   ```

2. **Maven 3.6+**
   ```bash
   mvn -version
   ```

3. **MySQL 5.7+** (可选，用于数据库存储模块)
   ```bash
   mysql --version
   ```

### 可选工具
- **IntelliJ IDEA** (推荐)
- **Postman** (API测试)
- **Git** (版本控制)

## 快速启动

### 1. 基础授权服务器演示

```bash
# 进入oauth2-demo模块
cd oauth2-demo

# 运行应用
mvn spring-boot:run

# 或者使用Maven包装器
./mvnw spring-boot:run  # Linux/Mac
mvnw.cmd spring-boot:run  # Windows
```

访问: http://localhost:8080

### 2. 单点登录演示

需要同时启动多个服务：

**终端1 - 授权服务器**
```bash
cd oauth2-demo
mvn spring-boot:run
```

**终端2 - SSO客户端1**
```bash
cd oauth2-sso-client-demo
mvn spring-boot:run
```

**终端3 - SSO客户端2**
```bash
cd oauth2-sso-client2-demo
mvn spring-boot:run
```

访问:
- 客户端1: http://localhost:8081
- 客户端2: http://localhost:8082

### 3. 数据库版本演示

**先初始化数据库**
```sql
-- 创建数据库
CREATE DATABASE oauth2_db;

-- 执行SQL脚本
-- 在MySQL中执行 oauth2-server-jdbc/oauth2.sql
-- 执行 oauth2-server-jdbc/oauth2-rbac.sql
```

**运行数据库版本**
```bash
cd oauth2-server-jdbc

# 配置数据库连接信息
# 修改 application.yml 中的数据库配置

mvn spring-boot:run
```

## 模块启动顺序

### 基础场景启动顺序
1. 授权服务器 (oauth2-demo 或 oauth2-server-jdbc)
2. 资源服务器 (oauth2-resource) - 可选
3. 客户端应用 (oauth2-sso-client-demo) - 可选

### 完整SSO场景启动顺序
1. 授权服务器
2. SSO客户端1
3. SSO客户端2
4. 在浏览器中测试单点登录

### 微服务场景启动顺序
1. 认证服务器 (spring-cloud-security-demo/auth-server)
2. 业务服务 (order-server, product-server)
3. API网关 (gateway-server)

## 配置说明

### 通用配置
所有模块的默认配置：
- 客户端ID: `client`
- 客户端密钥: `123123`
- 授权服务器: `http://localhost:8080`

### 端口配置
| 模块 | 默认端口 | 说明 |
|------|---------|------|
| oauth2-demo | 8080 | 基础授权服务器 |
| oauth2-server-jdbc | 8080 | 数据库授权服务器 |
| oauth2-resource | 8090 | 资源服务器 |
| oauth2-sso-client-demo | 8081 | SSO客户端1 |
| oauth2-sso-client2-demo | 8082 | SSO客户端2 |
| auth-server | 8080 | 微服务认证服务器 |
| gateway-server | 80 | API网关 |
| order-server | 8081 | 订单服务 |
| product-server | 8082 | 产品服务 |

### 修改端口
如果需要修改端口，编辑对应模块的 `application.yml`:
```yaml
server:
  port: 新端口号
```

## 测试用例

### 1. 获取授权码
```bash
# 授权码模式
curl -X GET "http://localhost:8080/oauth/authorize?response_type=code&client_id=client&redirect_uri=http://www.baidu.com&scope=all"

# 简化模式  
curl -X GET "http://localhost:8080/oauth/authorize?response_type=token&client_id=client&redirect_uri=http://www.baidu.com&scope=all"
```

### 2. 获取访问令牌
```bash
# 使用授权码获取令牌
curl -X POST "http://localhost:8080/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&code=获取的授权码&client_id=client&client_secret=123123&redirect_uri=http://www.baidu.com"

# 客户端模式
curl -X POST "http://localhost:8080/oauth/token" \
  -H "Authorization: Basic Y2xpZW50OjEyMzEyMw==" \
  -d "grant_type=client_credentials"
```

### 3. 访问受保护资源
```bash
# 使用令牌访问资源
curl -X GET "http://localhost:8090/api/protected" \
  -H "Authorization: Bearer 访问令牌"
```

## 常见问题解决

### 1. 端口被占用
```bash
# 查找占用端口的进程
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # Linux/Mac

# 终止进程
taskkill /PID 进程ID /F       # Windows
kill -9 进程ID                # Linux/Mac
```

### 2. 依赖下载失败
```bash
# 清理Maven缓存
mvn clean

# 强制重新下载依赖
mvn clean compile -U
```

### 3. 数据库连接失败
- 检查MySQL服务是否启动
- 确认数据库连接配置正确
- 检查数据库用户权限

### 4. 证书问题(HTTPS)
如果需要HTTPS，生成自签名证书：
```bash
keytool -genkeypair -alias mydomain -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore keystore.p12 -validity 3650
```

## 调试技巧

### 1. 启用调试日志
在 `application.yml` 中添加：
```yaml
logging:
  level:
    org.springframework.security: DEBUG
    org.springframework.web: DEBUG
    com.luban: DEBUG
```

### 2. 使用IDE调试
在IntelliJ IDEA中：
1. 右键点击模块的 `src/main/java` 目录
2. 选择 "Run '模块名Application'"
3. 或者使用Debug模式启动

### 3. 查看数据库数据
```sql
-- 查看客户端配置
SELECT * FROM oauth_client_details;

-- 查看访问令牌
SELECT * FROM oauth_access_token;

-- 查看用户信息
SELECT * FROM tb_user;
```

## 性能优化建议

### 1. 开发环境
```yaml
spring:
  devtools:
    restart:
      enabled: true  # 启用热部署
```

### 2. 生产环境
- 使用连接池(Druid/HikariCP)
- 启用缓存(Redis)
- 配置合适的JVM参数
- 使用CDN加速静态资源

## 下一步学习

1. **阅读各模块的详细文档**
2. **尝试修改配置参数**
3. **添加新的授权类型**
4. **集成第三方登录**
5. **实现自定义权限控制**

## 获取帮助

- 查看各模块的 `README.md` 文件
- 查阅Spring Security官方文档
- 在GitHub提交Issue
- 查看代码注释和示例

---

祝您学习愉快！如有问题，请参考各模块的详细文档。