---
tags: [projeto, planejamento]
---

# Prospecção Automática 1060

Ramificação de [[Desenvolvimento]]. Plano (desde 2026-11-30) de prospecção ativa automática por WhatsApp para a 1060 Brand. Ainda sem código próprio: a fundação é a [[1060crm-api]].

## A ideia
O [[1060crm]] ganha "prospectar automático": um SDR com a mesma tecnologia do SDR do [[NapShift Backend]] manda a primeira abordagem a leads frios, classifica as respostas (sem resposta, negativa, opt-out, quente) e passa os quentes para um humano no WhatsApp. Meta do Rodrigo: **20 leads quentes por dia**, o que pede centenas de abordagens diárias — por isso a recomendação de medir a taxa real com 100/dia antes de escalar, e de o SDR qualificar até a reunião marcada (uma pessoa não dá conta de 100–150 conversas abertas).

## Documentos
- Plano completo: https://claude.ai/artifact/VBGPgaa2mBSFyGNRFxhyvu — abas de produto, "Técnico e backlog", **Sprints** e **API v1** (contrato com o banco, 36 rotas, sprints S0–S3, decisões).
- Visão geral curta: https://claude.ai/artifact/WXbdE197d3MdCxQ6rxRCC2

## Decisões que valem
- **Ordem (README do Eduardo, 2026-12-09):** fase A migra o CRM inteiro para a [[1060crm-api]], sem migration e com o front parado; fase B constrói a prospecção em cima dela. Primeira operação planejada para 24/05.
- Motor e números na VPS e na Evolution atuais, sem custo de servidor; números da prospecção só em instâncias `prosp-`, separadas das do NapShift.
- Hub de números: todos refletem um SDR só; rodízio por carga de cada número.
- Mensagens: curtas, uma pergunta, sem link, preço, emoji nem travessão; apresentam o NapShift, **nunca "1060"**.
- O que evita bloqueio é pouca denúncia, não esconder volume: técnicas para despistar a detecção do WhatsApp (máscara de IP e afins) foram recusadas e não entram no plano.
- Custos: servidor, Evolution e raspagem saem de graça; sobram chips e IA (~R$ 150/mês a 100/dia).

## Estado em 2026-12-09
Fase A adiantada: as 36 rotas da v1 estão escritas e testadas na [[1060crm-api]], em commits locais, ainda sem push. A meta da S0 é a API no ar (só leitura) na segunda 14/12.

## Estado em 2026-12-11
A fase A está no ar na [[1060crm-api]]. O motor da fase B também está lá, mas **dormente**: só liga com `PROSPECCAO_LIGADA` e depois das migrations. No PC dá para simular tudo com WhatsApp e IA falsos. O front novo do [[1060crm]] já tem as telas do CRM e a importação; as telas da prospecção são as etapas E9 a E13 do plano do front.

## Relacionamentos
- Reusa o desenho do SDR do [[NapShift Backend]].
- Cockpit no [[1060crm]]; dados pela [[1060crm-api]].
- Vende os produtos de [[Vendas]].
