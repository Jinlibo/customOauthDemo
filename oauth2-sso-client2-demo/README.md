# oauth2-sso-client2-demo 模块文档

## 模块概述
`oauth2-sso-client2-demo` 是第二个单点登录(SSO)客户端应用，与第一个客户端共享同一个授权服务器，演示多客户端单点登录场景。

## 项目结构
```
oauth2-sso-client2-demo/
├── src/
│   ├── main/
│   │   ├── java/com/luban/oauth2ssoclientdemo/
│   │   │   ├── Oauth2SsoClient2DemoApplication.java  # 主启动类
│   │   │   ├── controller/                           # 控制器目录
│   │   │   ├── config/                               # 配置类目录
│   │   │   └── service/                              # 服务层目录
│   │   └── resources/
│   │       ├── application.yml                       # 应用配置
│   │       └── static/                               # 静态资源
│   └── test/                                         # 测试代码
├── pom.xml                                           # Maven配置
├── mvnw                                              # Maven包装器
└── mvnw.cmd                                          # Maven包装器(Windows)
```

## 核心功能

### 1. 多客户端SSO
- 与第一个客户端共享同一个授权服务器
- 演示真正的单点登录体验
- 在一个客户端登录后，另一个客户端自动登录

### 2. 独立会话管理
```yaml
server:
  port: 8082
  servlet:
    session:
      cookie:
        name: OAUTH2-CLIENT-SESSIONID8082  # 唯一Cookie名称
```

### 3. 相同的安全配置
使用相同的客户端配置但不同的服务端口：
- 客户端ID: client
- 客户端密钥: 123123  
- 授权服务器: http://localhost:8080

## 配置要点

### 应用配置 (application.yml)
```yaml
server:
  port: 8082  # 与第一个客户端不同的端口
  servlet:
    session:
      cookie:
        name: OAUTH2-CLIENT-SESSIONID${server.port}  # 动态Cookie名称

# 与第一个客户端相同的OAuth2配置
security:
  oauth2:
    client:
      client-id: client
      client-secret: 123123
      user-authorization-uri: http://localhost:8080/oauth/authorize
      access-token-uri: http://localhost:8080/oauth/token
    resource:
      token-info-uri: http://localhost:8080/oauth/check_token
```

### SSO配置类
```java
@SpringBootApplication
@EnableOAuth2Sso  // 启用单点登录
public class Oauth2SsoClient2DemoApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(Oauth2SsoClient2DemoApplication.class, args);
    }
}
```

## 技术特性

- **端口隔离**: 使用不同端口(8082)避免冲突
- **Cookie隔离**: 独特的Session Cookie名称防止冲突
- **配置共享**: 相同的OAuth2客户端配置
- **统一认证**: 共享授权服务器的认证状态

## 启动配置

服务端口: `8082`

启动命令:
```bash
cd oauth2-sso-client2-demo
mvn spring-boot:run
```

## 单点登录演示流程

### 场景1: 独立访问
1. 访问客户端1: `http://localhost:8081` → 重定向到登录页
2. 登录成功后可以访问客户端1的受保护资源
3. 访问客户端2: `http://localhost:8082` → 自动登录，无需再次输入凭据

### 场景2: 同时访问
1. 在浏览器中同时打开两个客户端
2. 在任一客户端登录
3. 刷新另一个客户端页面，自动变为已登录状态

### 场景3: 退出登录
1. 在任一客户端退出登录
2. 两个客户端的会话都会失效
3. 需要重新登录才能访问受保护资源

## API端点

### 1. 首页
```
GET http://localhost:8082/
```

### 2. 用户信息
```
GET http://localhost:8082/user
```

### 3. 退出登录
```
GET http://localhost:8082/logout
```

## 会话Cookie配置

为了防止多个SSO客户端之间的会话冲突，每个客户端配置了基于端口号的唯一Cookie名称：

- 客户端1(8081): `OAUTH2-CLIENT-SESSIONID8081`
- 客户端2(8082): `OAUTH2-CLIENT-SESSIONID8082`

这样确保了每个客户端有独立的会话存储，但同时共享授权服务器的认证状态。

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2 Client
- Spring Security OAuth2 AutoConfigure
- Spring Boot Starter Security
- Thymeleaf (用于前端页面展示)

## 测试建议

1. **同时启动**: 启动授权服务器和两个客户端应用
2. **浏览器测试**: 使用同一个浏览器访问两个客户端
3. **隐私模式**: 也可使用隐私模式测试登录状态隔离
4. **清除Cookie**: 测试前清除浏览器Cookie确保干净环境