# Instituto Muito Mais Vida — Site Institucional

https://institutomuitomaisvida.com.br
Site institucional desenvolvido como projeto de extensão universitária, com o objetivo de ampliar a presença digital do Instituto Muito Mais Vida e facilitar o acesso da comunidade às informações sobre os projetos sociais, culturais e esportivos da organização.

---

## Sobre o projeto

O Instituto Muito Mais Vida é uma organização voltada ao desenvolvimento social de comunidades locais. Este site foi construído para apresentar os programas e iniciativas da instituição, centralizar a galeria de fotos e oferecer um canal de contato direto com o público.

O desenvolvimento foi realizado no contexto de um projeto de extensão universitária, onde o conhecimento técnico adquirido em sala de aula foi aplicado em benefício de uma causa real. Para acelerar partes do desenvolvimento e explorar tecnologias modernas além do escopo tradicional do curso, contou-se com o apoio de ferramentas de IA generativa — decisão alinhada com o orientador do projeto.

---

## Funcionalidades

- Páginas institucionais: projetos esportivos, educacionais e culturais
- Galeria de imagens com gerenciamento
- Formulário de contato com envio de e-mail
- Painel administrativo com controle de acesso por perfil (admin / editor)
- Edição de Política de Privacidade e Termos de Serviço diretamente pelo painel
- Gerenciamento de usuários
- Autenticação segura

---

## Stack tecnológica

### Frontend — `apps/web`

| Tecnologia | O que é |
|---|---|
| [React 18](https://react.dev/) | Biblioteca JavaScript para construção de interfaces. Os componentes são blocos reutilizáveis de UI. |
| [Vite](https://vitejs.dev/) | Ferramenta de build moderna — substitui o webpack tradicional e é muito mais rápida em desenvolvimento. |
| [React Router DOM v7](https://reactrouter.com/) | Gerencia a navegação entre páginas sem recarregar o browser (SPA). |
| [Tailwind CSS](https://tailwindcss.com/) | Framework de CSS utilitário — estilização diretamente nas classes HTML/JSX. |
| [shadcn/ui](https://ui.shadcn.com/) | Coleção de componentes de interface (botões, modais, formulários) construídos sobre Radix UI. |
| [Radix UI](https://www.radix-ui.com/) | Primitivos de acessibilidade que sustentam os componentes do shadcn. |
| [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) | Gerenciamento e validação de formulários. |
| [Framer Motion](https://www.framer.com/motion/) | Biblioteca de animações para React. |
| [Lucide React](https://lucide.dev/) | Pacote de ícones SVG. |
| [PocketBase JS SDK](https://pocketbase.io/docs/client-side-sdks/) | Client para comunicação com o banco de dados/auth. |

### Backend — `apps/api`

| Tecnologia | O que é |
|---|---|
| [Node.js](https://nodejs.org/) + [Express 5](https://expressjs.com/) | Servidor HTTP que atua como intermediário entre o frontend e o PocketBase. |
| [Helmet](https://helmetjs.github.io/) | Adiciona cabeçalhos HTTP de segurança automaticamente. |
| [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) | Limita o número de requisições por IP para prevenir abusos. |
| [CORS](https://github.com/expressjs/cors) | Controla quais origens podem fazer requisições à API. |
| [Morgan](https://github.com/expressjs/morgan) | Logger de requisições HTTP. |

### Banco de dados / Auth — `apps/pocketbase`

| Tecnologia | O que é |
|---|---|
| [PocketBase](https://pocketbase.io/) | Backend completo em um único executável: banco SQLite, autenticação, storage de arquivos e API REST. |

---

## Estrutura do repositório

```
.
├── apps/
│   ├── web/          # Frontend React + Vite
│   │   ├── src/
│   │   │   ├── components/   # Componentes reutilizáveis
│   │   │   ├── pages/        # Páginas da aplicação
│   │   │   ├── contexts/     # Context API (autenticação)
│   │   │   ├── hooks/        # Hooks customizados
│   │   │   └── lib/          # Clients (PocketBase, API)
│   │   └── plugins/          # Plugins Vite customizados
│   ├── api/          # Backend Express (Node.js)
│   └── pocketbase/   # Banco de dados + migrations + hooks
└── package.json      # Raiz do monorepo (npm workspaces)
```

---

## Pré-requisitos

- Node.js `>= 20` (veja `.nvmrc`)
- npm `>= 9`
- PocketBase binary (veja `apps/pocketbase/.pocketbase-version`)

## Instalação

```bash
# Clone o repositório
git clone https://github.com/<seu-usuario>/<repo>.git
cd <repo>

# Instale todas as dependências do monorepo
npm install

# Configure as variáveis de ambiente
cp apps/api/.env.example apps/api/.env
# Edite o arquivo .env com os valores corretos
```

## Rodando em desenvolvimento

```bash
npm run dev
```

Isso sobe os três serviços em paralelo:
- **Frontend**: `http://localhost:3000`
- **API**: porta configurada no `.env`
- **PocketBase**: painel em `http://localhost:8090/_/`

---

## Deploy

Antes de qualquer deploy em produção, consulte o arquivo [`SECURITY.md`](./SECURITY.md) — ele contém o checklist completo de variáveis de ambiente, configurações do PocketBase e boas práticas de segurança.

---

## Contexto acadêmico

Este projeto foi desenvolvido como atividade de **extensão universitária**, com foco em aplicar na prática os conteúdos vistos em sala de aula para beneficiar uma comunidade real. A escolha por tecnologias modernas (além do WordPress originalmente sugerido) foi deliberada: o objetivo foi aprofundar o aprendizado técnico enquanto se entregava um produto mais completo e adequado às necessidades da instituição.

---

## Licença

Projeto desenvolvido para fins acadêmicos e sociais. Todos os direitos sobre a identidade visual e conteúdo pertencem ao Instituto Muito Mais Vida.
