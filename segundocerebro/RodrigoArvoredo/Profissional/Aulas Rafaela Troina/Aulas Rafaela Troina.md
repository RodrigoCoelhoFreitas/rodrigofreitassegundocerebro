---
tags: [projeto, aulas]
---

# Aulas Rafaela Troina

Ramificação de [[Profissional]]. Materiais de aula de inglês feitos para a professora **Rafaela Troina**, que dá aulas individuais de 60 minutos (A1 a B2, CEFR, e preparação para o Cambridge B2 First). Até 2026-12 o Rodrigo fazia esses materiais no ChatGPT, guiado por um "prompt mestre". Desde 2026-12-17 são feitos com o Claude Code.

## Regras do trabalho
- **Pelo menos 1 hora de aula de verdade** (o Rodrigo pediu em 2026-12-17). O slide 2 traz a rota (aquecimento, explicação, prática, conversação) e o Teacher Guide tem o roteiro minuto a minuto, com extensões "se sobrar tempo".
- Só o nome da professora nos materiais, **nunca nome de escola**.
- Entrega padrão: **apresentação em PPTX + a mesma em PDF + Teacher Guide em PDF**. Gabaritos ficam só no guia. Material pós-aula da aluna (Practice Pack) só quando pedirem.
- Slides em inglês britânico (padrão Cambridge); o Teacher Guide traz as orientações em português.

## Identidade visual
- Padrão "RT" dos decks anteriores mantido: etiqueta numerada ("04 / REPORTED STATEMENTS"), título forte, cards branco / azul-claro / verde-claro e faixa verde de instrução. Papel creme `F5F1EA`, navy `1B2D3A`, teal `177A6E`, coral `C8414A`.
- Ajustes de 2026-12-17: **assinatura "Rafaela Troina"** em letra cursiva (Great Vibes) com "ENGLISH LESSONS" embaixo, na capa e no rodapé de cada slide; balão de fala com "RT" como marca; capa ilustrada; títulos à esquerda; fontes Lato (texto) e Courgette (destaques).
- Teacher Guide e Practice Pack: A4 com papel pautado e margem vermelha, títulos em vermelho e caixas coloridas.

## Onde fica e como gera
Pasta de trabalho `C:\Users\Gamer\Documents\projetos\aulas-rafaela\` (fora do git), com uma subpasta por aula:
- `build-deck.js` gera o PPTX (pptxgenjs);
- `tools/ppt-export.ps1` abre no PowerPoint (automação COM), **embute as fontes** e exporta PDF e PNG de cada slide para revisão;
- `teacher-guide.html` e demais folhas viram PDF pelo Chrome (`tools/render.js`, puppeteer-core);
- `assets/` guarda as assinaturas em PNG e `fonts/` as fontes. Lato e Courgette foram instaladas só para o usuário do Windows desta máquina.

Os arquivos entregues também ficam guardados aqui no vault, numa subpasta por aula.

## Aulas
### Reported Speech — B2 First (2026-12-17)
Para uma aluna B2 que vai fazer a prova Cambridge B2 First na França. Tópicos: reported statements, reported questions, commands e reporting verbs. Arquivos em `Reported Speech/`:
- `Rafaela_Troina_Reported_Speech_Aula_60min.pptx` e `.pdf`: 22 slides — "Who said what?". Aquecimento 5 min, explicação 22, prática 21, conversação 12. Inclui as armadilhas típicas de quem fala português e francês (*said me*, *explained me*, *suggested me to*), uma atividade integradora (reportar uma ligação) e key word transformations no formato do Use of English Part 4.
- `Rafaela_Troina_Reported_Speech_Teacher_Guide.pdf`: 4 páginas — roteiro, notas de gramática, erros comuns, traduções, gabarito completo e perguntas extras de conversação.
- `Rafaela_Troina_Reported_Speech_Common_Mistakes.pdf`: folha única para a aluna com 16 erros comuns (errado → certo → regra) e um checklist rápido.
