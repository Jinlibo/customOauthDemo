# oauth2-demo 模块文档

## 模块概述
`oauth2-demo` 是基础的OAuth2授权服务器实现模块，演示了基于内存存储的客户端配置管理。

## 项目结构
```
oauth2-demo/
├── src/
│   ├── main/
│   │   ├── java/com/luban/oauth2demo/
│   │   │   ├── Oauth2DemoApplication.java     # 主启动类
│   │   │   ├── config/                         # 配置类目录
│   │   │   │   ├── AuthorizationServerConfig.java
│   │   │   │   ├── AuthorizationServerConfig2.java
│   │   │   │   └── AuthorizationServerConfig3.java
│   │   │   ├── controller/                     # 控制器目录
│   │   │   └── service/                        # 服务层目录
│   │   └── resources/                          # 资源文件目录
│   └── test/                                   # 测试代码目录
├── pom.xml                                     # Maven配置文件
├── mvnw                                        # Maven包装器
└── mvnw.cmd                                    # Maven包装器(Windows)
```

## 核心功能

### 1. 授权服务器配置
- **AuthorizationServerConfig**: 基础授权服务器配置
- **AuthorizationServerConfig2**: 扩展配置版本
- **AuthorizationServerConfig3**: 高级配置版本

### 2. 支持的授权模式
- **授权码模式(Authorization Code)**: 
  ```
  http://localhost:8080/oauth/authorize?response_type=code&client_id=client&redirect_uri=http://www.baidu.com&scope=all
  ```
- **简化模式(Implicit)**: 
  ```
  http://localhost:8080/oauth/authorize?response_type=token&client_id=client&redirect_uri=http://www.baidu.com&scope=all
  ```

### 3. 客户端配置
```java
clients.inMemory()
    .withClient("client")                    // 客户端ID
    .secret(passwordEncoder.encode("123123")) // 客户端密钥
    .accessTokenValiditySeconds(3600)        // Token有效期(1小时)
    .refreshTokenValiditySeconds(864000)     // 刷新Token有效期(10天)
    .redirectUris("http://www.baidu.com")    // 重定向URI
    .scopes("all")                           // 权限范围
    .authorizedGrantTypes("authorization_code","implicit"); // 授权类型
```

## 技术特性

- **内存存储**: 客户端信息存储在内存中，适合开发和测试环境
- **表单认证**: 支持表单方式的客户端认证
- **多配置版本**: 提供多个配置类演示不同的配置方式
- **基础安全**: 集成Spring Security基础认证机制

## 启动配置

默认端口: `8080`

启动命令:
```bash
cd oauth2-demo
mvn spring-boot:run
```

## 测试端点

1. **获取授权码**: 
   ```
   GET http://localhost:8080/oauth/authorize?response_type=code&client_id=client&redirect_uri=http://www.baidu.com&scope=all
   ```

2. **获取访问令牌**:
   ```
   POST http://localhost:8080/oauth/token
   Content-Type: application/x-www-form-urlencoded
   
   grant_type=authorization_code&code={授权码}&client_id=client&client_secret=123123&redirect_uri=http://www.baidu.com
   ```

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2 AutoConfigure
- Spring Security Config