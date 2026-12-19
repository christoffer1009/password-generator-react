# Password Generator — Front-end 🔐

Interface em React + TypeScript do gerador de senhas. Ela consome a API em Go do repositório parceiro: [password-generator](https://github.com/christoffer1009/password-generator).

## Como funciona

Você escolhe as opções da senha na tela e o front chama `GET http://localhost:3000/api/v2/generate` (via Axios), exibindo a senha gerada pela API.

## Stack

- **React 18 + TypeScript**
- **Vite** para dev/build, **Tailwind CSS** para estilos e **Axios** para HTTP

## Como rodar

Primeiro suba a API seguindo o README do [password-generator](https://github.com/christoffer1009/password-generator) (ela precisa estar em `localhost:3000`). Depois:

```bash
git clone https://github.com/christoffer1009/password-generator-react.git
cd password-generator-react
npm install
npm run dev
```

## Status

Projeto de 2024, mantido como registro de portfólio. Um remake do par (API + front) está planejado.
