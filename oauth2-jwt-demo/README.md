# oauth2-jwt-demo 模块文档

## 模块概述
`oauth2-jwt-demo` 模块演示了JWT(JSON Web Token)在OAuth2授权流程中的应用，展示了如何生成和验证JWT令牌。

## 项目结构
```
oauth2-jwt-demo/
├── src/
│   ├── main/
│   │   ├── java/com/luban/oauth2demo/
│   │   │   ├── Oauth2JwtDemoApplication.java  # 主启动类
│   │   │   ├── config/                         # JWT配置类目录
│   │   │   ├── controller/                     # 控制器目录
│   │   │   └── service/                        # 服务层目录
│   │   └── resources/                          # 资源文件目录
│   └── test/                                   # 测试代码目录
├── pom.xml                                     # Maven配置文件
├── mvnw                                        # Maven包装器
└── mvnw.cmd                                    # Maven包装器(Windows)
```

## 核心功能

### 1. JWT令牌生成
- 使用非对称密钥对生成JWT令牌
- 包含标准声明(iss, exp, sub等)和自定义声明
- 支持HS256、RS256等签名算法

### 2. JWT令牌验证
- 自动验证令牌签名和有效期
- 解析令牌中的用户信息和权限信息
- 支持令牌刷新机制

### 3. 自包含令牌
JWT令牌包含所有必要的用户信息和权限信息，无需每次请求都查询数据库。

## JWT优势

1. **无状态**: 服务端不需要存储会话信息
2. **自包含**: 令牌中包含所有必要信息
3. **可扩展**: 可以添加自定义声明
4. **跨域支持**: 适合微服务架构
5. **安全性**: 使用数字签名防止篡改

## 配置要点

### JWT密钥配置
```yaml
security:
  oauth2:
    authorization-server:
      jwt:
        key-store: classpath:keystore.jks
        key-store-password: password
        key-pair-alias: mykey
        key-store-type: JKS
```

### JWT令牌端点
```yaml
security:
  oauth2:
    resource-server:
      jwt:
        key-uri: http://localhost:8080/oauth/token_key
```

## 技术特性

- **标准兼容**: 符合JWT RFC 7519标准
- **多种算法**: 支持HS256, RS256, ES256等签名算法
- **令牌自省**: 支持令牌信息查询端点
- **密钥轮换**: 支持动态密钥管理

## 启动配置

默认端口: 通常与授权服务器端口一致(8080)

启动命令:
```bash
cd oauth2-jwt-demo
mvn spring-boot:run
```

## JWT令牌结构示例

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "1234567890",
    "name": "John Doe",
    "iat": 1516239022,
    "exp": 1516242622,
    "scope": "read write"
  },
  "signature": "..."
}
```

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2 Resource Server
- JJWT (Java JWT库)
- Spring Security JWT支持