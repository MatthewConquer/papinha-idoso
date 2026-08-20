# DNA da Oferta — Marmita Adaptada para Idoso (nome provisório)

> Reescrito em 2026-08-19, depois da Fase 2.
> **Versão anterior descartada:** mirava a persona da crise (engasgo/sonda) e ranqueava os
> módulos por prevalência clínica. Ambos foram corrigidos pelo campo — ver `06-decisoes-pos-fase2.md`.
>
> Este documento é o resumo operacional. A definição densa está em `07-tabela-concepcao.md`.

---

## FILTRO 1 — Tipo de Oferta

**NICHO** · Massa 1/10 · Nicho 9/10 · Confiança **ALTA**

Dor de grupo específico com terminologia própria, contexto situacional claro e produto que exige
adaptação por perfil. A Fase 2 fechou os 2 pontos que estavam provisórios: **não existe
concorrente escalado neste nicho** — 7 de 8 ofertas diretas têm zero avaliação e nenhuma usa
especificidade de persona, condição ou momento na copy.

## FILTRO 2 — Sub-segmentação de Persona

**Persona primária:** mulher de 40 a 60 anos, filha do idoso, cuidadora principal não escolhida
e não treinada. Decide, compra e cozinha.

**Quatro portas de entrada** (confirmadas em campo):

| # | Porta | Estado |
|---|---|---|
| 1 | Já cozinha em lote no fim de semana | Repertório esgotado |
| 2 | Cozinha todo dia | Trava na decisão diária |
| 3 | Foi atingida há pouco (prótese nova, AVC, perda dentária) | Sem método e sem repertório |
| 4 | Cuidadora contratada | Mesmo trabalho, motivação profissional |

> **O que qualifica não é a rotina de cozinha — é a responsabilidade por alimentar alguém que
> não mastiga direito.**

**Ampliação de campo:** filhos, netos, cônjuges e noras aparecem em volume comparável. Copy de
topo fala com **"quem cuida"**, não com "filha".

**String pronta para headline:**
> *"Pra quem cozinha pra alguém que não mastiga direito — e já não sabe mais o que fazer de
> diferente."*

## FILTRO 3 — Nível de Consciência

**Consciente do Problema** *(corrigido — antes classificado como "Problema → Solução")*

Ela vive a dor, nomeia em vocabulário próprio e já esgotou a solução óbvia. Mas **não sabe que
existe produto à venda para isso**: os termos comerciais do nicho retornam **zero volume no
Google Trends**, enquanto `disfagia no idoso` está **+60% em ascensão**. Ela procura socorro,
não procura produto.

### Alavanca emocional

**ALÍVIO E PERMISSÃO** — mas o que precisa ser aliviado é o **esforço desperdiçado**, não a
vergonha e não o pânico.

| ❌ Não é | ✅ É |
|---|---|
| Culpa — ela não causou a perda dos dentes (10/271 menções) | **Frustração** — ela cozinha e o prato volta cheio |
| Dignidade como entrada (8/271) | Dignidade como **elevação de oferta**, no meio da página |
| Pânico e sonda | Isso é da persona da crise, que está **fora** desta mira |

**A frase-mãe da página:**
> *"Não é que você não se importa. Você já faz o que dá. O que falta não é esforço — é ideia."*

## Arquitetura de Blocos da Página

Estrutura validada contra referência de mercado do mesmo arquétipo (guia alimentar infantil,
mesmo ticket R$17,90/R$27,90):

| # | Bloco | Intensidade | Função |
|---|---|---|---|
| 1 | Hero + badges de atributo | MÉDIO | Reconhecimento em 3 segundos |
| 2 | **Antes/depois visual** | **PESADO** | Papa cinza ❌ vs prato montado com componentes separados ✅ |
| 3 | Demonstrativo — fichas de receita legíveis | **PESADO** | Tangibilidade: ela vê o produto antes de comprar |
| 4 | **Bloco matemático** | MÉDIO | *"Sua mãe vai fazer mais de 1.000 refeições esse ano"* |
| 5 | **Absolvição em dois tempos** | MÉDIO | Nomeia o peso → tira a culpa dela |
| 6 | Qualificação — "ideal para você que" | MÉDIO | 5 itens, cobrindo as 4 portas |
| 7 | Objeção de esforço | LEVE | "Você consegue usar neste fim de semana" |
| 8 | **VOCÊ VAI RECEBER** — blocos por condição | **PESADO** | Onde as condições moram. Fecha o message match do criativo |
| 9 | **Grid de 12+ marmiteiras diferentes** | **PESADO** | Prova visual de variedade |
| 10 | Bônus | MÉDIO | |
| 11 | Prova / autoridade | MÉDIO-PESADO | Ponto mais frágil — ver `04-pendencias.md` R4 |
| 12 | Dupla oferta | MÉDIO | R$ 17,90 / R$ 27,90 |
| 13 | Garantia · FAQ · CTA · Footer | LEVE | |

**Blocos que saem:** agitação de dor · estatística de engasgo ou morte · qualquer coisa que
sugira desfecho clínico.

## Regras de comunicação (invioláveis)

1. **Prometa o que a comida faz, não o que vai acontecer com ela.**
   ✅ "A fibra segura a subida da glicose" · ❌ "Normaliza a glicemia dela"
   **A condição é nomeada** (DIABETES, PRESSÃO ALTA). Semáforo completo em
   `09-regras-comunicacao.md` — obrigatório antes de escrever copy.
2. **Condição é composição e ângulo de criativo, nunca promessa de hero.**
3. **O inimigo é a repetição, não o liquidificador.**
   ✅ *"Ela come a mesma coisa todo dia?"* · ❌ *"Você bate tudo no liquidificador?"*
4. **Nunca prometer evitar sonda, adiar gastrostomia ou qualquer desfecho clínico.**
5. **Nome:** não usar "papinha" (24/24 produtos da categoria são de bebê; zero volume de busca).
   "Marmita" é mecanismo dentro da página, não nome. Entrada é pelo sintoma.

## Ranking de ângulos de criativo

**1º** Mastigação / come sempre igual · **2º** Perda de peso · **3º** Demência ·
**4º** Diabetes · **5º** Intestino preso

Pressão alta e colesterol permanecem como **módulos do produto** e saem da fila de criativos
(0 menções em 573 comentários — com o viés de corpus declarado em `06-decisoes-pos-fase2.md`).

## Handoff

| Skill | Status |
|---|---|
| `extrator-tabela-concepcao` | ✅ Concluído → `07-tabela-concepcao.md` |
| `estruturador-oferta-mvt` | ⬜ Próximo |
| `gerador-bonus-mvt` · `gerador-orderbumps-mvt` | ⬜ Depois da Tabela da Oferta |
| `recomendador-formato-mvt` | ⬜ Direção já definida: cardápio semanal, não ebook de receitas |
| `gerador-briefings-criativos` | ⬜ Fase 9 |
