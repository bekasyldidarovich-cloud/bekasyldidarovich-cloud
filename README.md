<img src="pro-hero.svg" width="100%" alt="Bekasyl Didarovich — Backend and Web Developer. Node.js, TypeScript, PostgreSQL. Available for internship. Taraz, Kazakhstan." />

<p align="center">
  <a href="mailto:bekasyldidarovich@gmail.com"><img src="https://img.shields.io/badge/Email-bekasyldidarovich@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://t.me/bekasylpanarbek"><img src="https://img.shields.io/badge/Telegram-@bekasylpanarbek-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://github.com/bekasyldidarovich-cloud?tab=repositories"><img src="https://img.shields.io/badge/GitHub-repositories-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

## About

Third-year **Information Technology** student at **Jambyl Innovative Higher College** (Taraz, Kazakhstan), focused on backend development. I build REST APIs with **Node.js, Express and TypeScript**, model relational data in **PostgreSQL with Prisma**, and care about the parts that make an API trustworthy: validation, authentication, rate limiting and clear error handling.

I'm looking for a **backend internship** where I can contribute to a real product, work in a team and grow through code review.

<img src="pro-capabilities.svg" width="100%" alt="What I do: API design, data layer, security" />

## Featured project

### [register-login](https://github.com/bekasyldidarovich-cloud/register-login) · Backend authentication API

Registration, JWT login and a protected profile endpoint, built with **Express, TypeScript, Prisma and PostgreSQL**. The focus is security: nothing from the client is trusted before it is validated.

<img src="pro-pipeline.svg" width="100%" alt="Request pipeline: Helmet, CORS, body limit, rate limit, Zod validation, JWT, Prisma, PostgreSQL" />

| Measure | Why | 
|---|---|
| **Zod validation** | Check type, format and length before touching the database |
| **Rate limiting** | 100 requests / 15 min per API, 10 per `/login` and `/register`, against brute force |
| **CORS whitelist** | The API is reachable from the browser only from allowed sites |
| **Helmet** | Secure HTTP headers |
| **Environment variables** | Secrets stay out of the code and are validated with Zod on startup |
| **Body size limit** | `express.json({ limit: "10kb" })` |
| **Consistent errors** | `{ "error": "...", "details": [...] }` with codes `400`, `401`, `409`, `429` |
| **Safe JWT payload** | The token holds only `userId`, never the user object with the password hash |

`Node.js` `Express 5` `TypeScript` `PostgreSQL` `Prisma` `JWT` `bcrypt` `Zod` `Helmet` `Docker`

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,nodejs,express,postgres,prisma,docker,git,github,vscode&theme=dark" alt="JavaScript, TypeScript, Node.js, Express, PostgreSQL, Prisma, Docker, Git, GitHub, VS Code" />
</p>

- **Languages:** JavaScript, TypeScript, SQL
- **Backend:** Node.js, Express.js, REST API
- **Databases:** PostgreSQL, Prisma ORM
- **Security:** JWT, bcrypt, Zod, Helmet
- **Tools:** Docker, Docker Compose, Git, GitHub, VS Code

## Education and languages

- **Jambyl Innovative Higher College**, Taraz — Information Technology, 3rd year (in progress)
- **Languages:** Kazakh (native), Russian (fluent), English (B1)

<a href="mailto:bekasyldidarovich@gmail.com"><img src="pro-cta.svg" width="100%" alt="Looking for a backend internship. Contact me." /></a>
