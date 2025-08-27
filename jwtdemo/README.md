# jwtdemo 模块文档

## 模块概述
`jwtdemo` 是专门的JWT(JSON Web Token)技术演示和实验模块，专注于JWT令牌的生成、验证和应用场景实践。

## 项目结构
```
jwtdemo/
├── src/
│   ├── main/
│   │   ├── java/com/luban/jwtdemo/
│   │   │   ├── JwtdemoApplication.java     # 主启动类
│   │   │   ├── bean/                        # 数据模型类
│   │   │   ├── config/                      # 配置类
│   │   │   ├── controller/                  # REST控制器
│   │   │   ├── filter/                      # 过滤器
│   │   │   ├── service/                     # 服务层
│   │   │   └── utils/                       # 工具类
│   │   └── resources/                       # 配置文件
│   └── test/                                # 测试代码
├── pom.xml                                  # Maven配置
├── mvnw                                     # Maven包装器
└── mvnw.cmd                                 # Maven包装器(Windows)
```

## 核心功能

### 1. JWT令牌生成
```java
public String generateToken(User user) {
    return Jwts.builder()
        .setSubject(user.getUsername())
        .claim("roles", user.getRoles())
        .setIssuedAt(new Date())
        .setExpiration(new Date(System.currentTimeMillis() + expiration))
        .signWith(SignatureAlgorithm.HS512, secretKey)
        .compact();
}
```

### 2. JWT令牌验证
```java
public boolean validateToken(String token) {
    try {
        Jwts.parser().setSigningKey(secretKey).parseClaimsJws(token);
        return true;
    } catch (Exception e) {
        return false;
    }
}
```

### 3. 令牌解析和信息提取
```java
public Claims parseToken(String token) {
    return Jwts.parser()
        .setSigningKey(secretKey)
        .parseClaimsJws(token)
        .getBody();
}
```

## JWT令牌结构

### Header (头部)
```json
{
  "alg": "HS512",
  "typ": "JWT"
}
```

### Payload (负载)
```json
{
  "sub": "username",
  "roles": ["ROLE_USER", "ROLE_ADMIN"],
  "iat": 1516239022,
  "exp": 1516242622
}
```

### Signature (签名)
```
HMACSHA512(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

## 配置要点

### 应用配置
```yaml
jwt:
  secret: mySecretKey # JWT签名密钥
  expiration: 3600000 # 令牌有效期(毫秒)
  header: Authorization # HTTP头名称
  token-prefix: Bearer  # Token前缀
```

### 安全配置
```java
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .addFilterBefore(jwtAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class)
            .authorizeRequests()
            .antMatchers("/auth/login").permitAll()
            .anyRequest().authenticated();
    }
}
```

## JWT过滤器实现

### 认证过滤器
```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                  HttpServletResponse response, 
                                  FilterChain filterChain) {
        
        String token = extractToken(request);
        if (token != null && jwtUtil.validateToken(token)) {
            Authentication auth = getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        filterChain.doFilter(request, response);
    }
}
```

## 技术特性

### 1. 多种签名算法支持
- **HS256/HS384/HS512**: 对称密钥算法
- **RS256/RS384/RS512**: 非对称密钥算法
- **ES256/ES384/ES512**: 椭圆曲线算法

### 2. 令牌管理
- 自动过期处理
- 刷新令牌机制
- 黑名单管理

### 3. 安全特性
- 数字签名防篡改
- 有效期控制
- 自定义声明

## API端点

### 1. 登录获取令牌
```
POST /auth/login
Content-Type: application/json

{
  "username": "user",
  "password": "password"
}

响应:
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600
}
```

### 2. 受保护资源访问
```
GET /api/protected
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 3. 令牌验证
```
POST /auth/validate
Authorization: Bearer {token}
```

### 4. 令牌刷新
```
POST /auth/refresh
Authorization: Bearer {refreshToken}
```

## 错误处理

### 无效令牌
```json
{
  "error": "invalid_token",
  "message": "JWT token is invalid"
}
```

### 过期令牌
```json
{
  "error": "token_expired", 
  "message": "JWT token has expired"
}
```

### 权限不足
```json
{
  "error": "access_denied",
  "message": "Insufficient permissions"
}
```

## 最佳实践

### 1. 密钥管理
- 使用强随机密钥
- 定期轮换密钥
- 不同环境使用不同密钥

### 2. 令牌设计
- 包含最小必要信息
- 设置合理的有效期
- 使用合适的签名算法

### 3. 安全考虑
- HTTPS传输
- 防止XSS攻击
- 适当的日志记录

## 依赖关系

- Spring Boot Starter Web
- Spring Security
- JJWT (Java JWT库)
- Lombok
- Spring Boot Starter Validation