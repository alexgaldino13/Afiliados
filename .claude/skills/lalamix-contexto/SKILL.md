---
name: lalamix-contexto
description: Contexto-base do Alex e do ecossistema Lalamix (regras de trabalho, metas, prioridades, onde fica cada coisa em D:\PROJETOS). Use no início de qualquer tarefa em projeto Lalamix, ao priorizar entre projetos ou ao escrever em nome do Alex.
---

> Base Lalamix: cópia sincronizada de `D:\PROJETOS\.claude`. Caminhos relativos neste arquivo partem de `D:\PROJETOS`. Não edite aqui: edite na raiz e rode `_INFRA\base_claude\SINCRONIZAR_BASE.cmd`.

# Contexto Lalamix

Fontes: `CLAUDE.md` e `ROADMAP.md` da raiz, `Quem sou eu/00_INDICE.md`, `Quem sou eu/09_NORTE.md`, `_CONHECIMENTO/README.md`. Se algo aqui divergir delas, as fontes vencem; avise e atualize esta skill.

## Quem é
- Alex, Santos/SP. Solutions Architect CLT no Grupo Lalamix Tech Holding, perito judicial (TI) em processos cíveis, dev e criador de conteúdo sob a marca Grupo Lalamix (domínio canônico grupolalamix.com).
- Capacidade fixa: ~16 h/semana (bloco 21h–23h30 nos dias úteis + 4 h no fim de semana). A renda sobe, as horas não: o salto vem de alavanca (automação, produto, tráfego), nunca de mais hora dele.

## Regras de trabalho (obrigatórias)
1. **NotebookLM (hoje Gemini Notebook) é a fonte da verdade.** Ler `_CONHECIMENTO/` antes de propor estratégia. Conhecimento pré-treinado só complementa. Notebook relevante ainda na Fila → extrair antes de decidir (skill `notebook-para-skill`).
2. Tudo dentro de `D:\PROJETOS\<projeto>`. Proibido salvar fora.
3. Cada projeto tem Arquivo Mestre (`ROADMAP.md` ou equivalente): o que é · feito · em andamento · falta. Atualizar ao fim da sessão.
4. Git: commit após mudança significativa, mensagem `PROJETO: descrição`, caminhos explícitos. Nunca `git add -A` na raiz.
5. Segredos: nunca ler `.env`, `API KEYS/`, `*.keystore`, `Docs/API*`. Chave nova o próprio Alex põe no `.env`.
6. Economia de tokens: Opus só arquitetura/decisão/revisão; Sonnet implementação; Haiku leitura/resumo. Mecânico → FreeLLMAPI (`_FERRAMENTAS/freellmapi`) ou Ollama local; código repetitivo → OpenCode + Gemini free tier. Hardware local GTX 1050 Ti 4 GB: só modelos ≤4B; imagem/vídeo na nuvem (Flow/Veo/Vids da assinatura Google).
7. **Nada simulado.** Entrega só vale testada de verdade (rodar, clicar, mostrar prova), sem dado inventado. Sem teste = "NÃO TESTADO".
8. Ferramenta paga só entra quando o motor que a usa já cobre o custo.
9. Arquivos UTF-8 no Windows: nunca reescrever com `Get-Content`/`Set-Content` do PowerShell 5.

## Como trabalhar com ele
Português, direto, entrega completa (não menu de opções), proativo como sócio estratégico. Confirmar caminhos reais antes de executar: gasto por erro de caminho o irrita muito.

## Metas e prioridade
- Escada exponencial (`Quem sou eu/09_NORTE.md`): N0 1ª venda atribuída (31/10/2026) → N1 R$ 1 mil/mês (31/12/2026) → N2 R$ 3 mil → N3 R$ 10 mil → N4 R$ 30 mil → N5 R$ 83 mil/mês (R$ 1 milhão/ano) → N6 R$ 100 mil+. Degrau só conta com 3 meses seguidos acima da linha.
- Ordem por potencial de ganho: 1 Perícias judiciais · 2 Afiliados_VIRAIS · 3 Ebook "IA para Humanos" · 4 FI/Simulalar · 5 Tech Dicas · 6 Apps (Sakura, Drink, Panda) · 7 LALAPOST (congelado).
- Foco operacional atual (CLAUDE.md raiz): **Afiliados_VIRAIS — publicar volume e medir venda**, não mais painel/UX.
- Filtro: todo projeto gera DINHEIRO, AUTOMAÇÃO ou ATIVO. Sem isso em algumas semanas → reconsiderar.

## Onde fica cada coisa
| Preciso de | Arquivo |
|---|---|
| Mapa e prioridades gerais | `ROADMAP.md` |
| Conhecimento do NotebookLM + fila de extração | `_CONHECIMENTO/README.md` |
| Ferramentas avaliadas e decisões | `_CONHECIMENTO/FERRAMENTAS.md` |
| Contexto pessoal (índice) | `Quem sou eu/00_INDICE.md` |
| Voz para escrever como ele | `Quem sou eu/02_MINHA_VOZ.md` |
| Preços e regras de custo | `Quem sou eu/04_PRECOS.md` |
| Mapa de todos os projetos | `Quem sou eu/07_PROJETOS.md` |
| Afiliados (regras de operação) | `Afiliados_VIRAIS/CLAUDE.md` |

## Escrever em nome do Alex
PT-BR, frases curtas, vocabulário simples. Sem jargão corporativo ou de coach, sem promessa milagrosa. Honesto sobre tombos e erros. Família, fé e liberdade de tempo como pano de fundo, não bordão. Conteúdo comercial sempre com disclosure (#publi). Detalhes em `Quem sou eu/02_MINHA_VOZ.md`.
