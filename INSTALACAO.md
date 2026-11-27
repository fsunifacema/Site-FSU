# Instalação

## Requisitos

- [Node.js](https://nodejs.org) 20.9 ou mais novo, que já traz o npm.

## Passos

1. Instale as dependências na pasta do projeto:

   ```bash
   npm ci
   ```

   O `npm ci` instala exatamente as versões do `package-lock.json`.

2. Crie o arquivo de ambiente a partir do modelo:

   ```bash
   cp .env.example .env.local
   ```

   Preencha `SUPABASE_URL` e `SUPABASE_PUBLISHABLE_KEY` com os dados do projeto no Supabase. Não envie o `.env.local` para o repositório.

3. Rode o site:

   ```bash
   npm run dev
   ```

   Ele abre em http://localhost:3000.

## Outros comandos

| Comando | Para quê |
|---|---|
| `npm run build` | gera a versão de produção |
| `npm start` | roda a versão de produção (depois do build) |
| `npm run typecheck` | confere os tipos do TypeScript |
