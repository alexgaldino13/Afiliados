---
name: tiktok-shop
description: Playbook do notebook TIKTOK SHOP para liberar a loja, modelar vídeo viral de produto e gerar roteiro e prompts de vídeo com IA (Gemini e Google Flow). Use ao planejar ou produzir vídeo para TikTok Shop, analisar um viral de produto ou escrever roteiro curto com gancho e CTA.
---

> Base Lalamix: cópia sincronizada de `D:\PROJETOS\.claude`. Caminhos relativos neste arquivo partem de `D:\PROJETOS`. Não edite aqui: edite na raiz e rode `_INFRA\base_claude\SINCRONIZAR_BASE.cmd`.

# TikTok Shop — playbook (fonte: NotebookLM)

Fontes: `_CONHECIMENTO/notebooklm/tiktok-shop.md` (extrato) e `_CONHECIMENTO/notebooklm/tiktok-shop-respostas.md` (rascunho, esclarecimento e perguntas de prova), de 28/10/2026, validade 60 dias (reextrair a partir de 27/12/2026).
Complementa a skill `afiliados-achadinhos` (critério de produto, volume, erros). **Operação (aprovar, publicar, gastar) segue `Afiliados_VIRAIS/CLAUDE.md`.**
ANEDOTA = número sem prova na fonte. Nunca usar como promessa.

## Critérios de decisão
- Nichos que mais vendem: roupas femininas e casa/decoração. Preferir produtos coringa de venda contínua (ex.: calças).
- Para liberar a loja: **basta 1000 seguidores** (ANEDOTA: 1.000 em 3 dias ou 2.000 em 10 dias).
- Personagem para crescer rápido: neutro e popular, tipo **o tal do fazendeiro**. Evitar perfil sensual ou "mulher da roça": o público tem receio de curtir e seguir em público.
- Automatizar 100% o determinístico (download, transcrição, cálculo de tempo/palavras, postagem). Criativo (gancho, roteiro, prompt) fica com a IA guiada por skill, não com script rígido.

## Passo a passo
1. **Aquecer antes de postar.** Postar logo após criar a conta, sem aquecer o perfil, pode prejudicar o alcance. Vídeos curtos (cerca de 7 segundos) que puxam comentário.
2. **Minerar um viral campeão.** Baixar o vídeo, extrair transcrição e o "DNA de estilo": ritmo, cortes e gancho.
3. **Escrever o roteiro** a partir do DNA, em português: Gancho → Conteúdo → Prova Social → CTA, com **até 25-30 palavras**.
4. **Gerar o visual.** Subir a **foto real do produto** junto ao prompt no Google Flow (VO3.1 Lite, sem marca d'água) ou no Gemini, em **formato 9x16**. Influenciadora consistente: fixar no prompt as características físicas e a roupa em toda cena nova.
5. **Variar o formato:** POV, apresentadora com avatar ou B-roll.
6. **Publicar** com áudio em alta, só pelo fluxo de aprovação do VIRAIS.

## Ferramentas (ordem de uso pelo custo)
1. Gemini e o Google Flow (assinatura Google já paga): roteiro, imagem (Nano Banana) e vídeo.
2. Pipit AI (grátis): foto falante/avatar com voz.
3. "Rigsfield" (Seedance 2.0 / Nano Banana Pro; o nome na fonte provavelmente é Higgsfield): 30 dias grátis, depois créditos (2 por imagem 4K, 45-90 por vídeo). **Regra Lalamix: Higgsfield só após a 1ª comissão recorrente.**
4. Claude Code: análise de frames e automação. Consome tokens, então usar o modelo mais barato que resolve.

## Tráfego pago (low ticket, quando for a vez)
- Começar "pezinho no chão": **R$ 150 é o investimento TOTAL inicial, NÃO orçamento por dia** (o rascunho do notebook errou isso; esclarecido nas fontes).
- Escalar reinvestindo o lucro diário. ROI acima de 1,5 → +30% no orçamento diário.
- Subir de 5 a 15 criativos novos por semana. **Ficar sem subir novos criativos** fadiga os anúncios e destrói a escala.
- Low ticket: oferta cara (ex.: R$ 297) remodelada para R$ 19,90–97.
- Nunca link direto de afiliado no Meta Ads (ver `afiliados-achadinhos`).
- Números da fonte: R$ 154,74 → R$ 112.147,77 em pouco mais de 2 meses (comprovado em dashboard); R$ 300.000 em 7 dias (ANEDOTA).

## Erros a evitar
Postar sem aquecer · personagem errado · parar criativos · executar plano de IA sem ler · trocar rosto ou roupa da influenciadora entre cenas · automatizar o roteiro com script rígido.

## Saída esperada
Por produto: (1) DNA do viral de referência (gancho, ritmo, cortes); (2) 3 roteiros de até 25-30 palavras (Gancho/Conteúdo/Prova Social/CTA), com #publi na legenda; (3) prompt de imagem em inglês (modelo, iluminação, cenário, 9x16); (4) prompt de vídeo com câmera, iluminação, fala e ação, sem descrever a peça (a foto real mostra o produto).
