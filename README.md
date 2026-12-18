# E-commerce SOLID Aplicado

Backend de e-commerce (livraria) em **TypeScript** refatorado a partir de um código legado monolítico, aplicando **princípios SOLID** e separação em camadas.

> Este projeto nasceu como **atividade acadêmica** de refatoração. O enunciado original foi preservado em [`docs/atividade-original.md`](docs/atividade-original.md).

## O problema

O código original concentrava tudo em um único `OrderController` (uma "God Class"): validação, cálculo de frete, processamento de pagamento (cartão/boleto), persistência e envio de e-mail de confirmação. Isso violava o princípio da responsabilidade única (SRP), dificultava testes e tornava qualquer mudança arriscada.

## A refatoração aplicada

O código foi reorganizado em camadas, cada uma com uma responsabilidade:

```text
src/
├── controllers/    # Recebem a requisição HTTP e delegam
├── services/       # Regras de negócio (casos de uso)
├── repositories/   # Acesso a dados (Prisma)
├── domain/         # Entidades e regras do domínio
├── dtos/           # Objetos de transferência de dados
├── payments/       # Estratégias de pagamento (cartão, boleto, Pix)
├── providers/      # Provedores externos (e-mail, logs)
└── lib/            # Utilitários (logger, mail, prisma)
```

Princípios trabalhados:

- **SRP** — cada classe com uma única responsabilidade;
- **OCP** — novas formas de pagamento entram como novas estratégias, sem alterar o fluxo existente;
- **DIP** — serviços dependem de abstrações (interfaces), não de implementações concretas;
- **Injeção de dependência** — dependências recebidas pelo construtor, facilitando testes e troca de implementações.

## Stack

- **TypeScript** e **Node.js**
- **Express** (API HTTP)
- **Prisma ORM** com **SQLite**
- **Nodemailer** (e-mails de teste via Ethereal) e **Winston** (logs)

## Como rodar

Pré-requisitos: Node.js 18+ e npm.

1. Clone e instale as dependências:

   ```bash
   git clone https://github.com/Paulo-Campos-18/ecommerce_SOLID_aplicado.git
   cd ecommerce_SOLID_aplicado
   npm install
   ```

2. Crie um arquivo `.env` com a URL do banco SQLite:

   ```bash
   DATABASE_URL="file:./dev.db"
   ```

3. Prepare o banco e popule com dados iniciais:

   ```bash
   npx prisma migrate dev --name init
   npm run prisma:seed
   ```

4. Inicie o servidor:

   ```bash
   npm run dev
   ```

5. Teste o checkout (o seed cria o usuário `1` e os produtos `1` e `2`):

   ```bash
   curl -X POST http://localhost:3000/orders \
     -H "Content-Type: application/json" \
     -d '{"userId":1,"items":[{"productId":1,"quantity":1},{"productId":2,"quantity":2}],"paymentMethod":"credit_card"}'
   ```

   Troque `paymentMethod` por `boleto` ou `pix` para testar as outras estratégias. Acompanhe os logs no terminal; o link do e-mail de confirmação (Ethereal) aparece no log.

## Aprendizados

- Identificar violações de SOLID em código legado e refatorar sem mudar o comportamento;
- Separar responsabilidades em camadas (controller → service → repository);
- Usar **Strategy Pattern** para meios de pagamento extensíveis;
- Programar para interfaces e injetar dependências;
- Modelar entidades de domínio em vez de espalhar regras pelo controller.
