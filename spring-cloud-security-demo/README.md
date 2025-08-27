# spring-cloud-security-demo 模块文档

## 模块概述
`spring-cloud-security-demo` 是基于Spring Cloud的微服务安全解决方案，演示了在微服务架构下如何实现统一的认证授权和API网关安全控制。

## 项目结构
```
spring-cloud-security-demo/
├── pom.xml                       # 父POM，管理所有子模块
├── auth-server/                  # 认证授权服务器
│   ├── pom.xml
│   ├── src/
│   └── db/                       # 数据库脚本
├── gateway-server/               # API网关服务器
│   ├── pom.xml
│   └── src/
├── order-server/                 # 订单服务
│   ├── pom.xml
│   └── src/
└── product-server/               # 产品服务
    ├── pom.xml
    └── src/
```

## 技术栈版本

- **Spring Boot**: 2.3.12.RELEASE
- **Spring Cloud**: Hoxton.SR12
- **Spring Cloud Alibaba**: 2.2.8.RELEASE
- **Java**: 1.8
- **Lombok**: 简化代码编写

## 各子模块功能

### 1. auth-server (认证授权服务器)
**端口**: 通常为 8080

**功能**:
- 统一的用户认证和授权
- OAuth2令牌颁发和管理
- 用户信息管理
- 与数据库集成的权限控制

**特性**:
- 基于数据库的客户端和用户存储
- 支持多种授权模式
- 集成Spring Security OAuth2

### 2. gateway-server (API网关服务器)
**端口**: 通常为 80 或 8080

**功能**:
- 统一的API入口和路由
- 请求认证和权限验证
- 流量控制和限流
- 请求转发和负载均衡

**特性**:
- 集成Spring Cloud Gateway
- JWT令牌验证和解析
- 路由规则配置
- 过滤器链安全控制

### 3. order-server (订单服务)
**端口**: 例如 8081

**功能**:
- 订单业务逻辑处理
- 订单数据管理
- 受保护的资源端点

**特性**:
- 微服务架构中的业务服务
- 需要网关认证后才能访问
- 独立的业务数据库

### 4. product-server (产品服务)
**端口**: 例如 8082

**功能**:
- 产品信息管理
- 商品数据维护
- 受保护的资源端点

**特性**:
- 另一个业务微服务
- 同样的安全保护机制
- 可能的产品数据库

## 安全架构设计

### 1. 统一认证
```
客户端 → Gateway → 转发到auth-server认证 → 返回JWT令牌
```

### 2. API访问流程
```
1. 客户端携带JWT访问Gateway
2. Gateway验证JWT有效性
3. Gateway根据路由规则转发到具体服务
4. 业务服务处理请求并返回结果
```

### 3. 权限控制层次
- **网关层**: 基础认证和路由控制
- **服务层**: 业务权限细粒度控制
- **数据层**: 数据访问权限控制

## 配置要点

### 父POM依赖管理
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>Hoxton.SR12</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>2.2.8.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 网关路由配置示例
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - StripPrefix=1
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

## 启动顺序

1. **认证服务器**: `auth-server`
2. **业务服务**: `order-server`, `product-server`
3. **API网关**: `gateway-server`
4. **客户端应用**: 访问网关进行测试

## 微服务通信

### 服务发现
- 使用Nacos或Eureka进行服务注册发现
- 网关通过服务名进行路由转发

### 安全通信
- 服务间通信使用安全令牌
- HTTPS加密传输
- 网络隔离和安全组策略

## 监控和治理

- **Spring Boot Admin**: 服务监控
- **Sleuth + Zipkin**: 分布式追踪
- **Prometheus + Grafana**: 指标监控
- **Sentinel**: 流量控制和熔断降级

## 部署架构

```
                    +-----------------+
                    |  客户端应用     |
                    +--------+--------+
                             |
                    +--------+--------+
                    |   API网关      |
                    +--------+--------+
                             |
        +--------------------+--------------------+
        |                    |                    |
+-------+--------+   +-------+--------+   +-------+--------+
| 认证服务器     |   |   订单服务     |   |   产品服务     |
+---------------+   +---------------+   +---------------+
```

## 依赖关系

- Spring Cloud Gateway
- Spring Cloud Security
- Spring Cloud OAuth2
- Nacos Discovery/Config
- Spring Boot Actuator
- Resilience4j/Sentinel