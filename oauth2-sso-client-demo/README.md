# oauth2-sso-client-demo 模块文档

## 模块概述
`oauth2-sso-client-demo` 是第一个单点登录(SSO)客户端应用，演示了如何集成OAuth2授权服务器实现单点登录功能。

## 项目结构
```
oauth2-sso-client-demo/
├── src/
│   ├── main/
│   │   ├── java/com/luban/oauth2ssoclientdemo/
│   │   │   ├── Oauth2SsoClientDemoApplication.java  # 主启动类
│   │   │   ├── controller/                          # 控制器目录
│   │   │   │   └── UserController.java              # 用户控制器
│   │   │   ├── config/                              # 配置类目录
│   │   │   └── service/                             # 服务层目录
│   │   └── resources/
│   │       ├── application.yml                      # 应用配置
│   │       └── static/                              # 静态资源
│   └── test/                                        # 测试代码
├── pom.xml                                          # Maven配置
├── mvnw                                             # Maven包装器
└── mvnw.cmd                                         # Maven包装器(Windows)
```

## 核心功能

### 1. 单点登录集成
- 使用 `@EnableOAuth2Sso` 注解启用SSO功能
- 自动重定向到授权服务器进行认证
- 支持会话管理和用户信息获取

### 2. 用户信息管理
```java
@RestController
public class UserController {
    
    @GetMapping("/user")
    public Principal user(Principal principal) {
        return principal;
    }
    
    @GetMapping("/userInfo")
    public Map<String, Object> userInfo(@AuthenticationPrincipal OAuth2User principal) {
        return principal.getAttributes();
    }
}
```

### 3. 会话管理
- 独立的Session Cookie配置防止冲突
- 支持多客户端同时登录
- 自动处理令牌刷新和续期

## 配置要点

### 应用配置 (application.yml)
```yaml
server:
  port: 8081
  servlet:
    session:
      cookie:
        name: OAUTH2-CLIENT-SESSIONID${server.port}  # 防止Cookie冲突

security:
  oauth2:
    client:
      client-id: client                 # 客户端ID
      client-secret: 123123            # 客户端密钥
      user-authorization-uri: http://localhost:8080/oauth/authorize  # 授权端点
      access-token-uri: http://localhost:8080/oauth/token           # 令牌端点
    resource:
      token-info-uri: http://localhost:8080/oauth/check_token       # 令牌验证端点
```

### SSO配置类
```java
@Configuration
@EnableOAuth2Sso
public class SsoConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
            .antMatchers("/", "/login**").permitAll()
            .anyRequest().authenticated()
            .and()
            .logout().logoutSuccessUrl("/");
    }
}
```

## 技术特性

- **自动重定向**: 未认证用户自动跳转到登录页面
- **令牌管理**: 自动处理访问令牌的获取和刷新
- **用户信息**: 轻松获取认证用户信息
- **会话隔离**: 多客户端会话隔离防止冲突
- **安全配置**: 基于Spring Security的安全配置

## 启动配置

服务端口: `8081`

启动命令:
```bash
cd oauth2-sso-client-demo
mvn spring-boot:run
```

## 访问流程

1. 访问客户端应用: `http://localhost:8081`
2. 自动重定向到授权服务器登录页面
3. 用户输入凭据进行认证
4. 授权服务器重定向回客户端并携带授权码
5. 客户端使用授权码获取访问令牌
6. 客户端存储令牌并显示受保护内容

## API端点

### 1. 首页
```
GET http://localhost:8081/
```

### 2. 用户信息
```
GET http://localhost:8081/user
```

### 3. 详细用户信息
```
GET http://localhost:8081/userInfo
```

### 4. 退出登录
```
GET http://localhost:8081/logout
```

## 会话管理

为了防止多个SSO客户端之间的Cookie冲突，每个客户端配置了唯一的Session Cookie名称：
```yaml
servlet:
  session:
    cookie:
      name: OAUTH2-CLIENT-SESSIONID8081  # 端口号作为标识
```

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2 Client
- Spring Security OAuth2 AutoConfigure
- Thymeleaf (可选，用于前端页面)
- Spring Boot Starter Security