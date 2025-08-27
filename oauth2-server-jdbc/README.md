# oauth2-server-jdbc 模块文档

## 模块概述
`oauth2-server-jdbc` 是基于数据库存储的完整OAuth2授权服务器实现，支持RBAC(基于角色的访问控制)和完整的令牌持久化。

## 项目结构
```
oauth2-server-jdbc/
├── src/
│   ├── main/
│   │   ├── java/com/luban/
│   │   │   ├── OAuth2ServerJdbcApplication.java  # 主启动类
│   │   │   ├── config/                           # 配置类目录
│   │   │   ├── controller/                       # 控制器目录
│   │   │   ├── service/                          # 服务层目录
│   │   │   ├── mapper/                           # MyBatis映射器
│   │   │   └── entity/                           # 实体类目录
│   │   └── resources/                            # 资源文件目录
│   └── test/                                     # 测试代码目录
├── oauth2.sql                                    # OAuth2核心表结构
├── oauth2-rbac.sql                               # RBAC相关表结构
├── pom.xml                                       # Maven配置文件
└── mvnw                                          # Maven包装器
```

## 数据库设计

### OAuth2核心表结构
```sql
-- 客户端配置表
CREATE TABLE oauth_client_details (
    client_id VARCHAR(128) PRIMARY KEY,
    client_secret VARCHAR(255),
    scope VARCHAR(255),
    authorized_grant_types VARCHAR(255),
    web_server_redirect_uri VARCHAR(255),
    access_token_validity INT,
    refresh_token_validity INT
);

-- 访问令牌表
CREATE TABLE oauth_access_token (
    token_id VARCHAR(255),
    token BLOB,
    authentication_id VARCHAR(128) PRIMARY KEY,
    user_name VARCHAR(255),
    client_id VARCHAR(255)
);

-- 刷新令牌表  
CREATE TABLE oauth_refresh_token (
    token_id VARCHAR(255),
    token BLOB,
    authentication BLOB
);
```

### RBAC权限表结构
```sql
-- 用户表
CREATE TABLE tb_user (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    password VARCHAR(64),
    email VARCHAR(50)
);

-- 角色表
CREATE TABLE tb_role (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(64),
    enname VARCHAR(64)
);

-- 权限表
CREATE TABLE tb_permission (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(64),
    enname VARCHAR(64),
    url VARCHAR(255)
);

-- 用户角色关联表
CREATE TABLE tb_user_role (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT,
    role_id BIGINT
);

-- 角色权限关联表
CREATE TABLE tb_role_permission (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    role_id BIGINT,
    permission_id BIGINT
);
```

## 核心功能

### 1. 数据库存储
- 客户端信息持久化到数据库
- 访问令牌和刷新令牌持久化存储
- 支持令牌的查询和撤销

### 2. RBAC权限控制
- 基于角色的访问权限管理
- 细粒度的权限控制
- 用户-角色-权限三级权限体系

### 3. 完整的OAuth2流程
支持所有标准的OAuth2授权类型：
- 授权码模式(Authorization Code)
- 简化模式(Implicit)
- 密码模式(Resource Owner Password Credentials)
- 客户端模式(Client Credentials)
- 刷新令牌(Refresh Token)

## 配置要点

### 数据源配置
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/oauth2_db
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
```

### OAuth2服务器配置
```java
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig extends AuthorizationServerConfigurerAdapter {
    
    @Autowired
    private DataSource dataSource;
    
    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.jdbc(dataSource); // 使用JDBC存储客户端信息
    }
}
```

## 技术特性

- **持久化存储**: 所有OAuth2相关数据持久化到数据库
- **事务支持**: 完整的数据库事务管理
- **MyBatis集成**: 使用MyBatis作为ORM框架
- **连接池**: 集成Druid或HikariCP连接池
- **SQL监控**: 支持SQL执行监控和优化

## 启动配置

默认端口: `8080`

启动前需要：
1. 创建MySQL数据库
2. 执行oauth2.sql和oauth2-rbac.sql初始化表结构
3. 配置数据库连接信息

启动命令:
```bash
cd oauth2-server-jdbc
mvn spring-boot:run
```

## 默认数据

初始化数据包含：
- 用户: fox / 加密密码
- 角色: 超级管理员
- 权限: 系统管理、用户管理、内容管理等
- 客户端: 默认客户端配置

## 依赖关系

- Spring Boot Starter Web
- Spring Security OAuth2
- MyBatis Spring Boot Starter
- MySQL Connector
- Druid/HikariCP连接池