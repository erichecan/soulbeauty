# Soul Beauty Healing Center

![Soul Beauty services and practitioner care](assets/readme/soulbeauty-hero.svg)

> Explore services, practitioners, and appointment options in one calm, welcoming space.

The Soul Beauty Healing Center website presents service offerings, practitioner information, testimonials, and appointment links. Site content and settings are read from the project database.

## Run locally

Requires Node.js and a PostgreSQL database configured with `DATABASE_URL`.

```bash
npm install
npm run dev
```

Use `npm run build` for a production build. Database generation and seed scripts are listed in `package.json`.

## Stack

Next.js, React, TypeScript, Prisma, and PostgreSQL.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
