# 🎮 Daly Games

Uma aplicação web para descobrir jogos: confira o destaque do dia, explore o catálogo e pesquise por título.

Construída com **Next.js 13**, **React**, **TypeScript** e **Tailwind CSS**.

## ✨ Funcionalidades

- Jogo em destaque na página inicial
- Catálogo de jogos com acesso às páginas de detalhes
- Busca de jogos por título
- Página de perfil com seção de favoritos

## 🧰 Tecnologias

- [Next.js 13](https://nextjs.org/)
- [React 18](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)

## 🚀 Como executar

### Requisitos

- Node.js compatível com Next.js 13
- npm
- A URL da API utilizada pelo projeto

### Instalação

No PowerShell, a partir da raiz do repositório:

```powershell
Set-Location .\dalygames
npm ci
Copy-Item .env.example .env.local
```

Abra `dalygames/.env.local` e configure as variáveis:

| Variável | Descrição |
| --- | --- |
| `NEXT_API_URL` | URL base da API de jogos |
| `PROJECT_URL` | URL pública do projeto, usada nos metadados de compartilhamento |

Em seguida, inicie o servidor de desenvolvimento:

```powershell
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000).

## 🧪 Verificação e produção

```powershell
npm run lint
npm run build
npm run start
```

## 📁 Estrutura do projeto

```text
dalygames/
├── public/             # Imagens e outros arquivos estáticos
└── src/
    ├── app/            # Rotas e layout do App Router
    ├── components/     # Componentes compartilhados
    └── utils/types/    # Tipos compartilhados
```

## 🔐 Variáveis de ambiente

O arquivo `.env.example` serve como referência para a configuração local. Não versione arquivos `.env*` com valores privados.
