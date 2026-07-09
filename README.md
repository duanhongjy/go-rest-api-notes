# Go REST API — 工程实践学习笔记

基于 [go-rest-api](https://github.com/nicobistolfi/go-rest-api) 的深度代码审计笔记 — 理解 Go 后端工程的项目结构、中间件模式和生产级实践。

## 我学到了什么

### 1. Go 项目标准布局

```
cmd/api/main.go          # 入口：配置 → 路由 → 启动 → 优雅关闭
internal/api/            # 业务代码（不对外暴露）
  ├── routes.go          # 路由分组 + 中间件挂载
  ├── handlers.go        # HTTP Handler
  └── middleware/        # 中间件实现
pkg/                     # 可复用库（对外暴露）
  ├── auth/jwt.go        # JWT 工具
  └── logger/            # 结构化日志
```

**设计哲学**：`internal` 放不对外暴露的业务代码，`pkg` 放可被外部 import 的通用库。这是 Go 社区的惯例。

### 2. 中间件洋葱模型

```
请求 → Recovery → CORS → Logger → RateLimiter → Auth → VerifyToken → Handler
```

每一层职责单一：
- **Recovery**：panic 恢复，防止一个请求崩溃影响整个服务
- **CORS**：跨域处理
- **Logger**：结构化日志（Zap）
- **RateLimiter**：令牌桶限流（`golang.org/x/time/rate`）
- **Auth + VerifyToken**：JWT 鉴权链

### 3. 路由分组设计

```go
// Public: 无需认证
public.GET("/health", HealthCheck)
public.GET("/ping", Ping)
public.POST("/register", Register)

// Auth: 获取 Token
auth.POST("/token", GetToken)

// Protected: 需要认证
protected.GET("/profile", GetProfile)
```

### 4. 优雅关闭

```go
quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit // block until signal

ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
srv.Shutdown(ctx) // 等待现有请求处理完
```

### 5. 测试金字塔（6 级）

| 级别 | 类型 | 目的 |
|------|------|------|
| L1 | 单元测试 | 函数级正确性 |
| L2 | 集成测试 | 模块间交互 |
| L3 | 契约测试 | API 接口兼容性 |
| L4 | E2E 测试 | 端到端流程 |
| L5 | 性能测试 | 吞吐量/延迟 |
| L6 | 安全测试 | 漏洞扫描 |

## 面试能讲清的技术点

- Go 项目标准布局（`cmd/internal/pkg`）
- Gin 框架的路由分组和中间件链
- 洋葱模型：每一层中间件的职责和顺序
- 优雅关闭：signal → context → timeout → shutdown
- 令牌桶限流原理
- JWT 鉴权流程
- Go 的依赖注入 vs Java Spring 的 DI 容器

## 参考

- 原项目：[nicobistolfi/go-rest-api](https://github.com/nicobistolfi/go-rest-api) (MIT)
- Go 项目布局标准：[golang-standards/project-layout](https://github.com/golang-standards/project-layout)
