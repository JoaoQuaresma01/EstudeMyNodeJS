# 🎓 EstudeMy - Plataforma de Estudos Gamificada

<div align="center">

![EstudeMy Logo](frontend/public/svg/EstudeMyLogo.svg)

**Uma plataforma de estudos gamificada que torna o aprendizado mais dinâmico e envolvente para jovens e estudantes.**

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>

---

## 📋 Índice

- [📝 Sobre o Projeto](#-sobre-o-projeto)
- [🏗️ Arquitetura do Sistema](#️-arquitetura-do-sistema)
- [✨ Funcionalidades](#-funcionalidades)
- [⚙️ Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [🚀 Como Executar](#-como-executar)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [📡 API e Endpoints](#-api-e-endpoints)
- [🧪 Testes](#-testes)
- [📚 Documentação](#-documentação)
- [👨‍💻 Colaboradores](#-colaboradores)
- [📝 Licença](#-licença)

---

## 📝 Sobre o Projeto

O **EstudeMy** é uma plataforma de estudos gamificada desenvolvida para tornar o aprendizado mais dinâmico e envolvente. A plataforma permite que:

- **Professores** disponibilizem cursos, aulas e conteúdos personalizados
- **Alunos** explorem diferentes trilhas de aprendizado
- **Usuários** acumulem pontos, conquistas e medalhas conforme avançam nos estudos
- **Estudantes** aprendam através de um jogo RPG interativo com sistema de quiz

### 🎯 Objetivos

- Tornar o aprendizado mais interativo e divertido
- Incentivar o progresso através de gamificação (XP, níveis, ranking)
- Facilitar a criação e gerenciamento de conteúdo educacional
- Proporcionar uma experiência imersiva através de jogos educativos

---

## 🏗️ Arquitetura do Sistema

O projeto segue uma arquitetura de **microsserviços** com três componentes principais:

```
┌─────────────────────────────────────────────────────────────┐
│                      EstudeMy Platform                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────┐ │
│  │   Frontend   │◄────►│   Backend    │◄────►│  Score   │ │
│  │  (Next.js)   │      │  (Express)   │      │ Service  │ │
│  │   Port 3000  │      │   Port 5000  │      │Port 5001 │ │
│  └──────┬───────┘      └──────┬───────┘      └────┬─────┘ │
│         │                     │                    │       │
│         └─────────────────────┼────────────────────┘       │
│                               │                            │
│                      ┌────────▼────────┐                  │
│                      │     MongoDB     │                  │
│                      │   (Database)   │                  │
│                      └─────────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Componentes

1. **Frontend** (`frontend/`)
   - Framework: Next.js 15 com React 19
   - Linguagem: TypeScript
   - Estilização: Tailwind CSS
   - Jogo: Phaser 3 (RPG Quiz Game)

2. **Backend** (`Back-End/`)
   - Framework: Express.js 5
   - Linguagem: JavaScript (ES Modules)
   - Padrão: MVC (Model-View-Controller)
   - Autenticação: JWT + Bcrypt

3. **Score Service** (`ScoreService/`)
   - Microsserviço dedicado para gerenciar XP e níveis
   - Framework: Express.js 5
   - Comunicação: API Key entre serviços

---

## ✨ Funcionalidades

### 🔐 Autenticação e Usuários
- ✅ Cadastro e login de usuários (alunos e professores)
- ✅ Recuperação de senha
- ✅ Perfil personalizável com personagens
- ✅ Sistema de temas (claro/escuro)
- ✅ Suporte a múltiplos idiomas

### 📚 Gestão de Conteúdo
- ✅ Criação e gerenciamento de trilhas de aprendizado
- ✅ Organização em seções e fases
- ✅ Sistema de perguntas e respostas
- ✅ Upload de imagens e recursos

### 🎮 Gamificação
- ✅ Sistema de XP (Experiência) baseado em desempenho
- ✅ Níveis de usuário calculados automaticamente
- ✅ Ranking geral e por nível
- ✅ Conquistas e medalhas
- ✅ Jogo RPG interativo com quiz

### 📊 Progresso e Acompanhamento
- ✅ Rastreamento de progresso por trilha
- ✅ Histórico de respostas e desempenho
- ✅ Estatísticas detalhadas do usuário
- ✅ Trilhas favoritas (lições salvas)

### 💬 Interação
- ✅ Sistema de feedback
- ✅ Busca de trilhas
- ✅ Trilhas populares e novidades
- ✅ Visualizações e estatísticas

---

## ⚙️ Tecnologias Utilizadas

### Frontend
| Tecnologia | Versão | Uso |
|------------|--------|-----|
| Next.js | 15.5.6 | Framework React |
| React | 19.2.0 | Biblioteca UI |
| TypeScript | 5.x | Tipagem estática |
| Tailwind CSS | 4.1.16 | Estilização |
| Phaser | 3.90.0 | Engine de jogos |
| Axios | 1.11.0 | Cliente HTTP |
| Framer Motion | 12.23.12 | Animações |

### Backend
| Tecnologia | Versão | Uso |
|------------|--------|-----|
| Node.js | 18+ | Runtime JavaScript |
| Express.js | 5.1.0 | Framework web |
| MongoDB | - | Banco de dados |
| Mongoose | 8.19.2 | ODM para MongoDB |
| JWT | 9.0.2 | Autenticação |
| Bcrypt | 6.0.0 | Criptografia de senhas |
| Swagger | 6.2.8 | Documentação API |
| Multer | 2.0.2 | Upload de arquivos |

### Testes
| Tecnologia | Versão | Uso |
|------------|--------|-----|
| Jest | 30.2.0 | Framework de testes |
| Supertest | 7.1.4 | Testes HTTP |

### DevOps
- **Render** - Hospedagem do backend
- **Vercel** - Hospedagem do frontend
- **MongoDB Atlas** - Banco de dados em nuvem

---

## 🚀 Como Executar

### Pré-requisitos

- Node.js 18 ou superior
- MongoDB (local ou Atlas)
- Git
- npm ou yarn

### 1️⃣ Clone o Repositório

```bash
git clone https://github.com/EstudeMy/Full-Stack-Estude.my.git
cd Full-Stack-Estude.my
```

### 2️⃣ Backend

```bash
# Entre na pasta do backend
cd Back-End

# Instale as dependências
npm install

# Configure as variáveis de ambiente
# Crie um arquivo .env com:
# PORT=5000
# MONGO_URL=mongodb+srv://usuario:senha@cluster.mongodb.net/estudemy
# JWT_SECRET=sua_chave_secreta_aqui
# API_KEY=estudemy_api_key_2025

# Execute o servidor
npm run dev  # Modo desenvolvimento
# ou
npm start    # Modo produção
```

O backend estará disponível em `http://localhost:5000`  
Documentação Swagger: `http://localhost:5000/api-docs`

### 3️⃣ Score Service (Opcional)

```bash
# Entre na pasta do Score Service
cd ScoreService

# Instale as dependências
npm install

# Configure as variáveis de ambiente
# Crie um arquivo .env com:
# MONGO_URI=mongodb+srv://usuario:senha@cluster.mongodb.net/estudemy
# JWT_SECRET=sua_chave_secreta_aqui
# PORT=5001
# NODE_ENV=development

# Execute o serviço
npm run dev
```

O Score Service estará disponível em `http://localhost:5001`

### 4️⃣ Frontend

```bash
# Entre na pasta do frontend
cd frontend

# Instale as dependências
npm install

# Execute o servidor de desenvolvimento
npm run dev
```

O frontend estará disponível em `http://localhost:3000`

### 🔧 Variáveis de Ambiente

#### Backend (`.env` em `Back-End/`)
```env
PORT=5000
MONGO_URL=mongodb+srv://usuario:senha@cluster.mongodb.net/estudemy
JWT_SECRET=sua_chave_secreta_super_segura
API_KEY=estudemy_api_key_2025
FRONTEND_URL=http://localhost:3000
```

#### Score Service (`.env` em `ScoreService/`)
```env
MONGO_URI=mongodb+srv://usuario:senha@cluster.mongodb.net/estudemy
JWT_SECRET=sua_chave_secreta_super_segura
PORT=5001
NODE_ENV=development
```

---

## 📁 Estrutura do Projeto

```
Full-Stack-Estude.my/
│
├── Back-End/                    # API Principal
│   ├── src/
│   │   ├── __tests__/          # Testes unitários
│   │   ├── controllers/        # Lógica de negócio
│   │   ├── models/             # Modelos MongoDB
│   │   ├── routes/             # Rotas da API
│   │   ├── middlewares/        # Middlewares (auth, error)
│   │   ├── services/           # Serviços auxiliares
│   │   ├── utils/              # Utilitários
│   │   ├── config/             # Configurações (DB)
│   │   ├── app.js              # Configuração Express
│   │   └── server.js           # Entrada do servidor
│   ├── public/                 # Arquivos estáticos
│   ├── package.json
│   ├── jest.config.js          # Configuração Jest
│   └── README.md               # Documentação Backend
│
├── frontend/                    # Aplicação Next.js
│   ├── src/
│   │   ├── app/                # App Router Next.js
│   │   │   ├── api/            # API Routes (Next.js)
│   │   │   ├── components/     # Componentes React
│   │   │   ├── game/           # Jogo RPG (Phaser)
│   │   │   ├── pages/          # Páginas da aplicação
│   │   │   └── services/        # Serviços (API calls)
│   │   ├── components/         # Componentes UI reutilizáveis
│   │   └── lib/                # Bibliotecas auxiliares
│   ├── public/                 # Arquivos estáticos
│   ├── package.json
│   └── README.md               # Documentação Frontend
│
├── ScoreService/                # Microsserviço de Score
│   ├── src/
│   │   ├── controllers/        # Controllers do Score
│   │   ├── models/             # Modelo Score
│   │   ├── routes/             # Rotas do Score
│   │   ├── middlewares/        # Middlewares
│   │   ├── config/             # Configurações
│   │   └── server.js           # Entrada do serviço
│   ├── package.json
│   └── README.md               # Documentação Score Service
│
└── README.md                    # Este arquivo
```

---

## 📡 API e Endpoints

### Autenticação (`/api/auth`)
- `POST /api/auth/register` - Cadastrar novo usuário
- `POST /api/auth/login` - Login (gera token JWT)
- `GET /api/auth/verify` - Verificar autenticação

### Usuários (`/api/users`)
- `GET /api/users/me` - Dados do usuário autenticado
- `PUT /api/users/dados-pessoais` - Atualizar dados pessoais
- `PUT /api/users/mudar-senha` - Alterar senha
- `PUT /api/users/atualizar-personagem` - Atualizar personagem
- `DELETE /api/users/me` - Excluir conta

### Trilhas (`/api/trilhas`)
- `GET /api/trilhas` - Listar trilhas
- `POST /api/trilhas` - Criar trilha
- `GET /api/trilhas/:id` - Buscar trilha por ID
- `PUT /api/trilhas/:id` - Atualizar trilha
- `DELETE /api/trilhas/:id` - Deletar trilha
- `GET /api/trilhas/buscar` - Buscar trilhas

### Progresso (`/api/progresso`)
- `POST /api/progresso/salvar` - Salvar resultado de fase
- `GET /api/progresso/trilha/:trilhaId` - Progresso da trilha
- `GET /api/progresso/usuario` - Dados do usuário com XP/nível

### Ranking (`/api/ranking`)
- `GET /api/ranking` - Ranking geral
- `GET /api/ranking/nivel` - Ranking por nível/XP

### Score Service (`/api/score`)
- `POST /api/score/adicionar-xp` - Adicionar XP ao usuário
- `GET /api/score/usuario` - Dados de score do usuário
- `POST /api/score/calcular-xp` - Calcular XP baseado em acertos

> 📚 **Documentação Completa**: Acesse `http://localhost:5000/api-docs` para ver todos os endpoints com Swagger UI

---

## 🧪 Testes

O projeto utiliza **Jest** para testes unitários no backend.

### Executar Testes

```bash
cd Back-End

# Executar todos os testes
npm test

# Executar em modo watch
npm run test:watch

# Executar com cobertura
npm run test:coverage

# Executar testes específicos
npm test -- authController.test.js
```

### Estrutura de Testes

```
Back-End/src/__tests__/
├── controllers/
│   ├── authController.test.js
│   ├── perfilController.test.js
│   └── userController.test.js
└── utils/
    └── tokenHelper.test.js
```

> 📖 **Guia Completo**: Veja `Back-End/TESTES_UNITARIOS_JEST.md` para documentação detalhada sobre testes

---

## 📚 Documentação

### Documentação por Componente

- **Backend**: [`Back-End/README.md`](Back-End/README.md)
- **Frontend**: [`frontend/README.md`](frontend/README.md)
- **Score Service**: [`ScoreService/README.md`](ScoreService/README.md)

### Documentação Técnica

- **Testes Unitários**: [`Back-End/TESTES_UNITARIOS_JEST.md`](Back-End/TESTES_UNITARIOS_JEST.md)
- **Análise de Endpoints**: [`Back-End/ANALISE_COMPLETA_ENDPOINTS.md`](Back-End/ANALISE_COMPLETA_ENDPOINTS.md)
- **Migração Score Service**: [`ScoreService/MIGRATION.md`](ScoreService/MIGRATION.md)

### API Documentation

- **Swagger UI Backend**: `http://localhost:5000/api-docs`
- **Swagger UI Score Service**: `http://localhost:5001/api-docs`

---

## 🔐 Autenticação

### JWT (JSON Web Tokens)

Para endpoints protegidos, inclua o header:

```http
Authorization: Bearer <seu_token_jwt>
```

### API Key (Entre Microsserviços)

Para comunicação entre serviços, use:

```http
x-api-key: estudemy_api_key_2025
```

---

## 👨‍💻 Colaboradores

| Nome | Função | GitHub |
|------|--------|--------|
| João Milone | 💻 Frontend - Backend Developer | - |
| João Quaresma | 💻 Frontend - Backend Developer | - |
| Gabriel Lupateli | 👨‍💻 Product Owner | - |
| Beatriz Siqueira | 👩‍💻 Scrum Master | - |


---

## 📅 Planejamento e Sprints

| 🏁 Sprint | 📆 Período | 🎯 Atividades | 📊 Status |
|:---------:|:-----------:|:--------------|:-----------:|
| **Sprint 1** | 15/09/2025 – 29/09/2025 | Criação do banco e autenticação inicial | ✅ Concluída |
| **Sprint 2** | 30/09/2025 – 13/10/2025 | CRUD de usuários e cursos | ✅ Concluída |
| **Sprint 3** | 14/10/2025 – 28/10/2025 | Integração com frontend e testes | ✅ Concluída |
| **Sprint 4** | 29/10/2025 – 12/11/2025 | Deploy, documentação e melhorias finais | 🚀 Planejada |

---

## 🛠️ Scripts Úteis

### Backend
```bash
npm start          # Inicia servidor em produção
npm run dev        # Inicia servidor em desenvolvimento (nodemon)
npm test           # Executa testes
npm run test:watch # Executa testes em modo watch
```

### Frontend
```bash
npm run dev        # Inicia servidor de desenvolvimento
npm run build      # Build para produção
npm start          # Inicia servidor de produção
npm run lint       # Executa linter
```

### Score Service
```bash
npm start          # Inicia serviço em produção
npm run dev        # Inicia serviço em desenvolvimento
```

---

## 🐛 Troubleshooting

### Problemas Comuns

**Erro de conexão com MongoDB**
- Verifique se o MongoDB está rodando
- Confirme as credenciais no arquivo `.env`
- Verifique se a URL do MongoDB está correta

**Erro de CORS**
- Verifique se `FRONTEND_URL` está configurado no backend
- Confirme que o frontend está rodando na porta correta

**Token JWT inválido**
- Verifique se `JWT_SECRET` está configurado
- Confirme que o token não expirou (padrão: 7 dias)

**Porta já em uso**
- Altere a porta no arquivo `.env`
- Ou pare o processo que está usando a porta

---

## 📝 Licença

Este projeto está sob a licença **MIT** — veja o arquivo `LICENSE` para mais detalhes.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📞 Contato

Para dúvidas ou sugestões, entre em contato através dos canais oficiais do projeto.
ESTUDEMY.ADM@GMAIL.COM

---

<div align="center">

**💙 Desenvolvido com dedicação pela equipe EstudeMy**

[⬆ Voltar ao topo](#-estudemy---plataforma-de-estudos-gamificada)

</div>

