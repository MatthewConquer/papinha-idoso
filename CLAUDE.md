# Papinha para Idosos — Contexto do Projeto

Operação de **infoproduto digital low ticket** seguindo a metodologia **MVT (Marketing de Vantagem)**.

- **Ticket alvo:** R$ 17,90 a R$ 27,90
- **Formato:** digital (o operador trabalha exclusivamente com infoproduto)
- **Status:** Fase 1 concluída · Fase 2 pendente
- **Nome "Papinha para Idosos" é PROVISÓRIO** — ver ponto crítico #1 em `docs/01-dna-oferta.md`

## Regras operacionais desta operação

1. **`scanner-concepcoes-quentes` está FORA do fluxo.** Decisão do operador. A Fase 2 usa
   `espionagem-organica-mvt` → `extrator-tabela-concepcao` → `detector-oceano-azul`.
   A skill continua instalada, apenas não é usada neste projeto.

2. **`copywriting-mvt` não está instalada neste ambiente.** O `diagnosticador-filtros-mvt`
   a referencia como downstream, mas ela não existe aqui. A copy da página é escrita
   diretamente a partir do DNA + arquitetura de blocos.

3. **`diagnosticador-filtros-mvt` é ponto de entrada obrigatório** de qualquer nova
   concepção. Já rodou para esta — resultado em `docs/01-dna-oferta.md`.

4. **Nicho adjacente à saúde.** Consequências permanentes:
   - **A condição É nomeada na copy** (DIABETES, PRESSÃO ALTA…) — decisão do operador.
     A regra é: **prometa o que a comida faz, não o que vai acontecer com ela.**
     Semáforo completo em `docs/09-regras-comunicacao.md` — leitura obrigatória antes de
     escrever qualquer copy.
   - Insuficiência renal fica fora do produto, com aviso explícito.

5. **Não inventar número.** Toda estimativa de mercado neste repo carrega fonte e nível de
   confiança. Onde o dado não existe, está marcado como pendência — não preenchido por chute.

## Índice

| Arquivo | Conteúdo |
|---|---|
| `docs/00-workflow.md` | Pipeline de 9 fases, gates e status atual |
| `docs/01-dna-oferta.md` | DNA da Oferta (Fase 1) — persona, consciência, arquitetura de blocos |
| `docs/02-tamanho-mercado.md` | Estimativa de mercado com fontes |
| `docs/03-arquitetura-modulos.md` | Módulos de condição do produto + estratégia de página única |
| `docs/04-pendencias.md` | Itens em aberto, gates e riscos |
