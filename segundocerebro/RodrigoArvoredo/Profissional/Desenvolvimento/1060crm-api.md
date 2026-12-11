---
tags: [projeto, código]
---

# 1060crm-api

Ramificação de [[Desenvolvimento]]. Backend novo do [[1060crm]]. Repositório: `github.com/1060brand/1060crm-api`; nesta máquina em `C:\Users\Gamer\Documents\projetos\1060crm-api`. Criado pelo Eduardo em 2026-12-09 (só README e docs); o código foi escrito pelo Rodrigo com o Claude Code no mesmo dia.

## Por que existe
O README do Eduardo define o modelo: a API é a **dona única do banco `crm1060`** (Postgres do projeto `1060-sites` no EasyPanel, rede interna, sem porta pública). O front (`1060crm`, na Vercel) passa a falar só com ela, como no NapShift (`napshift-api` + `napshift-app`). Ordem combinada entre os sócios: **primeiro migrar para a API todo o acesso a dados do CRM**; a [[Prospecção Automática 1060]] vem depois, já em cima dela.

Guias do repositório: `README.md` (contrato de deploy), `docs/INFRAESTRUTURA.md` (acessos e o que vem do Eduardo) e `docs/DESENVOLVIMENTO.md` (como rodar, testar e subir, e as diferenças em relação ao CRM).

## Fase A: sem migration
Decisão do Rodrigo (2026-12-09): até o fim da fase A a API **não cria, altera nem apaga** tabela, coluna ou índice — usa o banco como o CRM deixou na migration 0004.
- A subida faz **`conferir && start`** no lugar do `migrate && start` do README: lê `drizzle.__drizzle_migrations` (5 linhas) e as colunas das 6 tabelas e compara com o espelho em `src/db/schema.ts`. Em produção, divergiu = não sobe.
- `BANCO_SO_LEITURA=true` (padrão) abre toda conexão em modo só leitura, além de um usuário de banco só leitura em produção. Assim as escritas respondem 503 até a S2 ligar a gravação.
- As 4 tabelas do Auth.js continuam sendo do CRM; a API não toca nelas. O admin mestre segue garantido pelo migrate do CRM.

## Pilha
A mesma do [[NapShift Backend]]: Node 22, TypeScript ESM, Fastify 5, Drizzle sobre `pg`, pino, jose (JWT), zod, `node:test` + tsx. Mais `sharp`, `@aws-sdk/client-s3` e `@fastify/multipart`, as mesmas do CRM para imagens. Docker em 2 estágios (`node:22-slim`), porta 3300.

Convenções: rotas em português sob `/v1`; JSON em camelCase (igual aos tipos do front; o NapShift usa snake_case); erro sempre `{ error: "texto para a pessoa", motivo: "codigo_estavel" }`, como no NapShift; uma chamada por tela (Vercel ↔ VPS ≈ 120 ms). Módulos em `src/modulos/<nome>/` com `rotas.ts` (o cabeçalho lista as rotas e quem pode), `contrato.ts` e serviço/consultas/escrita.

## As 36 rotas (estado em 2026-12-09)
Todas escritas e testadas, portadas do CRM com as mesmas consultas, regras e mensagens:
- **Login com Google** (substitui o Auth.js): OpenID Connect com PKCE, state e nonce num cookie assinado; a volta leva o navegador ao front com um **código de uso único de 60 s**, que o servidor do front troca por um token de 7 dias em `POST /v1/auth/trocar` — o token nunca vai na URL. Entra quem tem e-mail ativo em `app_users` (como no CRM) e com `email_verified` no Google. Papel e acesso são relidos a cada pedido. Limite de 30 tentativas/min por IP.
- **Usuários**, **leitura de leads** (lista + contagem + facetas numa chamada; detalhe), **escritas** (leads, deals, contatos, registros, aderência), **painéis** (início do vendedor, comparativo, detalhe) e **imagens/documentos** no R2.
- Login e R2 ligam com grupos de variáveis (4 e 5, todas ou nenhuma); desligados respondem 503. O `/health` mostra `recursos` (só verdadeiro/falso) além de banco, esquema, `gitSha` e `imageBuiltAt`.

## Diferenças conscientes em relação ao CRM
Sempre para o lado seguro, cada uma com teste:
- **Imagem por URL sem acesso à rede interna (SSRF).** No CRM, "adicionar referência por URL" baixa qualquer endereço; na Vercel é inofensivo, mas na VPS a API fica ao lado do Postgres, da Evolution e do painel do EasyPanel. Aqui só baixa de endereço público, com o IP conferido na própria conexão (sem brecha de DNS trocado), portas 80/443, redirecionamentos conferidos um a um, limite de tamanho e tempo.
- Escritas em vários passos (mudar etapa + registrar contato + recalcular cliente; criar lead + deal do vendedor; excluir deal + recalcular) viram **uma transação**.
- Edição de lead e de deal é **parcial** (campo ausente fica; vazio limpa).
- Valor sem nenhum dígito ("abc") dá erro; no CRM virava R$ 0,00.
- Lead ou dono inexistente dão 404/400 claros em vez do erro do banco.
- Login exige `email_verified`.

## Testes
157 testes. Os de integração rodam **no PC sem Postgres**, num Postgres embutido (PGlite) em memória, um por arquivo, com as 5 migrations do CRM e dados inventados; no GitHub rodam num Postgres 17 de verdade. Google falso (chave RSA gerada no teste) e R2 em memória. `npm run checar` = tipos + testes, obrigatório antes de cada push. `npm run login:local` testa o login de verdade no PC quando o cliente OAuth existir.

## Subir
Push direto na `main`, sem PR (cada push é um deploy no EasyPanel). Até 3 pushes por dia no horário comercial, esperando o `/health` verde entre eles; quebrou = `git revert` + push, nunca `--force`. O serviço é criado pelo Rodrigo no EasyPanel; token Git, webhook, domínio, usuário de banco só leitura, OAuth Google e token R2 vêm do Eduardo.

## Estado em 2026-12-11
- **No ar desde 2026-12-09:** o primeiro push subiu (`0d78c09..94ced7a`) e a checagem do GitHub ficou verde, incluindo a imagem Docker. Depois vieram o motor da prospecção dormente e as rodadas de gestão, até `04b70a2` (cabeçalhos de segurança e prazos, planilha `GET /v1/leads.csv`, auditoria de links portada) e `863ad66` (prospecção no PC: `banco:local -- --zerar --semente --prospeccao`, `npm run dev:prospeccao` com WhatsApp e IA falsos, `simular:lead`). Ao todo, cerca de 103 rotas e 365 testes.
- **Importação por CSV** já existe na API (`/v1/importacoes`): prévia, gravar em lote novo tudo ou nada, listar lotes, desfazer lote não trabalhado, modelo e relatório de recusas. O front usa isso na tela de importação do [[1060crm]].
- **Só no PC:** `46f469d` (`GET /v1/painel/hoje`, deals em aberto da equipe para o Hoje do admin; só leitura, sem migration). Espera o ok do Rodrigo e um horário fora do comercial para subir.

## Pendências
- Subir a `46f469d` com o ok do Rodrigo.
- Login com o Google real depende do cliente OAuth do Eduardo.
- Migrations da fase B (rascunhos em `drizzle-prospeccao/`) só na janela combinada.

## Relacionamentos
- Substitui o acesso a dados do [[1060crm]].
- Mesma pilha e mesmo formato de erro do [[NapShift Backend]].
- Base da [[Prospecção Automática 1060]] (fase B).
- Roda na mesma VPS da [[Infraestrutura de Sites 1060]].
