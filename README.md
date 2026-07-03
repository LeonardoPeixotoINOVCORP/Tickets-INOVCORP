# Sistema de Tickets

Sistema de suporte e helpdesk desenvolvido com Laravel, Vue 3, Inertia.js e TypeScript.

## Funcionalidades

### Criação de Tickets
- Abertura por clientes e operadores
- Geração automática de número sequencial com prefixo TC-
- Envio de notificações por email para o criador, contactos em conhecimento e operador associado

### Respostas e Interação
- Notificações automáticas a cada nova resposta (criador e contactos em conhecimento)
- Suporte a texto, imagens incorporadas e anexos

### Gestão e Visualização
- Filtros por Inbox, Estado, Operador, Tipo e Entidade
- Pesquisa rápida por Nº Ticket, Assunto, Email ou Entidade
- Histórico completo de mensagens e alterações (log de atividade)

### Notificações
- Sistema de notificações por email com templates configuráveis

### Segurança
- Autenticação Laravel
- Gestão de permissões (Spatie Permission)
- Proteção CSRF
- Cloudflare Turnstile

---

## Stack Tecnológica

### Backend

- Laravel 12
- PHP 8.3+
- MySQL
- Eloquent ORM
- Spatie Permission

### Frontend

- Vue 3
- TypeScript
- Inertia.js
- Tailwind CSS
- shadcn/vue

### Ferramentas

- Vite
- Composer
- npm

---

## Requisitos

- PHP 8.3+
- Composer
- Node.js 20+
- MySQL 8+

---

## Instalação

### Clonar projeto

```bash
git clone https://github.com/LeonardoPeixotoINOVCORP/Tickets-INOVCORP.git
cd crm
```

### Instalar dependências PHP

```bash
composer install
```

### Instalar dependências JavaScript

```bash
npm install
```

### Configurar ambiente

```bash
cp .env.example .env
```

Editar:

```env
APP_NAME=TICKETING
APP_ENV=local

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ticketing
DB_USERNAME=root
DB_PASSWORD=
```

### Gerar chave

```bash
php artisan key:generate
```

### Executar migrations

```bash
php artisan migrate
```

### Executar seeders

```bash
php artisan db:seed
```

### Compilar frontend

Desenvolvimento:

```bash
npm run dev
```

Produção:

```bash
npm run build
```

### Iniciar servidor

```bash
php artisan serve
```


## Estrutura do Projeto

```text
app/
├── Http/
├── Models/
├── Services/
├── Console/
│   └── Commands/
├── Policies/
└── Providers/

resources/
├── js/
│   ├── pages/
│   ├── components/
│   └── layouts/

database/
├── migrations/
└── seeders/
```

---
