# Workflow — Da Concepção à Oferta Completa

Pipeline de 9 fases com **3 gates**. Gate = ponto onde a concepção pode morrer ou pivotar.
Barato matar aqui; caro matar depois de produzir.

## Status

| Fase | O que faz | Skills | Status |
|---|---|---|---|
| **0** | Enquadramento (digital/físico, ticket, ativos) | — | ✅ Concluída |
| **1** | **DNA da Oferta** — 3 filtros MVT | `diagnosticador-filtros-mvt` | ✅ Concluída → `01-dna-oferta.md` |
| **1.5** | Dimensionamento de mercado | pesquisa direta | ✅ Concluída → `02-tamanho-mercado.md` |
| **1.6** | Arquitetura de módulos por condição | pesquisa direta | ✅ Concluída → `03-arquitetura-modulos.md` |
| **2** | Realidade de mercado | **Delegada** — briefing em `docs/briefings/fase2-pesquisa-organica.md`, executado em ambiente com rede aberta. Retorno alimenta Fase 3 | 🔵 Delegada |
| **3** | 🚧 **GATE 1** — validação da concepção | `validador-checklist-100k` | ⬜ |
| **4** | Persona a fundo (Framework Pesquisa 2.0) | `pesquisador-persona-profundo` | ⬜ |
| **5** | Diferenciação e embalagem | `gerador-mapa-vantagem` → `seletor-pilares-modelagem` → `recomendador-formato-mvt` | ⬜ |
| **6** | Oferta completa | `estruturador-oferta-mvt` → `gerador-bonus-mvt` → `gerador-orderbumps-mvt` | ⬜ |
| **7** | Matemática antes de gastar | `simulador-funil-ticket` + `calculadora-linha-base-diagnosticador` | ⬜ |
| **8** | 🚧 **GATE 3** — auditoria final | `validador-mvt-10-caracteristicas` | ⬜ |
| **9** | Saída pra produção | `gerador-briefings-criativos` + `gerador-mockup` + `gerador-prompt-seedance` | ⬜ |

## Os 3 gates

- **GATE 1 (Fase 3)** — `validador-checklist-100k` retorna APROVADA / COM RESSALVAS / DESCARTADA.
  Se DESCARTADA, volta pra Fase 2 com outro ângulo. Não se empurra concepção reprovada.
- **GATE 2 (Fase 1, já passado)** — se a persona fosse Inconsciente do Problema, a concepção
  morreria aqui. Passou: persona é Consciente do Problema → Solução.
- **GATE 3 (Fase 8)** — bloco com nota fraca volta pra Fase 5 ou 6 antes de qualquer produção.

## Pós-oferta (fora do escopo "chegar à oferta completa")

`calculadora-linha-base-diagnosticador` → `diagnosticador-anatomia-criativo` →
`monitor-bloco-fase` → `lateralizador-criativos-mvt`

## Notas

- `scanner-concepcoes-quentes` foi **removido do fluxo** por decisão do operador.
- Fase 2 depende de fontes orgânicas (Reddit, YouTube, Trends, TikTok). Se envolver Apify,
  a política de key única (`apify-rotator`) vale: uma key ativa por vez, troca manual.

## Nota sobre execução da Fase 2

O ambiente remoto desta sessão bloqueia egress (403 no proxy para YouTube, Google Trends,
Reddit, marketplaces). A Fase 2 foi **delegada** a uma instância de Claude Code com rede
aberta, via `docs/briefings/fase2-pesquisa-organica.md`.

O relatório de retorno (`relatorio-fase2-espionagem-organica.md`) é o input da Fase 3.

⚠️ **Apify:** removido do fluxo por decisão do operador. A remoção precisa ser feita no
claude.ai (Configurações → Skills) — apagar em disco não persiste, o sync restaura.
