# Lolana Laundry Hub

Primeira versão do sistema de gestão da Lolana Lavanderia: clientes, serviços, pedidos e funcionários em um só lugar, substituindo o controle em caderno.

> Este repositório é a versão inicial. O sistema evoluiu para a **[Dashboard Edition](https://github.com/fabriciocostacp-svg/sistema001lolana)**, com painel de faturamento, leitura de balança e consulta de CEP.


> **Sobre a demo online:** o banco de dados está no plano gratuito do Supabase, que pausa o projeto quando ele fica alguns dias sem uso. Se o login mostrar erro de conexão, a demo está pausada. Para ver o sistema funcionando, [fale comigo pelo LinkedIn](https://www.linkedin.com/in/fabricio-costa-b71b293a9).

---

## Funcionalidades

- Login de funcionários com rotas protegidas
- Cadastro de clientes
- Cadastro de serviços e preços
- Pedidos com acompanhamento por etapa (lavando, passando e pronto) e controle de pagamento e retirada
- Cupom do pedido para impressão, com CPF/CNPJ mascarado
- Aviso de pedido pronto pelo WhatsApp do cliente
- Funcionários com permissões individuais (desconto, taxa, pagamento posterior, administrador)
- Exportação de backup em CSV

## Segurança

- Autenticação em Supabase Edge Functions, com senhas em bcrypt e limite de tentativas de login
- CPF/CNPJ mascarado no cupom e textos sanitizados contra XSS (DOMPurify)
- Validação de formulários com Zod

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Front-end | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Dados e estado | TanStack Query, Zustand, React Router |
| Back-end | Supabase (PostgreSQL, Edge Functions em Deno) |

## O que mudou na versão seguinte

| | Esta versão | Dashboard Edition |
|---|---|---|
| Dashboard de faturamento | — | ✓ |
| Lançamento por peso com leitura de balança | — | ✓ |
| Consulta de CEP no cadastro | — | ✓ |
| Etapa de secagem no acompanhamento | — | ✓ |

As duas versões ficam públicas para mostrar a evolução do projeto.

## Como rodar localmente

```bash
git clone https://github.com/fabriciocostacp-svg/lolana-laundry-hub.git
cd lolana-laundry-hub
npm install
npm run dev
```

Configure `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY` no `.env` (modelo em `.env.example`).

## Autor

**Fabricio Costa** — desenvolvedor web, [FL Conecta Digital](https://flconectadigital.com.br)
[LinkedIn](https://www.linkedin.com/in/fabricio-costa-b71b293a9) · [GitHub](https://github.com/fabriciocostacp-svg)
