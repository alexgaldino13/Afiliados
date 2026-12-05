---
name: afiliados-achadinhos
description: Playbook de produto e criativo para afiliado de achadinhos no Brasil (Shopee, TikTok Shop, Mercado Livre, Amazon BR), destilado do NotebookLM. Use ao escolher produto, escrever roteiro ou legenda, planejar lote de vídeos ou revisar criativo do Afiliados_VIRAIS ou do GTA6_Radar.
---

> Base Lalamix: cópia sincronizada de `D:\PROJETOS\.claude`. Caminhos relativos neste arquivo partem de `D:\PROJETOS`. Não edite aqui: edite na raiz e rode `_INFRA\base_claude\SINCRONIZAR_BASE.cmd`.

# Achadinhos — playbook (fonte: NotebookLM)

Fontes: `_CONHECIMENTO/notebooklm/lote1-afiliados-tiktok-amazon-dark.md` e `_CONHECIMENTO/notebooklm/afiliado-low-ticket.md` (extraídos em 06/10/2026, validade 60 dias → reextrair a partir de 05/12/2026).
**Operação (aprovar, publicar, painel, esteira) segue `Afiliados_VIRAIS/CLAUDE.md`.** Esta skill não muda nenhuma regra de lá.
ANEDOTA = número citado na fonte sem prova. Nunca usar como promessa.

## 1. Escolher o produto
- Viral, com **estoque alto** e **comissão ≥10%** (exceção: ticket acima de R$ 150). Público VIRAIS: casa, organização, presentes úteis; ticket até R$ 150.
- Minerar campeões no Kalodata (vendas) e em "onde compra?" no X/Twitter.
- Viralizar depois que o estoque esgota perde o link: checar estoque antes do lote.

## 2. Criativo que converte
- **Foto REAL do produto como base, sempre.** IA inventando design = problema com comprador e risco de ban. Roupas: frente e costas.
- Clipes de **8–10 s** gerados em lote e unidos no editor. Gancho de curiosidade nos primeiros segundos para forçar comentário.
- CTA falado em PT: "carrinho laranja" + escassez de estoque.
- Formatos que funcionam: POV, entrevista com storytelling, lotes de 8 s.
- **3–5 vídeos diferentes por produto** antes de escalar.
- Motor principal: Google Flow / Veo 3 (assinatura já paga); Gemini (Nano Banana) para imagem. Storyboard antes do vídeo final economiza créditos.
- Conferir antes de publicar: dedos extras, logo distorcido, produto diferente do anunciado, promessa falsa → tudo isso derruba conta.

## 3. Volume e distribuição
- Meta de alcance: **15–20 vídeos/dia** somando Shopee Vídeos e TikTok.
- Lotes de geração: **até 25 por vez** (acima de 40 simultâneos trava).
- Canais nativos de compra primeiro (Shopee Vídeos, TikTok Shop): não dependem de API.
- Represar tráfego em grupos de WhatsApp/Telegram de achadinhos (evita bloqueio de link). Spam de link em grupo sem valor está ultrapassado.
- Reciclar vídeo validado entre redes (TikTok ↔ Pinterest) com edição leve.
- Pinterest = tráfego de meses; blog/SEO continua forte.

## 4. Comissões de referência
Shopee 1,5% base + 10–20% extra (lojas participantes/Shopee Vídeos), cookie 7 dias · Mercado Livre 8–16% (moda, calçados, bolsas, fitness) · Amazon 0–13% (até 15% por categoria), atribuição 24 h no carrinho, saque mínimo R$ 30, API só após vendas · Infoproduto 50–85%.
Média achadinho no ROADMAP: R$ 3–8 por venda.

## 5. Erros que custam caro
- **Link direto de afiliado no Meta Ads bloqueia a conta.**
- Parar criativos por 12–15 dias satura o perfil.
- Roteiro genérico satura; variar nicho/estética para não cair em "conteúdo repetitivo".
- IA simulando celebridade = ban.
- Prompt ruim queima créditos: storyboard primeiro.
- Comprar estoque antes de validar.

## 6. Low ticket (motor 2, quando for a vez)
Mecanismo Único (data, região ou nicho de identidade) barateia o leilão da Meta. Meta Ads teste R$ 6–15/dia; escalar só com ROI > 1,5. Criativos com metadados limpos.
ANEDOTAS da fonte: R$ 112k em 2 meses partindo de R$ 154; R$ 100k/ano orgânico Shopee Vídeos.

## Saída esperada ao usar esta skill
Para cada produto: critério atendido (comissão, estoque, ticket), 3–5 ganchos diferentes, roteiro de 8–10 s com CTA "carrinho laranja", legenda com #publi e checklist de qualidade do item 2. Entregar no formato que o pipeline do VIRAIS espera (`Afiliados_VIRAIS/pipeline/09_lote_roteiros.py`, modelo de planilha em `Afiliados_VIRAIS/pipeline/lote_produtos.exemplo.csv`).
