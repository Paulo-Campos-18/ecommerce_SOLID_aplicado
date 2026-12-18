<!-- Enunciado original da atividade acadêmica, preservado do README anterior do repositório. -->

# Projeto Legacy - Ecommerce em Node.js/TypeScript

Este repositório contém um sistema de **Ecommerce** desenvolvido em **Node.js** e **TypeScript**.
Ele foi projetado propositalmente para a prática de **refatoração** e aplicação de **princípios de arquitetura limpa**.

## Estrutura do Projeto

- `/src`: código-fonte principal
- `/prisma`: schema e migrations do banco de dados (SQLite)
- `package.json`: dependências e scripts

## Requisitos

- Node.js (v18 ou superior recomendado)
- npm ou yarn

## Instalação

1. Clone o repositório:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd ecommerce-legacy
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Configure o banco de dados (Prisma + SQLite):
   ```bash
   npx prisma migrate dev --name init
   ```

4. Inicie o servidor:
   ```bash
   npm run dev
   ```

## Endpoints Disponíveis

- **POST /produtos** — Cria um produto
- **GET /produtos** — Lista todos os produtos
- **POST /checkout** — Cria um pedido e processa pagamento

## Sugestões para Refatoração

- Implementar princípios **SOLID**
- Separar responsabilidades em **camadas** (domain, services, repositories, controllers)
- Usar **injeção de dependência** para facilitar testes
- Aplicar **padrões de projeto** quando apropriado
- Melhorar tratamento de erros e validações
- Escrever **testes automatizados**

## Observações

Este projeto serve como base para exercícios de refatoração e melhoria de código legado. Ele pode ser expandido conforme os objetivos de aprendizado.
