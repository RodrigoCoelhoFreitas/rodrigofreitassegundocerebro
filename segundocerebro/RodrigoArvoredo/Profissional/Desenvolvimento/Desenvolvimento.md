---
tags: [tronco, desenvolvimento]
---

# Desenvolvimento

Ramificação de [[Rodrigo Coelho Freitas]]. Conhecimento técnico dos projetos de código.

## Projetos
- [[1060crm]] — CRM interno da 1060 Brand (leads/vendas).
- [[1060crm-api]] — backend novo do CRM, dono único do banco (Fastify, mesma pilha do NapShift); 36 rotas prontas em 2026-12-09, sem migration.
- [[Prospecção Automática 1060]] — plano de prospecção ativa por WhatsApp com passagem para humano; fase B, em cima da [[1060crm-api]].
- [[NapShift Backend]] — motor do produto NapShift (Fastify + agentes de IA).
- [[NapShift Web]] — frontend do NapShift (Next.js).
- **[[Clientes NapShift]]** — as marcas que o NapShift opera, estudadas no repositório `napshift-clientes` (2026-11-11): [[AEMJS no NapShift]], [[Casa ProVida no NapShift]], [[Carlson Gracie no NapShift]], [[D'Kids no NapShift]], [[EMMV no NapShift]], [[Ten Sushi no NapShift]] e [[Marcas da Casa no NapShift]].
- **[[Sites 1060]]** — os sites de cliente lidos pelo código (2026-11-10): [[Padrão de Sites 1060]] (o roteiro para construir site novo no mesmo padrão), [[Templates de Site 1060]], [[Kssino]], [[Mundo da Lua]] e [[Troina Engenharia]].
- [[Geração de Sites via IA]] — processo confirmado em produção (jul/2026) pra produzir os sites vendidos em [[Produto Sites]]; passo a passo técnico já mapeado em [[Infraestrutura de Sites 1060]] e [[Ferramentas 1060]], acesso real do Rodrigo ainda pendente.
- [[Gatoelho]] — projeto pessoal: jogo 2D (TypeScript + PixiJS + Electron) para PC e navegador, com mapa do mundo estilo Super Mario World. Mora em [[Projetos Artísticos]] (é da Ludovic Studio); técnica em [[Arquitetura do Gatoelho]].
- [[Produto Imobiliário (sem nome)]] — novo SaaS pra imobiliárias (landing+classificados+matching), arquitetura herdada do NapShift; só planejamento até 2026-07-16, sem repositório ainda. Conceito de negócio vem do [[TCC SISNI (FURG, 2018)]] do próprio Rodrigo.

## Conhecimento geral
- **[[Backend]]** — Node.js, Java e .NET (os 3 stacks de backend da trajetória profissional do Rodrigo).
- **[[Disciplinas]]** — Frontend/React, Banco de Dados, Autenticação, IA/LLM, Integrações Externas, Storage/Renderização, DevOps/Testes, SEO/AEO: as frentes de conhecimento que atravessam os 3 projetos.
- **[[Infraestrutura de Sites 1060]]** — decisões de infra (stack, banco, CMS, hospedagem) padrão pra todo site de cliente da 1060, herdadas do Eduardo.
- **[[Ferramentas 1060]]** — bootstrap-site (orquestrador de site novo), DSX, falgen, tinify e o toolchain de arquivos sem Python.

Ver [[Vendas]] para o lado comercial que o 1060crm sustenta.
