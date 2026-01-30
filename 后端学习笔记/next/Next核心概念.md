# NestJS 核心概念详解

## 📚 目录
1. [模块化（Module）](#1-模块化module)
2. [依赖注入（Dependency Injection）](#2-依赖注入dependency-injection)
3. [装饰器（Decorator）](#3-装饰器decorator)
4. [路由（Routing）](#4-路由routing)
5. [中间件（Middleware）](#5-中间件middleware)

---

## 1. 模块化（Module）

### 什么是模块化？

模块化是将应用程序组织成功能模块的方式。每个模块封装一组相关的功能，类似于前端的组件化思想。

### 模块的作用

- **代码组织**：将相关功能分组，便于维护
- **依赖管理**：明确模块之间的依赖关系
- **作用域隔离**：模块内的 providers 默认只在模块内可用
- **可重用性**：通过 exports 导出服务供其他模块使用

### 模块结构

```typescript
@Module({
  imports: [],      // 导入其他模块
  controllers: [],  // 注册控制器
  providers: [],    // 注册服务提供者
  exports: [],      // 导出服务供其他模块使用
})
export class MyModule {}
```

### 模块类型

#### 1. 功能模块（Feature Module）
按业务功能划分的模块，如 `UsersModule`、`ProductsModule`

```typescript
@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService], // 导出供其他模块使用
})
export class UsersModule {}
```

#### 2. 共享模块（Shared Module）
提供通用服务的模块，如 `DatabaseModule`、`ConfigModule`

```typescript
@Module({
  providers: [DatabaseService],
  exports: [DatabaseService], // 必须导出才能被其他模块使用
})
export class DatabaseModule {}
```

#### 3. 全局模块（Global Module）
使用 `@Global()` 装饰器，可以在任何地方使用，无需导入

```typescript
@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

### 模块导入示例

```typescript
// app.module.ts
@Module({
  imports: [
    UsersModule,      // 导入功能模块
    DatabaseModule,   // 导入数据库模块
    ConfigModule,     // 导入配置模块
  ],
})
export class AppModule {}
```

---

## 2. 依赖注入（Dependency Injection）

### 什么是依赖注入？

依赖注入是一种设计模式，让类不需要自己创建依赖对象，而是由外部（NestJS 容器）提供。

### 为什么需要依赖注入？

**没有依赖注入的问题：**
```typescript
class UsersService {
  private logger = new LoggerService(); // 硬编码依赖
  // ...
}
```

**使用依赖注入：**
```typescript
class UsersService {
  constructor(private logger: LoggerService) {} // 由框架注入
  // ...
}
```

### 优势

1. **解耦**：类不直接依赖具体实现
2. **可测试性**：可以轻松注入 mock 对象
3. **可维护性**：修改依赖实现不影响使用方
4. **灵活性**：可以动态切换实现

### 依赖注入的三种方式

#### 1. 构造函数注入（推荐）

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly logger: LoggerService,
    private readonly configService: ConfigService,
  ) {}
}
```

#### 2. 属性注入（使用 @Inject()）

```typescript
@Injectable()
export class UsersService {
  @Inject('CONFIG_OPTIONS')
  private configOptions: any;
}
```

#### 3. 可选依赖（使用 @Optional()）

```typescript
@Injectable()
export class UsersService {
  constructor(
    @Optional() private readonly logger?: LoggerService,
  ) {}
}
```

### 依赖注入的工作原理

1. **注册**：在模块的 `providers` 中注册服务
2. **标记**：使用 `@Injectable()` 标记可注入的类
3. **注入**：在构造函数中声明依赖
4. **解析**：NestJS 自动创建实例并注入

```typescript
// 1. 注册
@Module({
  providers: [UsersService, LoggerService],
})
export class UsersModule {}

// 2. 标记
@Injectable()
export class LoggerService {}

// 3. 注入
@Injectable()
export class UsersService {
  constructor(private logger: LoggerService) {}
}
```

### 循环依赖

如果两个服务相互依赖，需要使用 `forwardRef()`：

```typescript
@Injectable()
export class ServiceA {
  constructor(
    @Inject(forwardRef(() => ServiceB))
    private serviceB: ServiceB,
  ) {}
}

@Injectable()
export class ServiceB {
  constructor(
    @Inject(forwardRef(() => ServiceA))
    private serviceA: ServiceA,
  ) {}
}
```

---

## 3. 装饰器（Decorator）

### 什么是装饰器？

装饰器是 TypeScript 的特殊语法，用于修改类、方法、属性或参数的行为。NestJS 大量使用装饰器来定义路由、注入依赖等。

### 装饰器类型

#### 1. 类装饰器

```typescript
@Controller('users')  // 定义控制器和路由前缀
@Injectable()         // 标记可注入的类
@Module({})          // 定义模块
```

#### 2. 方法装饰器（路由装饰器）

```typescript
@Get()        // GET 请求
@Post()       // POST 请求
@Put()        // PUT 请求
@Delete()     // DELETE 请求
@Patch()      // PATCH 请求
@All()        // 所有 HTTP 方法
```

#### 3. 参数装饰器

```typescript
@Param('id')              // 获取路由参数
@Query('page')            // 获取查询参数
@Body()                   // 获取请求体
@Headers('authorization') // 获取请求头
@Req()                    // 获取 Express Request 对象
@Res()                    // 获取 Express Response 对象
@Ip()                     // 获取客户端 IP
@HostParam()              // 获取主机参数
```

#### 4. 其他装饰器

```typescript
@HttpCode(201)           // 设置响应状态码
@Header('Cache-Control', 'no-cache') // 设置响应头
@Redirect('https://example.com', 301) // 重定向
@UseGuards(AuthGuard)    // 使用守卫
@UseInterceptors(LoggingInterceptor) // 使用拦截器
@UsePipes(ValidationPipe) // 使用管道
```

### 装饰器组合使用

```typescript
@Controller('users')
export class UsersController {
  @Get(':id')
  @HttpCode(200)
  @Header('X-Custom', 'value')
  findOne(@Param('id') id: string) {
    return { id };
  }
}
```

### 自定义装饰器

```typescript
// 创建自定义参数装饰器
export const User = createParamDecorator(
  (data: string, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return data ? request.user?.[data] : request.user;
  },
);

// 使用
@Get('profile')
getProfile(@User() user: any) {
  return user;
}
```

---

## 4. 路由（Routing）

### 什么是路由？

路由定义了 URL 路径与处理函数之间的映射关系。

### 路由装饰器

#### 基本路由

```typescript
@Controller('users')
export class UsersController {
  @Get()           // GET /users
  findAll() {}

  @Get(':id')      // GET /users/:id
  findOne(@Param('id') id: string) {}

  @Post()          // POST /users
  create(@Body() dto: any) {}

  @Put(':id')      // PUT /users/:id
  update(@Param('id') id: string) {}

  @Delete(':id')   // DELETE /users/:id
  remove(@Param('id') id: string) {}
}
```

#### 路由参数

```typescript
@Get(':id')
findOne(@Param('id') id: string) {}

// 获取多个参数
@Get(':id/posts/:postId')
findPost(
  @Param('id') id: string,
  @Param('postId') postId: string,
) {}

// 获取所有参数
@Get(':id')
findOne(@Param() params: { id: string }) {}
```

#### 查询参数

```typescript
@Get()
findAll(
  @Query('page') page: number,
  @Query('limit') limit: number,
) {}
// GET /users?page=1&limit=10

// 获取所有查询参数
@Get()
findAll(@Query() query: { page: number; limit: number }) {}
```

#### 请求体

```typescript
@Post()
create(@Body() createUserDto: CreateUserDto) {}

// 获取部分请求体
@Post()
create(@Body('name') name: string) {}
```

#### 请求头

```typescript
@Get()
findAll(@Headers('authorization') auth: string) {}

// 获取所有请求头
@Get()
findAll(@Headers() headers: any) {}
```

### 路由通配符

```typescript
@Get('ab*cd')  // 匹配 abcd, ab_cd, ab123cd 等
findAll() {}
```

### 路由优先级

路由按注册顺序匹配，更具体的路由应该放在前面：

```typescript
@Get('users/profile')  // 这个应该在前
getProfile() {}

@Get('users/:id')      // 通配符路由在后
findOne() {}
```

### 状态码和响应头

```typescript
@Post()
@HttpCode(201)
@Header('Cache-Control', 'no-cache')
create() {}
```

---

## 5. 中间件（Middleware）

### 什么是中间件？

中间件是在路由处理器执行前执行的函数，可以访问请求对象、响应对象和下一个中间件函数。

### 中间件的作用

1. **日志记录**：记录请求信息
2. **认证授权**：验证用户身份
3. **数据转换**：修改请求或响应数据
4. **错误处理**：统一处理错误
5. **限流**：限制请求频率

### 中间件类型

#### 1. 函数式中间件（简单场景）

```typescript
export function logger(req: Request, res: Response, next: NextFunction) {
  console.log('Request...');
  next();
}
```

#### 2. 类中间件（推荐，可注入依赖）

```typescript
@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log('Request...');
    next();
  }
}
```

### 注册中间件

在模块的 `configure()` 方法中注册：

```typescript
@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    // 应用到所有路由
    consumer.apply(LoggerMiddleware).forRoutes('*');

    // 应用到特定路径
    consumer.apply(LoggerMiddleware).forRoutes('users');

    // 应用到特定 Controller
    consumer.apply(LoggerMiddleware).forRoutes(UsersController);

    // 排除某些路径
    consumer
      .apply(LoggerMiddleware)
      .exclude('users/(.*)')
      .forRoutes('*');

    // 多个中间件（按顺序执行）
    consumer
      .apply(LoggerMiddleware, AuthMiddleware)
      .forRoutes('users');
  }
}
```

### 全局中间件

在 `main.ts` 中注册全局中间件：

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.use(logger); // 函数式中间件
  await app.listen(3000);
}
```

### 中间件执行顺序

```
请求 → 全局中间件 → 模块中间件 → 路由处理器 → 响应
```

### 中间件示例

#### 日志中间件

```typescript
@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const start = Date.now();
    res.on('finish', () => {
      const duration = Date.now() - start;
      console.log(`${req.method} ${req.url} ${res.statusCode} - ${duration}ms`);
    });
    next();
  }
}
```

#### 认证中间件

```typescript
@Injectable()
export class AuthMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const token = req.headers.authorization;
    if (!token) {
      throw new UnauthorizedException('缺少认证令牌');
    }
    // 验证 token 并添加用户信息到请求对象
    (req as any).user = { id: 1, name: 'User' };
    next();
  }
}
```

---

## 📝 总结

### 模块化
- 组织代码结构
- 管理依赖关系
- 实现代码复用

### 依赖注入
- 解耦代码
- 提高可测试性
- 便于维护

### 装饰器
- 声明式编程
- 简化代码
- 增强可读性

### 路由
- 定义 API 端点
- 处理 HTTP 请求
- 提取请求参数

### 中间件
- 处理横切关注点
- 统一处理逻辑
- 增强功能

