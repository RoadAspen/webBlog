# **NestJS + Prisma + PostgreSQL(pgvector)**

---

# 1. 安装 Prisma

在 NestJS 项目根目录执行：

```bash
npm install prisma --save-dev
npm install @prisma/client
```

---

# 2. 初始化 Prisma

```bash
npx prisma init
```

会生成：

```text
project/
├── prisma/
│   └── schema.prisma
├── .env
```

---

# 3. 配置数据库连接

修改 `.env`

```env
DATABASE_URL="postgresql://ragflow:password@your-server-ip:5432/ragflowdb?schema=public"
```

例如：

```env
DATABASE_URL="postgresql://ragflow:123456@47.xx.xx.xx:5432/ragflowdb?schema=public"
```

---

# 4. 编写 schema.prisma

先从用户表开始：

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  USER
  ADMIN
}

enum UserStatus {
  ACTIVE
  DISABLED
}

model User {
  id           BigInt @id @default(autoincrement())

  username     String @unique
  email        String? @unique

  passwordHash String

  role         UserRole   @default(USER)
  status       UserStatus @default(ACTIVE)

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```

---

# 5. 创建数据库表

执行：

```bash
npx prisma migrate dev --name init
```

Prisma 会：

```text
生成 SQL
↓
执行 SQL
↓
生成 Migration
↓
生成 Prisma Client
```

目录会变成：

```text
prisma/
├── schema.prisma
└── migrations/
```

---

# 6. 创建 Prisma Module

推荐单独创建：

```text
src/
└── prisma/
    ├── prisma.module.ts
    └── prisma.service.ts
```

---

## prisma.service.ts

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService
  extends PrismaClient
  implements OnModuleInit
{
  async onModuleInit() {
    await this.$connect();
  }
}
```

---

## prisma.module.ts

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

这里加：

```ts
@Global()
```

这样全项目都能注入。

---

# 7. 注册 PrismaModule

在 `app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [PrismaModule],
})
export class AppModule {}
```

---

# 8. 在 Service 中使用

例如用户模块：

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@/prisma/prisma.service';

@Injectable()
export class UserService {
  constructor(
    private readonly prisma: PrismaService,
  ) {}

  async findAll() {
    return this.prisma.user.findMany();
  }
}
```

就像 Java 里注入 Repository 一样。

---

# 9. 验证是否连接成功

写一个测试接口：

```ts
@Get()
async list() {
  return this.userService.findAll();
}
```

访问：

```text
GET /user
```

如果能返回：

```json
[]
```

说明：

* PostgreSQL连接成功
* Prisma工作正常
* NestJS注入正常

---

# 10. 你的项目下一步应该建哪些模型

对于 RAG 系统，我建议先有：

```text
User
Document
DocumentChunk
```

对应：

```prisma
model User {}
model Document {}
model DocumentChunk {}
```

等上传、切片、检索跑通后，再增加：

```prisma
model KnowledgeBase {}
model ChatSession {}
model ChatMessage {}
```

---

## 推荐目录结构

```text
src/
├── prisma/
│   ├── prisma.module.ts
│   └── prisma.service.ts
│
├── modules/
│   ├── auth/
│   ├── user/
│   ├── document/
│   ├── knowledge/
│   └── chat/
│
└── common/
```

而数据库结构统一维护在：

```text
prisma/
└── schema.prisma
```

这是 NestJS + Prisma 项目最常见、最容易维护的组织方式。
