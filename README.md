# 📒 AgendaPro

### Informações do Aluno

- **Número:** 3 (N3)
- **Nome completo:** Ana Karoline da Silva Chagas
- **Turma:** 2º Ano de Informática

---

## 📌 Sobre o Projeto

O AgendaPro é um sistema web de gerenciamento de contatos, desenvolvido para facilitar a organização e o armazenamento de informações pessoais e profissionais em um único lugar.

O sistema permite cadastrar, visualizar, editar e excluir contatos, além de oferecer recursos de administração e gerenciamento de usuários.

## ⚙️ Funcionalidades Implementadas

- Cadastro e autenticação de usuários.
- Gerenciamento de contatos (adicionar, visualizar, editar e excluir).
- Organização de contatos por categorias: Pessoal, Trabalho e Outros.
- Cadastro de informações como nome, e-mail, telefone e observações.
- Adição e exibição de fotos dos contatos.
- Barra de pesquisa para localizar contatos.
- Painel de controle administrativo.
- Gerenciamento de usuários pelo administrador.
- Ativação e desativação de contas.
- Controle de acesso de acordo com o tipo de usuário.
- Proteção das informações de cada usuário.

## 💻 Tecnologias Utilizadas

- **PHP 8.5:** Linguagem de programação utilizada no desenvolvimento.
- **Laravel 13:** Framework utilizado para estruturar o sistema.
- **MySQL:** Banco de dados para armazenamento das informações.
- **HTML5:** Estrutura das páginas.
- **CSS3:** Estilização das interfaces.
- **Tailwind CSS:** Construção e personalização dos componentes visuais.
- **JavaScript:** Recursos de interatividade.
- **Vite:** Ferramenta de compilação dos arquivos front-end.
- **Composer:** Gerenciador de dependências do PHP.
- **Git e GitHub:** Controle de versão e armazenamento do código-fonte.

## 🚀 Como Executar o Projeto

### 1. Clonar o repositório

```bash
git clone LINK_DO_REPOSITORIO
```

### 2. Entrar na pasta do projeto

```bash
cd agendapro
```

### 3. Instalar as dependências

```bash
composer install
```

```bash
npm install
```

### 4. Configurar o ambiente

Copie o arquivo `.env.example` e crie o arquivo `.env`.

```bash
cp .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

Configure as informações de conexão com o banco de dados MySQL no arquivo `.env`.

### 5. Criar as tabelas do banco de dados

```bash
php artisan migrate --seed
```

### 6. Configurar o armazenamento de imagens

```bash
php artisan storage:link
```

### 7. Executar o projeto

Em um terminal, execute:

```bash
npm run dev
```

Em outro terminal, execute:

```bash
php artisan serve
```

Depois, acesse pelo navegador:

http://127.0.0.1:8000

---

## 🎯 Objetivo

Desenvolver um sistema prático e funcional que facilite a organização de contatos, oferecendo segurança, praticidade e recursos de gerenciamento para seus usuários.
