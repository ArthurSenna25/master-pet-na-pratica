# Master Pet na Prática

Landing pages do **Master Pet na Prática**, marca de estética animal da Camila Becari (Lins, SP), para divulgar o curso de banhista iniciante e a mentoria.

**Demo:** https://master-pet-na-pratica.vercel.app

## Stack

- **Next.js** (App Router) e **React**
- **GSAP** para animações
- **Drizzle ORM** com **Neon** (Postgres serverless)
- **better-auth** para autenticação e **Zod** para validação
- **Vitest** (testes unitários) e **Playwright** (testes end-to-end)
- Deploy na **Vercel**

## Rodando localmente

```bash
git clone https://github.com/ArthurSenna25/master-pet-na-pratica.git
cd master-pet-na-pratica
npm install
cp .env.example .env.local   # preencha as variáveis
npm run dev
```

Outros comandos: `npm run build`, `npm run lint`, `npm test` e `npm run e2e`.

## Autor

Desenvolvido por [Arthur de Senna](https://github.com/ArthurSenna25) · [LinkedIn](https://www.linkedin.com/in/arthurdesenna)
