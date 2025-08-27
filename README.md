# Spring Security OAuth2 学习项目

## 项目概述

这是一个完整的Spring Security OAuth2学习项目，包含了从基础到高级的各种认证授权场景实现。项目采用模块化设计，每个模块都专注于特定的技术点，便于学习和理解。

## 项目结构

```
vip-spring-security-oauth2/
├── oauth2-demo/                 # 基础授权服务器(内存存储)
├── oauth2-jwt-demo/            # JWT令牌演示
├── oauth2-server-jdbc/         # 数据库存储授权服务器
├── oauth2-resource/            # 资源服务器
├── oauth2-sso-client-demo/     # SSO客户端1(8081)
├── oauth2-sso-client2-demo/    # SSO客户端2(8082)
├── spring-cloud-security-demo/ # 微服务安全方案
├── jwtdemo/                    # 纯JWT技术演示
└── pom.xml                     # 父项目配置
```

## 模块功能说明

### 核心模块

| 模块 | 端口 | 功能描述 | 技术特点 |
|------|------|----------|----------|
| oauth2-demo | 8080 | 基础授权服务器 | 内存存储, 表单认证 |
| oauth2-jwt-demo | - | JWT令牌演示 | JWT生成验证, 自包含令牌 |
| oauth2-server-jdbc | 8080 | 数据库授权服务器 | 数据库存储, RBAC权限 |
| oauth2-resource | 8090 | 资源服务器 | 令牌验证, API保护 |
| oauth2-sso-client-demo | 8081 | SSO客户端1 | 单点登录, 会话管理 |
| oauth2-sso-client2-demo | 8082 | SSO客户端2 | 多客户端SSO演示 |

### 高级模块

| 模块 | 子模块 | 功能描述 |
|------|--------|----------|
| spring-cloud-security-demo | auth-server | 微服务认证服务器 |
| | gateway-server | API网关安全控制 |
| | order-server | 订单业务服务 |
| | product-server | 产品业务服务 |
| jwtdemo | - | 纯JWT技术实践 |

## 技术栈

- **核心框架**: Spring Boot 2.3.x, Spring Security 5.x
- **安全协议**: OAuth2, JWT, OpenID Connect
- **数据库**: MySQL, 内存数据库
- **持久层**: MyBatis, JDBC
- **微服务**: Spring Cloud, Spring Cloud Gateway
- **构建工具**: Maven
- **Java版本**: 1.8

## 学习路径

### 初级阶段
1. **oauth2-demo**: 理解OAuth2基本概念和授权流程
2. **oauth2-resource**: 学习资源服务器配置和令牌验证
3. **oauth2-sso-client-demo**: 体验单点登录

### 中级阶段  
4. **oauth2-server-jdbc**: 掌握数据库存储和RBAC权限
5. **oauth2-jwt-demo**: 学习JWT令牌技术
6. **jwtdemo**: 深入理解JWT实现原理

### 高级阶段
7. **spring-cloud-security-demo**: 微服务架构下的安全方案
8. **多客户端SSO**: 理解真正的单点登录机制

## 快速开始

### 环境要求
- JDK 1.8+
- Maven 3.6+
- MySQL 5.7+ (可选)
- IDE (IntelliJ IDEA推荐)

### 运行步骤

1. **克隆项目**
   ```bash
   git clone <项目地址>
   cd vip-spring-security-oauth2
   ```

2. **运行基础演示**
   ```bash
   # 运行授权服务器
   cd oauth2-demo
   mvn spring-boot:run
   
   # 运行资源服务器(新终端)
   cd oauth2-resource  
   mvn spring-boot:run
   
   # 运行SSO客户端(新终端)
   cd oauth2-sso-client-demo
   mvn spring-boot:run
   ```

3. **访问应用**
   - 授权服务器: http://localhost:8080
   - 资源服务器: http://localhost:8090  
   - SSO客户端: http://localhost:8081

## 授权流程演示

### 授权码模式
```
1. 访问: http://localhost:8080/oauth/authorize?response_type=code&client_id=client&redirect_uri=http://www.baidu.com&scope=all
2. 登录后获取授权码
3. 使用授权码换取访问令牌
```

### 简化模式
```
1. 访问: http://localhost:8080/oauth/authorize?response_type=token&client_id=client&redirect_uri=http://www.baidu.com&scope=all
2. 登录后直接获取访问令牌
```

## 配置说明

### 通用配置
- 客户端ID: `client`
- 客户端密钥: `123123`
- 重定向URI: `http://www.baidu.com`
- 权限范围: `all`

### 数据库配置(如使用)
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/oauth2_db
    username: root
    password: password
```

## 常见问题

### 1. 端口冲突
各个模块使用不同端口，确保端口不被占用：
- 授权服务器: 8080
- 资源服务器: 8090  
- SSO客户端1: 8081
- SSO客户端2: 8082

### 2. 数据库连接
如果使用数据库存储，需要先创建数据库并执行SQL脚本。

### 3. 依赖下载
首次运行可能需要下载依赖，请确保网络通畅。

## 扩展学习

### 安全最佳实践
- 使用HTTPS加密通信
- 定期轮换密钥
- 实施适当的日志监控
- 防止常见Web攻击(XSS, CSRF等)

### 性能优化
- 令牌缓存策略
- 数据库查询优化
- 微服务间通信优化

### 生产部署
- Docker容器化部署
- Kubernetes编排管理
- 监控和告警配置

## 贡献指南

1. Fork本项目
2. 创建特性分支
3. 提交更改
4. 推送到分支
5. 创建Pull Request

## 许可证

本项目基于MIT许可证开源，详见LICENSE文件。

## 参考资料

- [Spring Security官方文档](https://spring.io/projects/spring-security)
- [OAuth2官方规范](https://oauth.net/2/)
- [JWT RFC 7519](https://tools.ietf.org/html/rfc7519)
- [Spring Cloud官方文档](https://spring.io/projects/spring-cloud)

## 联系方式

如有问题或建议，请通过以下方式联系：
- 创建Issue
- 发送邮件
- 提交Pull Request

---

**Happy Coding! 🚀**