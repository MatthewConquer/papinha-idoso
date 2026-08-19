# Pendências, Gates e Riscos

> Atualizado: 2026-08-19

## 🔴 Bloqueadores estruturais (resolver antes da Fase 6)

### 1. Buraco de autoridade — revisão por nutricionista

**Status:** aberto · **Prioridade:** máxima

Nicho adjacente à saúde. Com a decisão de incluir módulos de condição
(`03-arquitetura-modulos.md`), isso deixou de ser diferencial de marketing e virou
**requisito estrutural**.

Ensinar comida macia é uma coisa. **Orientar dieta para diabético e hipertenso é outra** — e a
consequência de errar não é uma review ruim, é glicemia descompensada em pessoa de 80 anos.

**Impacto se não resolver:**
- Bloco 8 da página (Autoridade) fica vazio
- Garantia fica frágil
- Risco real ao usuário final

**Ação:** identificar nutricionista (preferência: especialização em geriatria ou disfagia)
disposto a revisar e assinar. Entra na conta de custo **agora**, enquanto é barato.

### 2. Aviso obrigatório de insuficiência renal

**Status:** definido, a implementar

Receitas boas para hipertensão (baixo sódio, alto potássio) podem ser **perigosas** para renal
crônico — e renal crônico quase sempre tem hipertensão junto, então essa pessoa vai entrar pela
página do ângulo de pressão.

**Texto obrigatório na página e dentro do produto:**
> *"Se o seu idoso tem problema nos rins, essas receitas precisam ser revisadas pelo
> nefrologista ou nutricionista dele antes."*

---

## 🟡 Pendências de pesquisa (não travam decisão principal)

| # | Item | Afeta | Status |
|---|---|---|---|
| 1 | **Prevalência de anemia em idosos brasileiros** | Módulo 7 (Tier 2) | Não buscado. Não trava — módulo de Tier 2 |
| 2 | **Interação proteína × levodopa no Parkinson** | Módulo 8 (opcional) | Não verificado. Não usar como conteúdo até confirmar com fonte |
| 3 | **Nome da oferta** — "papinha" é passivo de conversão? | Posicionamento inteiro | Hipótese forte. Valida na Fase 2 observando como a categoria fala |
| 4 | **Concorrentes escalados usam especificidade na copy?** | 2 pontos provisórios do Filtro 1 | Resolve na Fase 2. Não muda a classificação NICHO |

---

## 🟢 Restrições permanentes (já decididas, aplicam a todas as fases)

1. **Copy ataca por rotina e praticidade, nunca por condição médica nomeada.**
   "A marmita da semana" ✅ · "Resolva a disfagia" ❌

2. **Zero agitação de dor.** Persona carrega culpa; agitar produz vergonha e bounce.
   Alavanca é **alívio e permissão**.

3. **Ângulos de condição usam redação lateral.**
   "sem açúcar" ✅ · "para diabéticos" ⚠️ (alegação de saúde — risco Meta)

4. **Escalar no ângulo funcional.** Os ângulos de condição são para teste, não para escala
   principal — risco de reprovação maior.

5. **Insuficiência renal nunca embutida** no produto principal.

---

## Gates do workflow

| Gate | Fase | Critério | Status |
|---|---|---|---|
| **1** | 3 — `validador-checklist-100k` | APROVADA / RESSALVAS / DESCARTADA. Se descartada, volta pra Fase 2 | ⬜ Pendente |
| **2** | 1 — nível de consciência | Se Inconsciente do Problema → matar a concepção | ✅ Passou (Consciente do Problema → Solução) |
| **3** | 8 — `validador-mvt-10-caracteristicas` | Bloco fraco volta pra Fase 5/6 antes de produzir | ⬜ Pendente |

---

## 🔴 Riscos abertos após a Fase 2

### R1 — Disposição a pagar (MAIOR INCERTEZA DO PROJETO)
7 de 8 infoprodutos do nicho têm **zero avaliação**; os únicos com tração são para **cuidador
profissional**. Em contraste, 1 SKU de suplemento físico tem **5.127 avaliações**.
Não está decidido se é gap de execução ou mercado que não compra informação.
**Teste antes de investir em produto** — ver `06-decisoes-pos-fase2.md` §9.

### R2 — Promessa da sonda é bloqueante
"Evitar a sonda" é o desejo mais forte medido (76/573) **e** promessa de desfecho clínico que
não podemos entregar, sustentar ou anunciar. Ver `06-decisoes-pos-fase2.md` §5.2 para as
formulações permitidas.

### R3 — Biblioteca de Anúncios da Meta não verificada
RQ-07 está atendido em 5 superfícies orgânicas, mas **não** contra anúncios pagos ativos.
É o mesmo teste que resolve R1.

### R4 — Buraco de autoridade agravou
0 de 8 concorrentes tem autoridade clínica assinada. Deixou de ser diferencial e virou
**o maior buraco de conversão do nicho** — e a maior oportunidade.

## Próxima ação

**Gate 1** — `validador-checklist-100k`, precedido de:
1. Varredura da Biblioteca de Anúncios da Meta (resolve R1 e R3)
2. Decisão sobre o teste de dor de R$100–200
3. Encaminhamento do nutricionista/fono (R4)

**Pendências de pesquisa 1–4 da Fase 1: todas resolvidas.** Ver `06-decisoes-pos-fase2.md`.
