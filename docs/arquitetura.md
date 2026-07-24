# Arquitetura do Sistema - Backstage

## Visão geral

O Backstage será desenvolvido como uma aplicação web utilizando uma arquitetura cliente-servidor.

A aplicação será dividida em três principais camadas:

- Front-end
- Back-end
- Banco de dados

Essa separação permite maior organização, escalabilidade e manutenção do sistema.

---

# Arquitetura geral

Usuário

↓

Front-end
Next.js + React + TypeScript

↓

API REST

↓

Back-end
NestJS + TypeScript

↓

ORM
Prisma

↓

Banco de Dados
PostgreSQL

---

# Front-end

## Tecnologias

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui


## Responsabilidade

O front-end será responsável pela interface visual e interação com o usuário.

Principais responsabilidades:

- Exibição das páginas;
- Formulários;
- Validação de dados;
- Navegação;
- Consumo da API;
- Gerenciamento de estados.


## Estrutura 

frontend/

src/

├── app/
│
├── components/
│
├── hooks/
│
├── services/
│
├── types/
│
└── utils/

---

# Back-end

## Tecnologias

- NestJS
- TypeScript
- Prisma ORM


## Responsabilidade

O back-end será responsável pelas regras de negócio da aplicação.

Principais responsabilidades:

- Autenticação;
- Gerenciamento de usuários;
- Processamento de dados;
- Comunicação com banco;
- Controle de permissões;
- Disponibilização da API.


## Estrutura esperada

backend/

src/

├── modules/

│ ├── auth/

│ ├── users/

│ ├── musicians/

│ ├── bands/

│ └── events/

├── database/

├── common/

└── main.ts

---

# Banco de dados

## Tecnologia

PostgreSQL


## Principais entidades iniciais

### Usuário

Armazena informações básicas do usuário.

Possíveis atributos:

- id
- nome
- email
- senha
- foto
- cidade


---

### Perfil musical

Relaciona um usuário às suas informações como músico.

Possíveis atributos:

- instrumentos
- estilos musicais
- influências
- experiência
- disponibilidade


---

### Banda

Representa projetos musicais criados pelos usuários.

Possíveis atributos:

- nome
- descrição
- estilo musical
- integrantes


---

### Instrumento

Tabela responsável por categorizar instrumentos disponíveis.

Exemplos:

- guitarra
- baixo
- bateria
- vocal
- teclado


---

# API

A comunicação entre front-end e back-end será realizada através de uma API REST.

Exemplos de endpoints:

POST /auth/register

POST /auth/login

GET /musicians

GET /musicians/:id

POST /bands

GET /bands/:id

POST /bands/:id/invite

---

# Segurança

Inicialmente serão implementados:

- Autenticação utilizando JWT;
- Criptografia de senhas;
- Validação de dados;
- Controle de acesso.

---

# Possíveis evoluções arquiteturais

Conforme o crescimento da plataforma, podem ser adicionados:

- Armazenamento de imagens em serviços externos;
- Sistema de notificações;
- Aplicação mobile;
- Cache;
- Serviços independentes para funcionalidades específicas.



