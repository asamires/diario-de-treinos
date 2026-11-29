# Diário de Treinos — Aplicação Web Full-Stack

Sistema web para registro, consulta e gerenciamento de treinos físicos (**musculação**, **cardio** e **alongamento**), com autenticação de usuários, isolamento de sessão e persistência relacional.

## Arquitetura & Stack
- **Back-end:** Node.js + Express (`src/server.js`)
- **Banco de Dados & ORM:** SQLite (modo `WAL`) + Sequelize (`src/database.js`)
- **Front-end:** HTML5, CSS3 e JavaScript Vanilla com `Fetch API` (`public/`)

## Modelagem Relacional (Dicionário de Dados)
- **`Usuarios`**: `id` (UUID PK), `nome`, `dataNascimento` (mín. 14 anos), `user` (UNIQUE), `email` (UNIQUE), `senha` (SHA-256).
- **`Treinos`**: `id` (PK), `nome`, `tipo` (`musculacao` | `cardio` | `alongamento`), `duracao`, `distancia`, `UsuarioId` (FK `CASCADE`).
- **`Series`**: `id` (PK), `repeticoes`, `carga`, `TreinoId` (FK `CASCADE`).

## Mapa de Endpoints REST
| Método | Rota | Função | Status HTTP |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/cadastro` | Valida regras de negócio e cria novo usuário | `201`, `400`, `409` |
| `POST` | `/api/login` | Autentica via `user` ou `email` e retorna sessão | `200`, `400`, `401` |
| `GET` | `/api/treinos?usuarioId=` | Lista treinos e séries vinculados ao usuário | `200`, `400` |
| `POST` | `/api/treinos` | Registra treino e séries aninhadas no banco | `201`, `400` |
| `DELETE` | `/api/treinos/:id` | Exclui treino e séries associadas em cascata | `204`, `404` |

## Como Executar Localmente
1. Instale as dependências: `npm install`
2. Inicie o servidor: `npm start`
3. Acesse `http://localhost:3000` no navegador.
