# Gerenciador de Tarefas com Autenticação JWT

Sistema completo de gerenciamento de tarefas com:
- Registro e login com senha com hash (bcrypt)
- Autenticação JWT (Bearer) e expiração configurável
- CRUD completo de tarefas por usuário
- Frontend HTML5, CSS3 e JavaScript
- Backend Node.js/Express + SQLite (better-sqlite3)
- Segurança básica: helmet, validações simples

## Requisitos
- Node.js 18+ (ou superior)

## Como rodar

1. Entre na pasta `server`:
   ```bash
   cd server
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Configure as variáveis de ambiente:
   - Copie `.env.example` para `.env` e ajuste, principalmente `JWT_SECRET`.
   ```bash
   cp .env.example .env
   # edite o arquivo .env
   ```

4. Inicie o servidor:
   ```bash
   npm start
   ```

5. Acesse o sistema:
   - Abra http://localhost:3000
   - Após login/registro, você será redirecionado para http://localhost:3000/app

O banco de dados SQLite será criado automaticamente em `server/data/app.db`.

## Endpoints principais

- Auth
  - POST `/api/auth/register` { name, email, password }
  - POST `/api/auth/login` { email, password }

- Tarefas (requer header `Authorization: Bearer <token>`)
  - GET `/api/tasks`
  - POST `/api/tasks` { title, description?, status: 'todo'|'doing'|'done', due_date? }
  - GET `/api/tasks/:id`
  - PUT `/api/tasks/:id` { title, description?, status, due_date? }
  - DELETE `/api/tasks/:id`

## Notas de segurança
- Para produção, use um `JWT_SECRET` forte e mantenha-o em segredo.
- Considere adicionar:
  - Limitação de taxa (rate limiting)
  - Política de CORS apropriada, caso sirva o frontend de outro domínio
  - Armazenar o token em cookie HTTP-Only + proteção CSRF, se desejar
  - Validações adicionais de entrada e sanitização

## Estrutura
```
server/
  public/          # frontend
    index.html     # login/registro
    app.html       # app de tarefas
    styles.css
    app.js
    auth.js
  src/             # backend
    index.js       # app Express
    db.js          # init banco SQLite
    auth.js        # JWT middleware e assinatura
    routes/
      auth.js      # registro/login
      tasks.js     # CRUD de tarefas
  data/            # arquivos do banco (criados em runtime)
  package.json
  .env.example
  .gitignore
```

## Licença
MIT