# Personal Finance Hub

基于 Laravel 13 构建的个人财务管理应用（原 Firefly III）。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | Laravel 13（PHP 8.5+） |
| 前端（v1） | Vue 2 + Laravel Mix + Bootstrap 3 |
| 前端（v2） | Vanilla JS + Vite + Bootstrap 5 + AdminLTE 4 |
| 数据库 | SQLite / MySQL / PostgreSQL（默认 SQLite） |
| 缓存 | File / Redis |
| 队列 | Sync / Redis |
| OAuth | Laravel Passport |

## 项目架构

```
├── app/              # 核心业务代码（FireflyIII 命名空间）
│   ├── Console/      # Artisan 命令
│   ├── Exceptions/   # 异常处理
│   ├── Http/         # 控制器、中间件、请求验证
│   ├── Models/       # Eloquent 模型
│   ├── Providers/    # 服务提供者
│   ├── Rules/        # 验证规则
│   ├── Services/     # 业务服务层
│   └── Support/      # 工具类（日历、搜索、导航等）
├── config/           # 配置文件（database.php, firefly.php 等）
├── database/         # 迁移文件、种子数据、工厂类
├── resources/
│   ├── assets/       # 前端源码（v1 Vue2 / v2 Vite）
│   ├── locales/      # 多语言翻译
│   ├── views/        # Twig / Blade 模板
│   └── lang/         # Laravel 语言包
├── routes/           # 路由定义（web, api, console, channels）
├── storage/          # 日志、缓存、SQLite 数据库
├── tests/            # 单元测试（PHPUnit 13）
│   ├── unit/         # 单元测试（373 个）
│   ├── integration/  # 集成测试
│   └── feature/      # 功能测试
└── public/           # Web 入口 + 编译后的静态资源
```

## 核心功能模块

- **账户管理**：资产、支出、收入、负债账户
- **交易管理**：支出/收入/转账，支持双条目记账
- **预算系统**：月度预算额度与支出跟踪
- **类别与标签**：灵活分类
- **账单与订阅**：周期性费用提醒
- **规则引擎**：基于条件的自动交易处理
- **储蓄罐**：目标储蓄追踪
- **报表**：支出分析、预算对比、分类汇总
- **REST API**：覆盖全部功能的 JSON API
- **双因素认证**：MFA 安全登录
- **OAuth 服务**：基于 Laravel Passport

## 运行方式

```bash
# Docker（推荐）
docker build -t personal-finance-hub .
docker run -d -p 8000:8000 --name personal-finance-hub personal-finance-hub

# 本地开发
cp .env.example .env
php artisan key:generate
touch storage/database/database.sqlite
php artisan migrate --force
php artisan serve --host=0.0.0.0 --port=8000
```

## 测试

```bash
php vendor/bin/phpunit -c phpunit.xml --testsuite unit --no-coverage
```

## 依赖

- **PHP 扩展**：bcmath, curl, fileinfo, iconv, intl, json, mbstring, openssl, pdo, session, simplexml, tokenizer, xml, xmlwriter, zip
- **Node.js**：v2 前端资源需 Vite 构建
