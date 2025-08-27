# oauth2-resource 模块文档

## 模块概述
`oauth2-resource` 是受保护的资源服务器模块，演示了如何保护API端点并要求OAuth2访问令牌进行认证。

## 项目结构
```
oauth2-resource/
├── src/
│   ├── main/
│   │   ├── java/com/luban/
│   │   │   ├── OAuth2ResourceApplication.java  # 主启动类
│   │   │   ├── config/                         # 资源服务器配置
│   │   │   ├── controller/                     # REST控制器
│   │   │   ├── service/                        # 业务服务层
│   │   │   ├── mapper/                         # MyBatis数据映射
│   │   │   └── entity/                         # 数据实体
│   │   └── resources/                          # 配置文件
│   └── test/                                   # 测试代码
├── resource.sql                                # 资源数据初始化SQL
├── pom.xml                                     # Maven配置
└── mvnw                                        # Maven包装器
```

## 核心功能

### 1. 资源保护
- 使用OAuth2令牌保护API端点
- 支持基于角色的访问控制(RBAC)
- 细粒度的权限验证

### 2. 令牌验证
- 与授权服务器集成验证访问令牌
- 支持远程令牌验证和本地JWT验证
- 自动处理令牌过期和刷新

### 3. API端点保护
```java
@RestController
@RequestMapping("/api")
public class ResourceController {
    
    @PreAuthorize("hasAuthority('READ')")
    @GetMapping("/public")
    public String publicResource() {
        return "Public Resource";
    }
    
    @PreAuthorize("hasAuthority('WRITE')")
    @PostMapping("/protected")
    public String protectedResource() {
        return "Protected Resource";
    }
}
```

## 配置要点

### 资源服务器配置
```yaml
security:
  oauth2:
    resource:
      token-info-uri: http://localhost:8080/oauth/check_token
      # 或者使用JWT
      # jwt:
      #   key-uri: http://localhost:8080/oauth/token_key
```

### 安全配置
```java
@Configuration
@EnableResourceServer
public class ResourceServerConfig extends ResourceServerConfigurerAdapter {
    
    @Override
    public void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
            .antMatchers("/public/**").permitAll()
            .antMatchers("/protected/**").authenticated()
            .anyRequest().authenticated();
    }
}
```

## 技术特性

- **资源服务器**: 专门的资源保护服务器
- **令牌自省**: 支持远程令牌验证端点
- **权限控制**: 基于Spring Security的权限验证
- **RESTful API**: 提供标准的REST接口
- **错误处理**: 统一的认证错误响应

## 启动配置

默认端口: `8090` (可配置)

启动命令:
```bash
cd oauth2-resource
mvn spring-boot:run
```

## API端点示例

### 1. 公开接口 (无需认证)
```
GET http://localhost:8090/api/public
```

### 2. 受保护接口 (需要认证)
```
GET http://localhost:8090/api/protected
Authorization: Bearer {access_token}
```

### 3. 用户信息接口
```
GET http://localhost:8090/api/userinfo
Authorization: Bearer {access_token}
```

## 令牌验证流程

1. 客户端携带访问令牌访问资源服务器
2. 资源服务器向授权服务器验证令牌有效性
3. 授权服务器返回令牌信息和用户权限
4. 资源服务器根据权限决定是否允许访问
5. 返回相应的资源数据或错误信息

## 错误响应

### 无效令牌
```json
{
  "error": "invalid_token",
  "error_description": "Access token expired"
}
```

### 权限不足
```json
{
  "error": "insufficient_scope",
  "error_description": "Insufficient scope for this resource"
}
```

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2 Resource Server
- MyBatis Spring Boot Starter
- Spring Security Config
- 数据库驱动(MySQL/其他)