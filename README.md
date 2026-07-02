# 🛒 Ações de Consumidor por Precedente

> Volume com qualidade: biblioteca de teses por réu-tipo (bancos, aéreas, telecom, planos de saúde) com status de vigência, dano moral em faixas realistas ancoradas em julgado, e a escolha certa entre JEC e vara.

**No dia a dia:** *Chegaram 6 casos de negativação indevida na semana. O estagiário ia replicar a petição de 2023 — a skill barra: a tese de dano moral presumido segue viva (Súmula 385 conferida: não havia negativação anterior legítima), mas o valor pedido estava fora da faixa que a turma recursal local vem confirmando. Sai o lote de iniciais no JEC com tese vigente, valor defensável e pedido de tutela para baixa em 48h — produção em escala sem protocolar tese morta.*

## Por que usar

- 📚 **Biblioteca de teses por réu-tipo** — banco, aérea, telecom, plano de saúde, e-commerce: cada tese com precedente verificado e `status_vigencia`
- 💰 **Dano moral realista** — faixas por cenário ancoradas em julgados, não pedido inflado que vira sucumbência
- ⚖️ **JEC × vara** — teto de 40 SM, necessidade de perícia, recorribilidade: árvore de decisão
- 🔄 **Inversão do ônus** — art. 6º, VIII CDC pedida na hora certa, com verossimilhança demonstrada
- ⚡ **Tutelas típicas** — baixa de negativação, restabelecimento de serviço/cobertura em 48h

## Instalação por modelo de IA

| Plataforma | Como instalar |
|---|---|
| **Claude Code** (recomendado) | `git clone https://github.com/neimaciel/consumidor-litigios ~/.claude/skills/consumidor-litigios` → invocar com `/consumidor-litigios` |
| **Claude.ai / Claude Desktop** | Criar Projeto "Ações de Consumidor por Precedente" → colar `SKILL.md` nas instruções → subir `workflows/`, `templates/` e `lib/` como conhecimento |
| **ChatGPT (GPT personalizado)** | Criar GPT → `SKILL.md` em *Instructions* → `workflows/`, `templates/`, `lib/` em *Knowledge* → ativar *Code Interpreter* para cálculos |
| **Gemini (Gem)** | Criar Gem "Ações de Consumidor por Precedente" com `SKILL.md` nas instruções + arquivos anexados |
| **Gemini CLI** | Clonar o repo e referenciar o caminho no `GEMINI.md` do projeto |
| **Cursor / Windsurf / Codex CLI** | Clonar no repo do escritório e apontar `.cursor/rules` / `AGENTS.md` para `SKILL.md` |

> Regra de ouro: `SKILL.md` é sempre a **instrução de sistema**; `workflows/`, `templates/` e `lib/`
> são a **base de conhecimento**; `scripts/` (quando houver) só executa em plataformas com runtime.


## Comandos

```
/consumidor-litigios triagem           # o caso fecha com qual tese testada?
/consumidor-litigios jec-ou-vara       # escolha de rito
/consumidor-litigios dano-moral        # faixa realista por cenário
/consumidor-litigios inicial <reu>     # peça por réu-tipo
```

## Aviso — ferramenta de apoio, não substituto

Esta skill instrumenta o advogado; **não** substitui julgamento profissional.
Estratégia processual, decisão de acordo e casos sensíveis são decisão humana —
artefatos que exigem essa decisão saem marcados `STATUS: AGUARDANDO DECISÃO DO ADVOGADO`.
Toda citação legal deve ser conferida na fonte antes do protocolo.

---
**Mantenedor:** [@neimaciel](https://github.com/neimaciel) · Suíte skills-advocacia · MIT
