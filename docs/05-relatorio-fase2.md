# RELATÓRIO — Fase 2: Espionagem Orgânica
## Papinha para Idosos · Execução em 2026-08-19 · Mercado BR

> **Nota de método.** Coleta feita sem `espionagem-organica-mvt` e sem Apify, conforme instrução.
> Ferramentas: YouTube Data API v3 (garimpo de comentários), endpoints internos do Google Trends
> (radar-google-trends), navegador direto (Hotmart, Amazon.com.br, Mercado Livre), busca web e
> fetch de páginas, e coleta Playwright direta na Biblioteca de Anúncios da Meta.
> Tudo que não foi medido está marcado ⚫ e detalhado na Seção 10.

---

## 0. SUMÁRIO EXECUTIVO

1. **"Papinha" ou "marmita"?** — **Nenhuma das duas como nome de produto.** "Papinha" está
   semanticamente capturada por bebê (24/24 produtos "papinha" da Hotmart são infantis; Google
   Trends não registra volume algum para "papinha para idoso" nas janelas de 3 e 12 meses).
   "Marmita" está capturada por fitness. Mas **"marmita" é o formato certo** — ver 1.4.
2. **Vocabulário da persona** — ela **não** diz disfagia nem dieta pastosa. Ela diz *"engasga"*,
   *"não desce"*, *"cospe"*, *"junta na boca"*, *"bato tudo no liquidificador"*, *"não quer comer"*,
   *"não sei o que fazer"*. 37 verbatims literais na Seção 2.
3. **Quem já vende** — 6 ofertas diretas mapeadas, **todas com zero avaliação**, nenhuma com
   autoridade clínica assinada, nenhuma com mecanismo de lote/congelamento. O termo clínico
   ("disfagia") é território de produto **para fonoaudiólogo**, não para a filha.
4. **Ângulo mais forte** — **engasgo/mastigação é a espinha E o ângulo nº 1**, não só a base.
   Diabetes cai para 4º; **perda de peso sobe para 2º**. Ranking completo na Seção 7.

**A descoberta que ninguém pediu:** o mecanismo de lote/congelamento **já foi pedido
espontaneamente pela persona**, nestas palavras — *"gostaria de saber se posso congelar, porque
gostaria de fazer no final de semana e levar pra casa da minha mae que mora em outra cidade e
ela consumiria durante a semana"*
([YouTube, 2021-09-15](https://www.youtube.com/watch?v=7IOEuIg1Ku4&lc=UgyGu3DgRyeNgh1tcN94AaABAg)).
**Ninguém respondeu.** E a **sonda** — citada 68 vezes em 271 comentários, mais que qualquer
emoção — é o fantasma real do nicho e não aparece uma única vez no briefing.

---

## 1. RESPOSTA À PERGUNTA 1 — "PAPINHA" OU "MARMITA"?

### 1.1 Como a categoria se nomeia

Medi por **três recortes independentes**: produtos à venda, volume de busca e conteúdo orgânico.

**a) Marketplace — Hotmart, busca no navegador, 2026-08-19**

| Busca | O que devolve | Leitura |
|---|---|---|
| `papinha` | 24 produtos visíveis, **100% para bebê** ("Papinha Prática", "Coleção de Papinhas para Bebês", "Do Leite à Papinha", "PAPINHA DE NENEN") | Palavra ocupada por alimentação infantil |
| `marmita` | ~20 produtos, **100% fitness/marmitaria** ("MFC - Marmita Fit Congelada" 4.5(91); "Curso de Marmitas Fit Congeladas" 3.9(51)) | Ocupada por fitness — **mas com venda comprovada** |
| `disfagia` | 24 produtos, **maioria para fonoaudiólogo** (cursos R$279–R$997, mapas mentais, anamnese, mentoria R$999,90) | Termo clínico = mercado B2B profissional |
| `dieta pastosa` | Dominado por **pós-bariátrica** ("5 receitas de sopas para dieta pastosa pós Bariátrica" R$7,99; "Receitas fase Líquida e Pastosa, Cirurgia Bariátrica" R$57) | Ocupado por bariátrica |
| `mastigar` | **Zero produtos do nicho.** "Mastigado" foi sequestrado por material de estudo ("Textos Mastigados", "CRONOGRAMA MASTIGADO PCPE") | Termo inútil para marketplace |

🟢 **CONFIRMADO** — 5 buscas independentes, capturadas via navegador na mesma sessão.

**b) Google Trends — BR, coletado 2026-08-19T20:42Z, 3 janelas por termo**

| Termo | 3 meses | 12 meses | 2004→hoje | Queries relacionadas |
|---|---|---|---|---|
| `papinha para idoso` | **sem dado** (0 pontos) | **sem dado** (0 pontos) | média 3, alta +418% | nenhuma |
| `marmita para idoso` | sem dado (0 pontos) | **53 pontos, média 2**, alta +588% | média 0, alta +111% | nenhuma |
| `comida para idoso que nao mastiga` | **sem dado** | **sem dado** | **sem dado** | nenhuma |
| `dieta pastosa` | **alta +241%** | estável (−12%), média 70 | alta +288% | `dieta pastosa bariátrica`=100 · `dieta pastosa receitas`=29 · `dieta pastosa pós bariátrica`=27 · `dieta pastosa hospitalar`=24 |
| `disfagia` | estável (−7%), média 59 | estável (−10%), média 70 | alta +34% | 18 queries top. **Em ascensão: `disfagia no idoso` +60%** |
| `espessante alimentar` | **alta +75%** | estável (+11%), média 58 | alta +20.497% | `espessante alimentar nestle`=100 (**+70% em ascensão**) |

🟢 **CONFIRMADO** — coleta direta dos endpoints do Trends, arquivo `google_trends.json`.

**Leitura.** Os termos comerciais leigos são **long-tail sem volume mensurável**. Isso **não**
significa nicho inexistente — significa que **ninguém busca por nome de produto**. Ela busca
pelo **sintoma** e pelo **termo que o médico entregou**. E o contraste é o achado: `dieta pastosa`
tem TOP query = *bariátrica*, enquanto `disfagia` tem a query **em ascensão `disfagia no idoso`
(+60%)**. O idoso está entrando pelo termo clínico, não pelo comercial.

**c) Conteúdo orgânico**

A busca `site:youtube.com "papinha" idoso alimentação congelar marmita semana receita` devolveu
**9 de 10 resultados sobre papinha de BEBÊ** (congelar papinha, introdução alimentar, marmitas
de bebê). O único resultado de idoso foi a playlist "Papinha de idosos". 🟡 **INDICATIVO** — 1 busca.

### 1.2 Como a persona fala espontaneamente

Base: 1.843 comentários crus de 16 vídeos; 271 passaram no filtro de vocabulário de dor.

| Registro | Termo | Como aparece na fala real |
|---|---|---|
| Leigo | **"engasga"** | dominante — 47 comentários na categoria DOR-FÍSICA |
| Leigo | **"não quer comer" / "não come"** | 30 comentários na categoria FRUSTRAÇÃO |
| Leigo | **"bato tudo no liquidificador"** | 14 comentários — é o **mecanismo caseiro padrão dela** |
| Leigo | **"não desce" / "junta na boca" / "cospe"** | recorrente, atravessa todos os vídeos |
| Clínico | **"disfagia"** | aparece, mas quase sempre **citando o médico ou a fono**, não como palavra própria |
| Comercial | **"papinha"** | aparece — mas como **sentença recebida**, nunca como escolha |

O uso mais revelador de "papinha":

> *"Meu pai tosse muito com a comida inteira. Os próprios remédios já mandaram fazer papinha"*
> — [YouTube, 2026-06-25](https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzT6a0gzaTm96SZeZ14AaABAg)

E o uso em lista de derrotas:

> *"Ela cospe tudo da boca.não engole.fala fraco.ficou surda.nem papinha.mingau.nem purê.nada!"*
> — [YouTube, 2024-08-01](https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugx5_Q05cnYVK0T7ptF4AaABAg)

Ela **usa** a palavra, mas nunca com orgulho e nunca como categoria de compra. É o que
**mandaram** ela fazer, ou mais um item na lista do que já falhou.

🟢 **CONFIRMADO** — 2 vídeos, 2 canais distintos, com URL e data.

### 1.3 Evidência de rejeição/aceitação da palavra "papinha"

**Aqui a hipótese do briefing sofre. Procurei rejeição explícita e não encontrei em PT-BR.**

- Busca por `"não é papinha" OR "não gosta de papinha" idoso ... "parece comida de bebê"`
  devolveu **zero** conteúdo sobre idoso — só bebê e pet. ⚫ **NÃO MEDIDO** (busquei, não achei).
- Nos 271 comentários filtrados, DIGNIDADE somou **8 ocorrências** — a menor categoria, contra
  47 de DOR-FÍSICA, 68 de SONDA e 96 de CONDIÇÃO.
- Em fórum de cuidadores em inglês, cuidadoras discutem usar **comida de bebê literal** para o
  idoso **sem constrangimento aparente**: *"I've resorted to making sure to stock baby food,
  mainly the strained meat and fruit"* — AmyGrace,
  [AgingCare, 2013-09-01](https://www.agingcare.com/questions/mom-wont-eat-should-i-try-baby-food-161168.htm).

**O que existe de rejeição é de outra natureza — e é mais forte:**

1. **Rejeição da categoria pelo mercado, não da palavra pela persona.** Existe uma thread cujo
   título já É o problema: *"Does anyone know of pureed food for the elderly in the supermarkets?
   I only see pureed foods for babies"*
   ([AgingCare, 2018-06](https://www.agingcare.com/questions/does-anyone-know-of-pureed-food-for-the-elderly-in-the-supermarkets-i-only-see-pureed-foods-for-babi-440166.htm)).
   A autora compara os *"wonderful pureed meals"* do neto com o que existe para a mãe.
2. **Rejeição do purê pela indústria e pela academia, com "dignidade" no centro.**
   *"It's disheartening for my mom to eat bland blended food"* e *"And each time she choked, we
   panicked."* — Siwa Misir, cuidador, 60 anos.
   *"People with swallowing problems rely on purée but eating it every day would make anyone lose
   their appetite"* e *"We eat with our eyes."* — Dra. Verena Tan (Singapore Institute of
   Technology). Ambos em
   [BakeryAndSnacks, 2026-05-05](https://www.bakeryandsnacks.com/Article/2026/05/05/dignified-food-for-seniors-closing-gaps-in-an-ageing-world/).
3. **Rejeição da palavra "papinha" dentro do próprio nicho de bebê**, por autoridade culinária
   brasileira: Rita Lobo assina *"Comida de bebê não é papinha: é pê-efinho"*, argumentando
   *"A papa se refere à textura dos alimentos e em vez de misturar tudo, como se fazia
   antigamente, vamos servir separado, como num prato feito"*
   ([Panelinha, 2019-04-03](https://panelinha.com.br/blog/ritalobo/post/comida-de-bebe-nao-e-papinha-pe-efinho)).
   Se a palavra já é reducionista **para bebê**, para o idoso é pior.
4. **Um concorrente já vende contra a papinha**, literalmente: *"Esqueça as papas cinzentas e sem
   gosto"* + *"devolver a dignidade e o prazer à alimentação"*
   ([Hotmart, "Receitas pastosas para pessoas com Disfagia"](https://hotmart.com/pt-br/marketplace/produtos/receitas-pastosas-para-pessoas-com-disfagia/X105302809Q)).

🟢 **CONFIRMADO** para 1–4. 🔴 **HIPÓTESE** para *"a filha brasileira sente vergonha da palavra
papinha"* — **não achei evidência direta disso. É leitura, não medida.**

### 1.4 Veredito + etiqueta de confiança

**VEREDITO: a hipótese estava certa pelo motivo errado.**

"Papinha para Idosos" é passivo de conversão — mas **não** principalmente por ferida de dignidade.
É passivo por três razões medidas:

| Razão | Evidência | Etiqueta |
|---|---|---|
| **Colisão semântica total com bebê** | 24/24 produtos "papinha" da Hotmart são infantis; 9/10 resultados YouTube são bebê | 🟢 |
| **Volume de busca inexistente** | Google Trends: 0 pontos em 3m e 12m para "papinha para idoso" | 🟢 |
| **Nomeia a textura, que é exatamente o que todo mundo odeia** | "Esqueça as papas cinzentas"; *"eating it every day would make anyone lose their appetite"* | 🟢 |
| Ferida de dignidade **na filha brasileira** | 8/271 menções; zero rejeição explícita achada em PT-BR | 🔴 HIPÓTESE |

**E "marmita"?** Também não serve como *nome*: colide com fitness (100% dos produtos "marmita"
da Hotmart) e `marmita para idoso` também não tem volume. **Mas serve como FORMATO e como PROVA
DE MERCADO** — "marmita congelada" é sistema que o brasileiro já compra ("MFC - Marmita Fit
Congelada", 91 avaliações; "Curso de Marmitas Fit Congeladas", 51 avaliações), e o setor inteiro
de marmita congelada por assinatura no BR (Liv Up, Kük, Pronto Light, Nonna Fit, Dona Nenê,
Cumbuca Boa, Gym Chef) **não atende ninguém com textura adaptada**. 🟢

**Recomendação de nomenclatura**

- ❌ Não usar "papinha" no nome, domínio, título da página ou criativo de topo.
- ❌ Não usar "marmita para idoso" como nome — usar **"marmita" como mecanismo** ("a marmita da
  semana", "sistema de marmitas") dentro da página.
- ✅ **Entrar pelo sintoma**, que é como ela fala e busca: *"para quem engasga"*, *"quando a comida
  não desce"*, *"quem não consegue mastigar"*.
- ✅ **Ancorar no termo clínico que o médico entregou a ela**: `disfagia no idoso` é a query **em
  ascensão (+60%)**. Usar como termo-ponte ("também chamada de disfagia"), nunca como headline.

### 1.5 Se a hipótese caiu: por quê, com as evidências

Ela não caiu — **mudou de fundamento**. O briefing afirma: *"a ferida central desse nicho, dos
dois lados, é perda de dignidade"*. Não consegui confirmar isso do lado da **filha brasileira**.
O que medi nos 271 comentários filtrados:

| Categoria | Menções | % |
|---|---|---|
| CONDIÇÃO (AVC/Alzheimer/diabetes/Parkinson/câncer) | 96 | 35% |
| **SONDA** | **68** | **25%** |
| DOR-FÍSICA (engasgo/não desce/cospe) | 47 | 17% |
| BUSCA-AJUDA | 35 | 13% |
| FRUSTRAÇÃO | 30 | 11% |
| MEDO (emagrecimento/desnutrição) | 25 | 9% |
| TENTATIVA-FALHA | 14 | 5% |
| CULPA | 10 | 4% |
| **DIGNIDADE** | **8** | **3%** |

*(Um comentário pode entrar em mais de uma categoria; % sobre 271.)*

A filha brasileira que eu li **não está lutando por dignidade. Está lutando contra o medo de
matar a mãe engasgada e contra o relógio da sonda.**

Dignidade **é** argumento válido — mas é argumento de **elevação de oferta** (por que este produto
é melhor que o purê cinza), não de **entrada** (por que ela clica no anúncio).

---

## 2. BANCO DE VERBATIMS

**Método.** 16 vídeos do YouTube processados pela YouTube Data API v3 (1.843 comentários crus →
271 aprovados no filtro de vocabulário de dor → 34 selecionados por força de sinal), mais 3
comentários de blog brasileiro. Texto **copiado literalmente**, incluindo erros de digitação,
acentuação faltante e emoji — nada foi corrigido ou parafraseado. Cada linha tem URL de
permalink direto do comentário.

| # | Frase literal | Fonte (URL) | Data | Plataforma | Categoria emocional | Etiqueta |
|---|---|---|---|---|---|---|
| 1 | "Meu idoso tem 101 amos e não quer comer nada,só toma líquido e muito pouquinho" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgwzHGPBAO5pMwDdQ_B4AaABAg | 2026-08-09 | YouTube (comentário) | FRUSTRAÇÃO | 🟢 |
| 2 | "Gratidão Dr. O senhor é excelente, mas o meu pai resolveu não comer, pq ele está triste e não é fácil. Eu já fiz tudo, mas ele só aceita o que quer e na hora que ele quer 😢😢😢 é muito triste e dilacerante 😢" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgzKlsEAz_MvowetMgd4AaABAg | 2026-07-21 | YouTube (comentário) | CULPA | 🟢 |
| 3 | "A gente bate tudo no liquidificador e ele ficar juntando na boca e demora para engolir" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugy4tFOa6bGUf4UfHxF4AaABAg | 2026-07-04 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 4 | "Meu pai tosse muito com a comida inteira. Os próprios remédios já mandaram fazer papinha" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzT6a0gzaTm96SZeZ14AaABAg | 2026-06-25 | YouTube (comentário) | DIGNIDADE | 🟢 |
| 5 | "a minha mãe já não quer mais comer já a muito tempo só líquido até a batida ele está rejeitando mais eu obrigo dou água a toda hora ela já está assim mais eu estou oferecendo o alimento com um canudo eu já tentei com a mulher já o canudo foi melhor" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugy8FGmiUpXFYXzr72J4AaABAg | 2026-05-31 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 6 | "Boa tarde minha mãe não quer mas comer, come um pouquinho e e engasga ela já tem 89 anos, eu não sei o que fazer" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugzk1oH2mzMMKZ4a4I54AaABAg | 2026-05-10 | YouTube (comentário) | BUSCA-AJUDA | 🟢 |
| 7 | "Minha mãe não quer comer nada.não quer nem beber vitamina.achocolatado.danone.nada!Ela cospe tudo da boca.não engole.fala fraco.ficou surda.nem papinha.mingau.nem purê.nada!simplesmente ela não come mais..não engole nada de comida.ela tira a comida da boca..ja não sabemos mais o que fazer.ela tem 86 anos.esta acamada com oxigênio no nariz pois tem falta de ar.Ela não anda mais.faz tudo na frauda e é na cama dela que nós trocamos ela😭😓Estamos ferrados!" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugx5_Q05cnYVK0T7ptF4AaABAg | 2024-08-01 | YouTube (comentário) | DIGNIDADE | 🟢 |
| 8 | "Vídeo muito bom mas minha mamãe não atende a comandos. Teve AVC hemorrágico, parece que nos últimos dias está pior. Isto está atrapalhando em tudo. Tem se alimentado menos e água tá impossível de dar a ela. Segura na boca e não engole ou cospe. Choro o tempo todo. Dói meu coração. Na hora dos remédios é frustrante. Hj mesmo ela tá desidratada. Vim buscar algo que ajudasse. Mas e difícil. Sigo chorando. Perdendo a cada minuto minha fé." | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgyExokzqkmOrMIwF9l4AaABAg | 2020-12-14 | YouTube (comentário) | CULPA | 🟢 |
| 9 | "Minha mãe não tem o diagnóstico mas achamos que teve um AVC a um ano e se repetiu agora novamente, e ela não consegue engolir direito mais, engasga com água, com comida, estamos batendo e ela não quer comer. 5 colherzinhas no almoço, na janta e não quer mais se alimentar, eu não sei o que fazer eu estou assustada. E parece que só eu estou vendo a gravidade disso. 😭" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugy4olu_dUZL3_SncpN4AaABAg | 2025-03-05 | YouTube (comentário) | MEDO | 🟢 |
| 10 | "Boa noite eu a vera cuidadora estou com um paciente que não come e tudo que a oferto ele gospi eu não sei mas o que fazer já fiz de tudo mas infelizmente ele não come nem sopa e nem alimentação mais sólida ele tem demência" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzqE_buXzAnJ0hcpDl4AaABAg | 2021-03-30 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 11 | "Minha mãe não consegue comer Tudo Que Ela come tem que ser batido no liquidificador que que posso fazer que ela possa comer se ela tentar engasga trabalho depois Ela Só Toma líquido" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgwdN5ikq-cpSxiObN54AaABAg | 2024-04-21 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 12 | "O espessante prende ainda mais o intestino da minha avó, ela tem Alzheimer avançado, mas infelizmente sem o espessante ela se engasga muito, principalmente com liquidos, não consegue mais engolir alimentos inteiros, é horrível ." | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgxZClLQK1pa9rR7auB4AaABAg | 2020-09-17 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 13 | "Eu cuido de uma idosa com 96 anos, com diabetes a família optou por consumir as frutas em forma de suco e a refeição principal carne moída com vários legumes congela em potes e tira todos os dias um pouquinho acrescenta arroz integral e feijão. Mas a idosa não quer comer, joga da boca e a família que é o filho e mora brigam com ela forçam e eu fico numa situação complicada, pq ela tem náuseas. Na vdd estou quase desistindo do trabalho, tenho a impressão que eles não aceitam a debilidade dela, além de envolver atritos familiares" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgyKTbrsCY-a1w7BexJ4AaABAg | 2021-08-20 | YouTube (comentário) | FRUSTRAÇÃO | 🟢 |
| 14 | "gostaria de saber se posso congelar, porque gostaria de fazer no final de semana e levar pra casa da minha mae que mora em outra cidade e ela consumiria durante a semana" | https://www.youtube.com/watch?v=7IOEuIg1Ku4&lc=UgyGu3DgRyeNgh1tcN94AaABAg | 2021-09-15 | YouTube (comentário) | BUSCA-AJUDA | 🟢 |
| 15 | "Sou cuidadora, minha idosa come algumas colheradas e depois acumula a comida na boca e não engole. Estamos batendo a refeição no liquidificador e deixando um creme mais molinho e ela come melhor e o médico passou um completo alimentar." | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgzMHR_Cry8ISYDJ00t4AaABAg | 2023-10-24 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 16 | "Minha mãe tá com isso, é muito ruim, me sinto mal ver ela desse jeito, dá logo vontade de chorar." | https://www.youtube.com/watch?v=xEmEE2cI_Ho&lc=Ugxbl9dPnnzJyhWPF7B4AaABAg | 2020-06-16 | YouTube (comentário) | CULPA | 🟢 |
| 17 | "É tão triste ver minha mãe desse jeito. Ela era, era ñ, é tão forte, eu a amo muito. Mas sinto que ela já ñ vai muito longe. Eu cuido como se ela fosse um passarinho, mas passarinho tbm descança😔" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgxOc78HL5lsIXowlvt4AaABAg | 2022-01-25 | YouTube (comentário) | DIGNIDADE | 🟢 |
| 18 | "Bom dia dr me ajuda pelo amor de deus Meu pai ta com muita dificuldade pra se alimentar um pedido de socorro de uma filha apavorada o sus so pedi pra gente aguarda desespero total me de dicas de como posso ajuda o meu pai idoso de 72 anos" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgxqXYoULc7sUw4EnSV4AaABAg | 2023-08-09 | YouTube (comentário) | BUSCA-AJUDA | 🟢 |
| 19 | "suas palavras são muito bonitas mas no caso da minha idosa com Alzheimer ela literalmente cospe os alimentos q ela não quer mastigar fora q não existe mais quase alguma dentição" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzOm0zDWHXc6Y4Q2nB4AaABAg | 2021-08-24 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 20 | "Mais o idoso que não tem mais dentes? No caso minha mãe com demência emagreceu muito e a dentadura dela não fica mais presa. Como dar arroz e feijão?" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=Ugwq1dOjVXMivvTQDe14AaABAg | 2020-11-11 | YouTube (comentário) | MEDO | 🟢 |
| 21 | "A fono da minha mãe indicou comidas mais pastosas e molhadas, para que ela não engasgar.... Não concordei mas sou voto vencido nesse quesito, acho que ela vai esquecer mais rápido como mastigar e engolir 😔" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgyWvUz7l4O6eu1mTcB4AaABAg | 2023-05-02 | YouTube (comentário) | DIGNIDADE | 🟢 |
| 22 | "Minha mae tem 83 anos mas ja nao consegue mastigar mais nao tem dente tem que bater o almoco no liquidificador e a noite toma sopa" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=Ugx0d6W4aw0Ex279qXF4AaABAg | 2024-01-08 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 23 | "Meu pai já não consegui mastigar direito se afoga o neurologista marcou moer a alimentação no liquidificador mas agora tá difícil de descer a comida o que vc recomendaria" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgyA8UvyQSujjI4cyjd4AaABAg | 2025-03-10 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 24 | "Sou cuidadora. A semhora que eu cuido. Esta muito dificil de alimentar ela pois ela nao abre a boca pra poder comer. Ela gospe a comida. Quando vc consegue colocar a colher na boca ela resolver falar e gospe a comida toda na gente..... Doutor me ajuda por favor." | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgznBUCC81d381H7Qtl4AaABAg | 2023-12-20 | YouTube (comentário) | FRUSTRAÇÃO | 🟢 |
| 25 | "Oi doutora eu espero muito que vc né responda, minha avó está muito fraquinha de cama porque não quer mais comer de jeito nenhum...quando a gente coloca na boca dela ela joga fora, e fica cada vez mais fraca... O que posso fazer?" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzPsAQSa5d53Is_EiZ4AaABAg | 2021-03-28 | YouTube (comentário) | MEDO | 🟢 |
| 26 | "Minha mãe quer a comida batida no liquidificador. Ela tem 70 anos, c parkison e depressão... Não quer comer nem carne moída, porém come pão de queijo rs" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgyW2pDODK47qJ0B4CJ4AaABAg | 2021-12-28 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 27 | "Dr.me ajude por favor.Minha mãe tem 84 anos não quer comer comida só coisas doces.E uma luta pra ela comer algo salgado.O que posso fazer pra.dar pra ela?Estou muito preocupada." | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=Ugw0DiPNr6lGCv23alV4AaABAg | 2024-07-06 | YouTube (comentário) | FRUSTRAÇÃO | 🟢 |
| 28 | "Meu sogro está com dificuldade pra engolir,antes ele comia de tudo,estou com dificuldade pra montar um cardápio pra ele,por exemplo a noite e pela manhã,estou dando legumes todo dia passado no liquidificador,mas sei quê ele já tá abusando" | https://www.youtube.com/watch?v=xEmEE2cI_Ho&lc=UgzV9p4LSjTDW8U-qF14AaABAg | 2024-02-05 | YouTube (comentário) | BUSCA-AJUDA | 🟢 |
| 29 | "E dificil aliemntar minha mãe. Ela nao tem dentes, so come comida pastosa, esta desnutridas, tem saciedade precoce, não conseguimos medicos pelo Sus, não temoa dinheiro para pagar um medico e ela ainda ta com uma eacaras ate o osso devido a internação pessima em um hospital" | https://www.youtube.com/watch?v=xEmEE2cI_Ho&lc=UgxltY0eWeGNsu_0ETJ4AaABAg | 2021-09-29 | YouTube (comentário) | MEDO | 🟢 |
| 30 | "É exatamente assim que cuido da minha mãe. Bato todos os alimentos dela, outros passo no amassador, e os líquidos, uso espessante, que já vem com colher medidora. Pra ele não empelotar quando coloca no líquido, é só ir colocando aos poucos com uma mão e com a outra ir mechendo o líquido sem parar e vai engrossando rapidamente. Com esse espessante, diminuiu mais de 90% os engasgos." | https://www.youtube.com/watch?v=xEmEE2cI_Ho&lc=UgyE-T-hCE57NiiHDVh4AaABAg | 2021-03-19 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 31 | "Estou com esse trabalho com a mamãe. Ela tem 95 anos e acamada. Agora está fazendo refeições pastosa, mas ultimamente tem engasgado muito. Estou usando o espessante,e fazendo aspiração. O que fazer?" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgwqR2ClGRxGyirM2Th4AaABAg | 2024-09-09 | YouTube (comentário) | DOR-FÍSICA | 🟢 |
| 32 | "existe alguma coisa que ajuda a mastigar o alimento? por exemplo tem uma pessoa não pode mastigar existe algum aparelho ou produto que faz essa função? não vale liquidificador... 🤷" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgzfhiJopWrpCey-N3N4AaABAg | 2023-05-06 | YouTube (comentário) | TENTATIVA-FALHA | 🟢 |
| 33 | "Não estou conseguindo fazer minha irmã comer ,nem pastoso tosse e volta caída boca ,tá fazendo sessão de fono mais tô vendo que vai para sonda emagreceu muito esses dias parece que esqueceu como engole ela é Douw e está estado degenerativo" | https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgxIPuGUMpv8gqV_lNN4AaABAg | 2023-01-25 | YouTube (comentário) | MEDO | 🟢 |
| 34 | "Tenho uma mae com 95anos, ela não quer comer, esta muito magrinha, para ela comer, batemos a comida, colocamos a comida por ciringa" | https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgwSZkBV3ftuO-P11vx4AaABAg | 2023-12-27 | YouTube (comentário) | MEDO | 🟢 |
| 35 | "Minha mãe de 83 anos tem muita dificuldade de se alimentar. Foi diagnosticado disfagia. Foi em gastro e é acompanhada por nutricionista e fono. Uma dúvida lendo a materia e a recomendação de não comer comida seca devendo optar por coisas pastosas. Para minha mãe é justamente ao contrario. Pra ela pão torrado é melhor que não torrado." | https://acvida.com.br/saude/disfagia-em-idosos/ | 2023-05-27 | Blog (comentário) | TENTATIVA-FALHA | 🟢 |
| 36 | "Minha mãe tem 79 anos e tb tem sintomas muito parecidos com de sua mãe, pra ela é melhor pão torrado, e o purê de batatas ela sente dificuldade de engolir. Mas o problema maior são os líquidos, ela só toma com espessante, mas mesmo assim engasga com uma frequência grande." | https://acvida.com.br/saude/disfagia-em-idosos/ | 2023-08-10 | Blog (comentário) | DOR-FÍSICA | 🟢 |
| 37 | "O que chama a atenção nestes dois casos relatados é que o alimento 'duro' ao passar pela orofaringe em direção ao esôfago cause uma maior sensibilidade na região e por seguinte, ativa os reflexos da deglutição." | https://acvida.com.br/saude/disfagia-em-idosos/ | 2024-12-02 | Blog (comentário) | TENTATIVA-FALHA | 🟢 |

**Composição:** 37 verbatims, **todos em português** (meta do briefing: mínimo 15 em PT).
Recência: 6 dos últimos 4 meses (2026-05 a 2026-08), atendendo RQ-06.

### 2.1 Verbatims internacionais — contexto, NÃO copy

Estes não vão para a copy (idioma e cultura diferentes), mas sustentam a Seção 1.3. Mantidos
no original; tradução marcada `[traduzido]` quando usada no corpo do relatório.

| # | Frase literal (EN) | Fonte | Data | Quem falou | Uso |
|---|---|---|---|---|---|
| i1 | "It's disheartening for my mom to eat bland blended food" | [BakeryAndSnacks](https://www.bakeryandsnacks.com/Article/2026/05/05/dignified-food-for-seniors-closing-gaps-in-an-ageing-world/) | 2026-05-05 | Siwa Misir, cuidador (60) | Prova de que o purê diário é ferida — DIGNIDADE |
| i2 | "And each time she choked, we panicked." | mesma fonte | 2026-05-05 | Siwa Misir | Prova de que engasgo é o medo nº 1 |
| i3 | "People with swallowing problems rely on purée but eating it every day would make anyone lose their appetite" / "We eat with our eyes." | mesma fonte | 2026-05-05 | Dra. Verena Tan (Singapore Inst. of Technology) | Autoridade acadêmica contra o purê cinza |
| i4 | "Does anyone know of pureed food for the elderly in the supermarkets? I only see pureed foods for babies." | [AgingCare](https://www.agingcare.com/questions/does-anyone-know-of-pureed-food-for-the-elderly-in-the-supermarkets-i-only-see-pureed-foods-for-babi-440166.htm) | 2018-06 | demstress, cuidadora | **A colisão semântica papinha↔bebê, dita pela própria persona** |
| i5 | "I've resorted to making sure to stock baby food, mainly the strained meat and fruit" | [AgingCare](https://www.agingcare.com/questions/mom-wont-eat-should-i-try-baby-food-161168.htm) | 2013-09-01 | AmyGrace | **Contraprova**: cuidadora usa comida de bebê sem constrangimento |

⚠️ i4 e i5 estão fora da janela de 24 meses (RQ-01). Entram **só** como evidência estrutural
de nomenclatura, com data explícita, nunca como sinal de demanda atual.

### 2.2 As 10 falas mais fortes — e por que cada uma é forte para copy

**1.** *"A gente bate tudo no liquidificador e ele ficar juntando na boca e demora para engolir"*
(#3, 2026-07-04)
> **A fala mais valiosa do banco.** Descreve, em 17 palavras, o fracasso do que ela já faz. Ela
> já bateu tudo — e não resolveu. Isso mata a objeção "eu já sei fazer isso" **antes** dela
> aparecer, e abre espaço para o mecanismo. Vira headline quase sem edição.

**2.** *"gostaria de saber se posso congelar, porque gostaria de fazer no final de semana e levar
pra casa da minha mae que mora em outra cidade e ela consumiria durante a semana"* (#14, 2021-09-15)
> **Ela descreveu o produto sozinha.** Lote no fim de semana + congelar + semana inteira. É o
> mecanismo do briefing, palavra por palavra, saindo da boca da persona. E **ninguém respondeu
> ela**. Isso é o gap e a prova de conceito no mesmo comentário.

**3.** *"Eu já fiz tudo, mas ele só aceita o que quer e na hora que ele quer 😢😢😢 é muito triste
e dilacerante"* (#2, 2026-07-21)
> "Dilacerante" é uma palavra que ninguém escreve à toa. Carga emocional máxima com **zero**
> agitação de culpa — ela se descreve derrotada, não errada. É exatamente o tom onde ALÍVIO E
> PERMISSÃO funciona: acolher o "já fiz tudo", não repetir para ela que está falhando.

**4.** *"Meu pai tosse muito com a comida inteira. Os próprios remédios já mandaram fazer papinha"*
(#4, 2026-06-25)
> Prova de que "papinha" **não é escolha dela — é prescrição**. Vira o pivô de posicionamento:
> *"Mandaram você fazer papinha. Ninguém te ensinou a fazer."* Legitima o produto sem atacar o
> médico e sem usar a palavra como nome.

**5.** *"eu não sei o que fazer eu estou assustada. E parece que só eu estou vendo a gravidade
disso."* (#9, 2025-03-05)
> **Solidão do cuidador**, tema que o briefing não previu. Ela não está só sem informação — está
> sozinha na família. Bloco de copy inteiro sai daqui: "você é a única que percebeu."

**6.** *"Estou com esse trabalho com a mamãe. Ela tem 95 anos e acamada. Agora está fazendo
refeições pastosa, mas ultimamente tem engasgado muito."* (#31, 2024-09-09)
> **Destrói a premissa ingênua "pastoso = seguro".** Ela já está na dieta pastosa e o engasgo
> continua. Justifica o eixo dos 3 níveis de consistência como mecanismo real, não enfeite.

**7.** *"existe alguma coisa que ajuda a mastigar o alimento? ... não vale liquidificador... 🤷"*
(#32, 2023-05-06)
> Rejeição explícita do liquidificador como solução — e ela nem sabe o que pedir no lugar.
> Consciência de problema pura, buscando mecanismo. Público-alvo perfeito de topo de funil.

**8.** *"Minha mãe não quer comer nada... nem papinha.mingau.nem purê.nada!"* (#7, 2024-08-01)
> "Papinha" listada junto de "mingau" e "purê" como **coisas que já falharam**. Confirma que a
> palavra pertence à categoria da derrota, não à da solução.

**9.** *"O espessante prende ainda mais o intestino da minha avó... mas infelizmente sem o
espessante ela se engasga muito"* (#12, 2020-09-17)
> **O trade-off que ninguém resolve**: a solução de um problema (engasgo) causa o outro
> (intestino preso). Valida o módulo "intestino preso" do briefing com mecanismo causal claro,
> e é gancho de criativo pronto — "o remédio do engasgo está prendendo o intestino dela".

**10.** *"A fono da minha mãe indicou comidas mais pastosas e molhadas... Não concordei mas sou
voto vencido nesse quesito, acho que ela vai esquecer mais rápido como mastigar e engolir 😔"*
(#21, 2023-05-02)
> A filha **discorda da prescrição** e não tem argumento nem autoridade para sustentar. Existe
> um público que quer o oposto do purê — quer preservar a mastigação. Isso é uma oferta inteira
> escondida (ver Seção 8).

---

## 3. MAPA DE CONCORRÊNCIA

### 3.1 Tabela de ofertas encontradas

**A. Concorrentes diretos — infoproduto BR, dor de mastigação/deglutição** (Hotmart, varredura
por navegador em 2026-08-19)

| Concorrente | URL | Promessa (literal) | Formato | Preço | Nomenclatura | Ataca condição? | Autoridade | Avaliação |
|---|---|---|---|---|---|---|---|---|
| **Receitas pastosas para pessoas com Disfagia** — Gabriel Jesus Bussines | [link](https://hotmart.com/pt-br/marketplace/produtos/receitas-pastosas-para-pessoas-com-disfagia/X105302809Q) | *"Nosso guia de receitas foi criado para devolver a dignidade e o prazer à alimentação. Esqueça as papas cinzentas e sem gosto."* | eBook | R$ 97,00 | "disfagia" + "pastosas"; ataca "papas" | ❌ genérico (mas vende **produtos separados** para diabetes e hipertensão) | ❌ nenhuma — perfil se descreve como *"Empreendedor Digital e Estrategista de Vendas especializado na curadoria de infoprodutos"* | **0 avaliações** |
| **Guia Prático de Nutrição e Alimentação do Idoso** — "Felipe" | [link](https://hotmart.com/pt-br/marketplace/produtos/guia-pratico-de-nutricao-e-alimentacao-do-idoso/J106326566F) | *"fazer quem a gente ama comer bem e se hidratar pode se tornar uma batalha diária"* · bullets: *"O fim da 'Anorexia do Envelhecimento'"*, *"Mastigação e Engasgos (Disfagia)"* | eBook | R$ 24,90 | "alimentação do idoso"; disfagia entre parênteses | 🟡 parcial — disfagia é **1 de 5 bullets** | ❌ só primeiro nome | **0 avaliações** |
| **Receitas para disfagia** — Bruna Aparecida Fonseca | [link](https://hotmart.com/pt-br/marketplace/produtos/receitas-para-disfagia/U81301937B) | *"Receitas elabororadas especificamente para pessoas com disfagia, 100% saudável e nutritivas,texturas ideias ,dicas de armazenamento"* (erros no original) | eBook | R$ 49,50 | "disfagia" | ❌ genérico | ❌ "3 Ano Hotmarter" | **0 avaliações** |
| **Receitas para pessoas com disfagia** — Bruna Aparecida Fonseca | [link](https://hotmart.com/pt-br/marketplace/produtos/receitas-para-pessoas-com-disfagia/D81306316P) | duplicata quase idêntica da anterior | eBook | R$ 49,50 | "disfagia" | ❌ | ❌ | **0 avaliações** |
| **Disfagia com sabor** — Melissa Côrtes da Rosa | [busca Hotmart `q=disfagia`](https://hotmart.com/pt-br/marketplace/produtos?q=disfagia) | não exposta na listagem | curso | R$ 497,00 | "disfagia" | ❌ | ⚫ não verificado | **0 avaliações** |
| **Engasgo (Disfagia)** — Margherita de Cassia Mizan | [busca Hotmart `q=disfagia`](https://hotmart.com/pt-br/marketplace/produtos?q=disfagia) | não exposta na listagem | curso | R$ 70,00 | **"Engasgo"** (leigo) + disfagia | ❌ | ⚫ não verificado | **0 avaliações** |
| **Como cuidar da alimentação do idoso?** — Kamylla Souza de Avelar | [busca Hotmart `q=alimentação idoso`](https://hotmart.com/pt-br/marketplace/produtos?q=alimenta%C3%A7%C3%A3o%20idoso) | não exposta na listagem | eBook | R$ 14,90 | "alimentação do idoso" | ❌ | ⚫ | **0 avaliações** |
| **Receitas que São um Sucesso para Dietas Líquidas e Pastosa** — Nutri Aline Amaral | [busca Hotmart `q=dieta pastosa`](https://hotmart.com/pt-br/marketplace/produtos?q=dieta%20pastosa) | não exposta | eBook | R$ 19,00 | "líquida e pastosa" | ❌ | 🟢 assina como "Nutri" | **5.0 (3)** — a única com nota |

**B. Concorrentes de formato — "dieta pastosa" pós-bariátrica** (mesmo produto, outra persona)

| Concorrente | Preço | Nomenclatura | Observação |
|---|---|---|---|
| 5 receitas de sopas para dieta pastosa pós Bariátrica — Litiane Bruno | R$ 7,99 | "dieta pastosa pós Bariátrica" | Ticket de entrada agressivo |
| Receitas de vitaminas, purês e cremes: dieta pastosa pós-bariátrica — Ana Paula Mendonça | R$ 49,90 | idem | |
| Receitas fase Líquida completa e Pastosa, Cirurgia Bariátrica — Priscila Stephane O. Carvalho | R$ 57,00 | idem | 5.0 (3) |
| Mentoria Cozinha Pastosa — Adriane Lima de Pádua | R$ 9.000,00 | "Cozinha Pastosa" | Prova de que o topo do funil desta dor sustenta high ticket |

Todos em [`q=dieta pastosa`](https://hotmart.com/pt-br/marketplace/produtos?q=dieta%20pastosa).

**C. Livro / editorial**

| Item | URL | Preço | Autoridade | Avaliação |
|---|---|---|---|---|
| **Manual de Receitas para Disfágicos** — Suely Prieto de Barros, Flávia Munhoz Manzano, Luciano Bruno de Carvalho Silva (**Centrinho-USP**), 76 preparações, lançado 2010-11-19 | [USP Bauru](https://www.bauru.usp.br/?p=531) | pago (aquisição por e-mail institucional) | 🟢 **alta — USP/HRAC** | ⚫ |
| Amazon.com.br, busca `receitas para idosos dificuldade de mastigar` (Livros) | [busca](https://www.amazon.com.br/s?k=receitas+idosos+disfagia+dificuldade+mastigar&i=stripbooks) | — | — | **1 resultado no total** |
| Amazon.com.br, busca `alimentação para idosos receitas` (Livros) | [busca](https://www.amazon.com.br/s?k=alimenta%C3%A7%C3%A3o+para+idosos+receitas&i=stripbooks) | 93 resultados, maioria R$0,00 (KU) ou traduções automáticas ("Livro de receitas Crockpot para idosos", R$91,37) | — | quase todos **0 ou 1 avaliação**. Exceção: *"O melhor alimento para a melhor idade"*, R$7,26, **4,5 (503)** — mas é nutrição geral, não textura |

**D. Concorrentes de formato físico — marmita congelada por assinatura (BR)**

Liv Up, Kük, Pronto Light, Nonna Fit, Dona Nenê, Cumbuca Boa, Gym Chef, Damádalê. Duas buscas
dedicadas não encontraram **nenhuma** que ofereça textura adaptada / dieta pastosa para idoso.
🟢 **CONFIRMADO** — 2 buscas independentes.

### 3.2 Os concorrentes usam especificidade na copy? ← fecha pendência do Filtro 1

**Resposta: não. E os poucos que usam, usam mal.**

| Nível de especificidade | Quem faz | Resultado observável |
|---|---|---|
| **Nomeia a persona** (a filha cuidadora) | Apenas o "Guia Prático" (*"fazer quem a gente ama comer bem"*, *"Proteja o corpo e a mente de quem sempre cuidou de você"*) | 0 avaliações — mas é a melhor copy do grupo |
| **Nomeia a emoção** | Apenas "Receitas pastosas..." (*"pode transformar esse momento em medo e monotonia"*, *"Ver um familiar recusar a comida... é doloroso"*) | 0 avaliações |
| **Nomeia a condição** (diabetes/pressão/intestino) | **Nenhum** dos 8 diretos. O produtor de "Receitas pastosas" tem produtos **separados** para diabetes e para hipertensão — nunca combinados com a textura | — |
| **Nomeia o momento de alta hospitalar** | **Nenhum** | — |
| **Nomeia o mecanismo** (lote/congelamento/semana) | **Nenhum** | — |

**Conclusão para o Filtro 1:** neste nicho **não existe concorrente escalado** para comparar.
Os que existem são cauda longa sem tração (zero avaliação em 7 de 8). A especificidade que
funciona no mercado **adjacente** — pós-bariátrica — é de **momento clínico** ("fase líquida",
"fase pastosa", "pós-operatório"), não de condição crônica. Isso é replicável aqui: a persona
secundária do briefing (alta hospitalar com prescrição de dieta pastosa) é **exatamente o
equivalente estrutural** do "pós-bariátrica" — e está **vazio**. 🟢

### 3.3 Buracos evidentes na oferta atual do mercado

1. **Ninguém tem autoridade assinada.** De 8 ofertas diretas, 1 se identifica como nutricionista.
   Nenhuma cita fonoaudiólogo. Nenhuma cita CRN/CRFa. Num nicho onde a persona tem **medo de
   matar a mãe**, isso é um buraco de conversão gigante.
2. **Ninguém resolve o problema de rotina** — só entrega receita solta. Nenhuma menciona
   planejamento semanal, lote, congelamento ou "o que fazer na sexta-feira".
3. **Ninguém ataca as comorbidades junto com a textura.** O mercado trata "pastoso" e "diabético"
   como produtos separados, quando a persona tem os dois na mesma pessoa (52–62% dos idosos com
   2+ crônicas, conforme briefing).
4. **Ninguém cobre o momento de maior intenção** (alta hospitalar com prescrição).
5. **Ninguém fala a língua dela.** 7 de 8 usam "disfagia" no título — palavra que ela só conhece
   porque o médico falou, e que a Hotmart devolve cheia de curso para fonoaudiólogo.
6. **O concorrente mais bem-posicionado é um revendedor genérico.** Quem escreveu a melhor copy
   de dignidade ("Esqueça as papas cinzentas") vende também skincare, higiene feminina e fitness.
   É PLR, não produto. Facilmente superável.
7. **A alternativa gratuita/institucional é forte mas invisível.** O manual do Centrinho-USP tem
   76 receitas e autoridade real — e é de **2010**, com distribuição por e-mail. Não compete em
   tráfego pago, mas é a prova de que o conteúdo clínico existe e pode ser validado.

### 3.4 Existe alguém com o ângulo de "marmita/lote/congelamento"? ← RQ-07

**Não. E o teste foi feito em quatro superfícies:**

| Superfície | Busca | Resultado |
|---|---|---|
| Hotmart | `q=marmita` | 20+ produtos, **100% fitness**. Zero para idoso |
| Hotmart | `q=disfagia`, `q=dieta pastosa`, `q=alimentação idoso` | Nenhum menciona lote, semana ou congelamento na promessa. O mais próximo é *"dicas de armazenamento"* (Bruna Fonseca) |
| Google | `"marmita" congelada para idoso delivery "dieta pastosa"` e `"comida para idoso" congelada marmita "não mastiga"` | Toda a indústria de marmita congelada BR aparece — **nenhuma com textura adaptada** |
| Google | `"idoso" "não mastiga" ebook receitas página de vendas "R$"` | **Zero páginas de vendas dedicadas.** Só conteúdo de blog (Tua Saúde, Fresubin, Danone Nutricia, Nestlé, casas de repouso) |
| YouTube | `"papinha" idoso alimentação congelar marmita semana receita` | 9/10 resultados são **bebê**. Zero conteúdo de lote para idoso |

🟢 **RQ-07 ATENDIDO** — o ângulo "cozinha uma vez, monta a semana, componentes congelados
separados" **não tem oferta direta** em nenhuma das superfícies testadas.

⚠️ **Ressalva honesta:** o ângulo *"devolver a dignidade / esqueça as papas cinzentas"* **já
existe** (Gabriel Jesus Bussines, R$97). Não é virgem. O que é virgem é o **mecanismo de lote e
congelamento** — e é nele que o RQ-07 se sustenta, não na dignidade.

⚫ **Biblioteca de Anúncios da Meta: NÃO CONCLUÍDA.** A varredura de anúncios ativos ficou de
fora do ciclo (ver Seção 10). Isso significa que o RQ-07 está atendido nas **5 superfícies
orgânicas e de marketplace**, mas **não** foi verificado contra **anúncios pagos rodando agora**.
É a lacuna que eu fecharia primeiro — e é o mesmo teste que resolve a dúvida da Seção 9.4.

---

## 4. MAPA DE TERMOS E VOLUME

### 4.1 Matriz dos 3 registros com volume

Volume = Google Trends BR, coletado 2026-08-19. Índice relativo 0–100 (100 = pico da janela),
**não** volume absoluto. "sem dado" = abaixo do limiar de captura do Trends.

| Registro | Termo | Pico 12m | Média 12m | Direção 3m | Queries relacionadas / observação |
|---|---|---|---|---|---|
| **Leigo** | "engasga" / "não desce" / "cospe" | ⚫ não medido isolado | — | — | Domina a fala (76/573 comentários = 13,3%) mas não é termo de busca isolado |
| **Leigo** | `comida para idoso que nao mastiga` | **sem dado** | 0 | sem dado | Zero em todas as 3 janelas |
| **Clínico** | `disfagia` | 100 | **70** | estável (−7%) | **18 queries top**. Em ascensão: **`disfagia no idoso` +60%**, `disfagia sideropenica` +50%. Top: `disfagia o que é`=100, `disfagia cid`=87, `disfagia sintomas`=26 |
| **Clínico** | `dieta pastosa` | 100 | **70** | **alta +241%** | Top: **`dieta pastosa bariátrica`=100**, `dieta pastosa receitas`=29, `dieta pastosa pós bariátrica`=27, `dieta pastosa hospitalar`=24 |
| **Clínico** | `espessante alimentar` | 100 | **58** | **alta +75%** | Top: `espessante alimentar nestle`=100 (**+70% em ascensão**) |
| **Comercial** | `papinha para idoso` | **sem dado** | 0 | sem dado | Zero em 3m e 12m. Só ruído histórico |
| **Comercial** | `marmita para idoso` | 100 (1 pico isolado) | **2** | sem dado | 53 pontos em 12m, alta +588% — mas base ínfima |

🟢 **CONFIRMADO** — coleta direta, 3 janelas, arquivo `google_trends.json` (`generatedAt`
2026-08-19T20:42:44Z, geo BR).

### 4.2 Qual registro domina a busca vs qual domina a fala

**Divergência total. Este é o achado operacional da seção.**

| | Registro dominante | Evidência |
|---|---|---|
| **Na BUSCA** | 🥇 **Clínico** | `disfagia` (média 70) e `dieta pastosa` (média 70) são os únicos com volume real. Comercial é zero |
| **Na FALA** | 🥇 **Leigo** | 76/573 comentários (13,3%) usam engasgo/não desce/cospe/não mastiga. "Disfagia" aparece quase sempre citando o médico |
| **No MARKETPLACE** | 🥇 **Clínico** | 7 de 8 concorrentes diretos usam "disfagia" no título |

**Consequência para a operação:**

- **Criativo e headline → registro LEIGO.** É onde ela se reconhece. "Ela engasga com tudo",
  "a comida não desce", "o prato volta cheio".
- **SEO, nome de arquivo, seção de FAQ e termo-ponte → registro CLÍNICO.** É onde ela procura
  depois que o médico falou. `disfagia no idoso` está **em ascensão (+60%)** — é o termo de
  ponte mais valioso do mapa.
- **Registro COMERCIAL → não existe.** Não há categoria de produto estabelecida. Isso é
  oportunidade (ninguém ocupou) e risco (você vai ter que criar a categoria, não capturar
  demanda pronta).
- ⚠️ **`dieta pastosa` é uma armadilha.** Tem volume real e subindo +241% em 3 meses — mas a
  query nº 1 associada é **bariátrica**. Anunciar nesse termo compra tráfego de pós-operatório
  de cirurgia, não de filha de idoso.

---

## 5. VALIDAÇÃO DE TENDÊNCIA

### 5.1 Google Trends — termos, direção, janela, dados

Coleta: endpoints internos do Google Trends, geo BR, 3 janelas por termo, 2026-08-19T20:42Z.

| Termo | 3 meses (`today 3-m`) | 12 meses (`today 12-m`) | 2004→hoje (`all`) | Status |
|---|---|---|---|---|
| `disfagia` | 93 pontos, média 59, pico 100 — **estável (−7%)** | 53 pontos, média 70 — **estável (−10%)** | 272 pontos, média 43 — **alta (+34%)** | ok |
| `dieta pastosa` | 93 pontos, média 9 — **alta (+241%)** | 53 pontos, média 70 — estável (−12%) | 272 pontos, média 14 — **alta (+288%)** | ok |
| `espessante alimentar` | 93 pontos, média 6 — **alta (+75%)** | 53 pontos, média 58 — estável (+11%) | 272 pontos, média 35 — **alta (+20.497%)** | ok |
| `marmita para idoso` | 0 pontos — indefinido | 53 pontos, média 2 — alta (+588%) | 272 pontos, média 0 — alta (+111%) | parcial (falhou 3m) |
| `papinha para idoso` | 0 pontos — indefinido | **0 pontos — indefinido** | 272 pontos, média 3 — alta (+418%) | parcial (falhou 3m e 12m) |
| `comida para idoso que nao mastiga` | 0 pontos | 0 pontos | 0 pontos | parcial (falhou as 3) |

**Distribuição regional** (`disfagia`, 12m): Tocantins 100 · Rondônia 95 · Paraíba 92 · Sergipe 88
· Rio Grande do Norte 83. **Norte e Nordeste lideram** — não é mercado de capital do Sudeste.
Para `espessante alimentar`: Rio Grande do Sul 100 · Alagoas 100 · Sergipe 92 · Ceará 76.

### 5.2 Camada de fallback — usada para os 3 termos long-tail

Os termos comerciais retornaram vazio. Conforme Bloco 3 do briefing, **vazio no Trends ≠ queda**.
Validei por três indicadores independentes:

**(a) Volume social acumulado e atividade recente (RQ-06)**
- 1.843 comentários crus em 16 vídeos; 573 comentários únicos nos vídeos do nicho.
- Comentários novos e com dor explícita em: **2026-08-09**, 2026-08-04, 2026-07-29, 2026-07-26,
  **2026-07-21**, 2026-07-18, 2026-07-12, **2026-07-04 (dois)**, 2026-06-25, 2026-06-01.
- 🟢 **Sinal contínuo nos últimos 10 dias.** RQ-06 atendido com folga.

**(b) Macro-tendência do mercado-pai**
- `disfagia` em alta de +34% no histórico completo e **estável em patamar alto** (média 70) nas
  janelas curtas — comportamento de termo **maduro**, não de moda.
- `espessante alimentar` em **+20.497%** no histórico e **+75% nos últimos 3 meses**: a categoria
  de produto de consumo para essa dor está em expansão ativa.
- **`disfagia no idoso` é query em ascensão (+60%)** — o recorte etário está crescendo *dentro*
  de um termo maduro. Este é o melhor sinal de tendência do relatório inteiro.

**(c) Dados de prevalência publicados** — já levantados na Fase 1 do briefing; não refiz.

### 5.3 Veredito

🟢 **TENDÊNCIA VALIDADA — mas por caminho clínico, não comercial.**

- A dor **existe, é grande e é crescente** no recorte de idoso (`disfagia no idoso` +60%).
- O mercado de **solução comprada** está em expansão (`espessante alimentar` +75% em 3m).
- A **categoria de infoproduto não existe** — nenhum termo comercial tem volume.

Tradução operacional: **não há demanda de busca para capturar. Há demanda de dor para
interromper.** Isso significa que o canal primário tem que ser **tráfego pago por interrupção
(Meta), não busca**. E é coerente com a estratégia já decidida no briefing (segmentação pelo
criativo, página única).

---

## 6. MAPA DE GAP

### 6.1 Perguntas recorrentes sem boa resposta — ranqueadas por frequência

Base: 573 comentários únicos dos 16 vídeos do nicho. "Sem boa resposta" = não encontrei produto
nem conteúdo que resolva, na varredura das Seções 3 e 5.

| # | Pergunta que ela faz | Freq. medida | Existe resposta boa? |
|---|---|---|---|
| 1 | **"Ela engasga mesmo com a comida batida — e agora?"** | 76/573 (13,3%) mencionam engasgo/mastigação | ❌ Todo o conteúdo para em "bata no liquidificador". Ela **já bateu**. Ver verbatims #3, #31 |
| 2 | **"Como eu evito a sonda?" / "Ela vai pra sonda?"** | 76/573 (13,3%) | ❌ Só conteúdo sobre **como usar** a sonda, nunca sobre **adiar** a sonda |
| 3 | **"Ela não quer comer — como faço ela comer?"** | 30 comentários FRUSTRAÇÃO no filtro de dor | 🟡 Muito conteúdo genérico ("não force", "faça bonito"), nenhum sistema |
| 4 | **"O que eu dou pra ela? Monta o cardápio pra mim"** | 35 comentários BUSCA-AJUDA | ❌ **Nenhum concorrente entrega cardápio semanal montado** |
| 5 | **"Posso congelar? Posso fazer no fim de semana pra semana toda?"** | ≥1 explícito, sem nenhuma resposta | ❌ **Zero.** Ver verbatim #14 — a pergunta ficou sem resposta desde 2021 |
| 6 | **"Ela tá emagrecendo — como reverto?"** | 23/573 (4,0%) | 🟡 Resposta padrão é "compre suplemento", que ela muitas vezes não pode pagar (verbatim #29) |
| 7 | **"O espessante prende o intestino dela"** | 2/573 | ❌ **Zero.** Trade-off real, sem nenhuma solução publicada |
| 8 | **"Ela não tem dente / a dentadura não fica presa. Como dar arroz e feijão?"** | recorrente | ❌ Nenhum material trata **prótese mal adaptada** como variável |

### 6.2 Onde o mercado atual falha

1. **Para no diagnóstico.** O conteúdo explica o que é disfagia; não ensina o que cozinhar
   na terça-feira.
2. **Assume que "bater" resolve.** A persona já bate tudo — e continua engasgando. O mercado
   inteiro entrega a solução que ela já esgotou.
3. **Vende para o profissional, não para a família.** Na Hotmart, `disfagia` devolve mentoria de
   R$999,90 para fonoaudiólogo. A filha não é o cliente de ninguém.
4. **Ignora o custo.** Verbatim #29: *"não conseguimos medicos pelo Sus, não temoa dinheiro para
   pagar um medico"*. Suplemento industrializado (Nutren/Fresubin) é a resposta padrão e é cara.
   Um sistema de comida caseira é literalmente a alternativa econômica — e ninguém posiciona assim.
5. **Ignora a rotina.** Ninguém trata o problema como problema de **logística de cozinha**, que é
   o que ele é para quem trabalha fora.
6. **Ignora a solidão.** Verbatim #9: *"parece que só eu estou vendo a gravidade disso"*.

### 6.3 Gaps classificados por tipo (RQ-04)

| Gap | Tipo | Justificativa |
|---|---|---|
| Sistema de lote/congelamento para textura adaptada | **(a) não existe produto específico** | 4 superfícies varridas, zero ocorrência (Seção 3.4) |
| Cardápio semanal montado por condição | **(a) não existe** | Nenhum dos 8 diretos entrega |
| "Ela engasga mesmo com a comida batida" | **(a) não existe** | Todo conteúdo para no liquidificador |
| Adiar/evitar a sonda | **(a) não existe** | Só conteúdo de operação da sonda |
| Ofertas de receita para disfagia | **(b) existentes têm avaliação fraca** | 7 de 8 com **zero** avaliações |
| Guia de alimentação do idoso | **(c) genéricos demais** | Disfagia é 1 de 5 bullets no "Guia Prático" |
| Espessante prendendo o intestino | **(a) não existe** | Trade-off sem solução publicada |

🟢 **RQ-04 ATENDIDO** nos três tipos.

---

## 7. RANKING DOS 5 ÂNGULOS

**Método.** "Sinal de volume" = frequência medida em 573 comentários únicos dos 16 vídeos do
nicho (contagem por família de termos, acento-insensível). ⚠️ Isto mede **saliência na conversa
sobre alimentação difícil**, não prevalência clínica na população — são coisas diferentes, e a
diferença é justamente o achado.

| Pos. | Ângulo | Sinal de volume (medido) | Carga emocional | Oferta existente? | Nota | Justificativa |
|---|---|---|---|---|---|---|
| **1º** | **Mastigação / engasgo** | **76/573 = 13,3%** | **Máxima** — medo de morte por engasgo, verbatim #2, #9, #18 | 7 ofertas, todas com 0 avaliação e todas parando no liquidificador | **9,5** | É a espinha **e** o ângulo. Maior volume, maior carga, pior oferta existente. A persona já esgotou a solução caseira e não tem para onde ir |
| **2º** | **Perda de peso / desnutrição** | 23/573 = 4,0% (+ 25 menções MEDO no filtro) | **Muito alta** — *"tá muito magro"*, *"cada vez mais fraca"*, *"desnutridas"* | Só suplemento industrializado (caro) | **8,5** | O briefing acertou: é o medo nº 1. E a única resposta do mercado custa dinheiro que ela não tem — abre espaço para "comida de verdade" como argumento econômico |
| **3º** | **Demência (comportamento alimentar)** | **32/573 = 5,6%** | Alta — recusa, cospe, não abre a boca | Nenhuma oferta específica | **8,0** | Volume maior que perda de peso, mas carga um pouco menor e mecanismo mais difícil (o problema é comportamental, não culinário). **Sobe** em relação ao briefing (era 5º) |
| **4º** | **Diabetes** | **4/573 = 0,7%** | Média | Produtos separados de "receita para diabético", sem cruzar com textura | **5,5** | **Cai** do 2º para o 4º. Mecanismo é excelente (bater aumenta índice glicêmico) mas **a persona não fala disso** ao falar de alimentação difícil. Funciona como módulo e como criativo de segmentação — não como ângulo principal |
| **5º** | **Intestino preso** | **2/573 = 0,3%** | Média-baixa na fala espontânea | Nenhuma | **4,5** | **Cai** do 3º para o 5º. Quando aparece, aparece forte (verbatim #12, o espessante que prende) — mas raro. Ângulo de e-mail/upsell, não de criativo de topo |

### Ordem final recomendada

**1. Mastigação/engasgo → 2. Perda de peso → 3. Demência → 4. Diabetes → 5. Intestino preso**

### O que muda em relação à hipótese de entrada

| Módulo | Posição no briefing | Posição medida | Movimento |
|---|---|---|---|
| Pressão alta | **1º** (61,7% prevalência) | **0/573 menções** | ⬇️⬇️⬇️ **Sai do pódio de ângulo.** Vira módulo silencioso |
| Diabetes | 2º | 4º | ⬇️ |
| Intestino preso | 3º | 5º | ⬇️ |
| Perda de peso | 4º | **2º** | ⬆️ |
| Demência | 5º | **3º** | ⬆️ |
| Mastigação (era "espinha, não módulo") | — | **1º ângulo** | ⬆️⬆️ **Promovida a ângulo principal** |
| **AVC / Parkinson** | **não existe no briefing** | **27/573 = 4,7%** | 🆕 **Entraria em 3º/4º se fosse módulo** |
| **Sonda / gastrostomia** | **não existe no briefing** | **76/573 = 13,3%** | 🆕 **Empata em 1º com engasgo** |

---

## 8. DESCOBERTAS NÃO SOLICITADAS

### 8.1 🔴🔴 A SONDA É O VILÃO DO NICHO — e o briefing não a menciona uma única vez

**76 de 573 comentários (13,3%) falam de sonda, gastrostomia ou dieta enteral. Empata com
engasgo/mastigação no primeiro lugar.**

A sonda é o **relógio** que corre atrás da persona. Ela não quer "receitas". Ela quer **não
chegar lá**:

> *"tá fazendo sessão de fono mais tô vendo que vai para sonda emagreceu muito esses dias"*
> ([2023-01-25](https://www.youtube.com/watch?v=UMlhwMRLbF4&lc=UgxIPuGUMpv8gqV_lNN4AaABAg))

> *"O médico disse q é da doença se continuar vai pra sonda. Que Deus cuide da minha sogra e que
> ela não sofra 🥺"* ([2025-06-20](https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgykSUJr1QRNPfucuMB4AaABAg))

> *"Meu pai não come e nem consegue engoli vive só na sonda, e não é legal pra ele. queria saber
> se tem possibilidade dele voltar a comer"*
> ([2023-06-20](https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgxTurh9mWBPZxzrZiZ4AaABAg))

**Consequência estratégica:** a transformação vendável do produto não é "cardápio variado". É
**"manter sua mãe comendo pela boca"**. Isso é infinitamente mais forte e é exatamente o tipo de
promessa que sustenta ticket. E como o operador não pode fazer promessa clínica, a formulação
segura é de **manutenção de rotina alimentar por boca**, com aviso de acompanhamento profissional
— a validar com nutricionista/fono.

⚠️ **Risco em espelho:** boa parte dessas pessoas **já está na sonda** — ou seja, fora do
mercado do produto. A página precisa segmentar isso na primeira dobra, ou queima verba com
tráfego que não tem como comprar.

### 8.2 🆕 O gatilho de entrada mais comum é o AVC, não a alta com "dieta pastosa"

27/573 comentários (4,7%) citam AVC/derrame/Parkinson — mais que perda de peso (23). O padrão
narrativo é sempre o mesmo: **acontece um evento, e no dia seguinte a família não sabe cozinhar**.

> *"Minha mãe sofreu avc e ficou com dificuldades para comer, não sei o que fazer"*
> ([2026-05-10](https://www.youtube.com/watch?v=hbCz9jhMozA&lc=UgzfDHT8X5k9uu8_l6p4AaABAg))

O briefing definiu a persona secundária como "saiu do hospital com prescrição de dieta pastosa".
Está certo — mas **o nome do evento é AVC**, e o criativo deve dizer AVC, não "dieta pastosa".

### 8.3 🆕 Existe um público que quer o OPOSTO do purê — e ele tem razão clínica aparente

Três fontes independentes relatam que **comida seca funciona melhor que pastosa** em alguns casos:

> *"a recomendação de não comer comida seca devendo optar por coisas pastosas. Para minha mãe é
> justamente ao contrario. Pra ela pão torrado é melhor que não torrado."* (verbatim #35)

> *"pra ela é melhor pão torrado, e o purê de batatas ela sente dificuldade de engolir"* (#36)

> *"A fono da minha mãe indicou comidas mais pastosas... Não concordei... acho que ela vai
> esquecer mais rápido como mastigar e engolir 😔"* (#21)

⚠️ **A validar com nutricionista/fonoaudiólogo** — não produzo recomendação clínica. Mas em
termos de marketing isso é ouro: existe uma **objeção estruturada** ("pastoso vai piorar") que
nenhum concorrente responde, e existe um sub-público que quer **preservar a mastigação**, não
abandoná-la. Isso conversa diretamente com o mecanismo de "3 níveis de consistência" do briefing —
que deixa de ser detalhe técnico e vira **o argumento anti-objeção principal**.

### 8.4 🆕 A cuidadora profissional é uma segunda persona compradora, e ela já compra

Dezenas de comentários começam com *"Sou cuidadora"*, *"Sou técnica de enfermagem"*, *"eu a vera
cuidadora"*. Elas pedem curso e certificado. E a Hotmart mostra que **elas compram**: "Cuidador de
Idosos" 4.9 (**122 avaliações**), "Método Cuidador de Idosos Profissional" 4.7 (83), "CUIDADOR DE
IDOSOS" 4.8 (37) — **as únicas avaliações reais do nicho inteiro estão aqui**.

**Leitura:** no nicho de idoso, quem tem histórico comprovado de compra de infoproduto é a
**cuidadora profissional**, não a filha. Ou isso é um mercado de afiliação/segunda oferta, ou é
um sinal amarelo sobre a disposição a pagar da persona primária. Ver Seção 9.

### 8.5 🆕 O argumento econômico está livre e é forte

> *"não conseguimos medicos pelo Sus, não temoa dinheiro para pagar um medico"* (#29)
> *"o leite que ela toma é muito caro não tô dando conta ela toma 10 latas"*
> ([2025-02-03](https://www.youtube.com/watch?v=2rJSEhQSmow&lc=UgwN_HFAyukiTK-5art4AaABAg))

A resposta padrão do mercado à perda de peso é **suplemento industrializado** (Nutren, Fresubin —
e `espessante alimentar nestle` é a query nº 1 do termo). Isso é caro e recorrente. Um sistema de
comida caseira é literalmente a alternativa barata — **e ninguém posiciona assim**. Para um
produto de R$17,90–27,90 que substitui parte de uma despesa mensal, a matemática do ticket se
escreve sozinha.

### 8.6 🆕 O mercado é do Norte e Nordeste, não do Sudeste

Interesse regional (Trends 12m): `disfagia` → **Tocantins 100, Rondônia 95, Paraíba 92, Sergipe
88, RN 83**. `espessante alimentar` → **RS 100, Alagoas 100, Sergipe 92, Ceará 76**. São Paulo não
aparece no top 5 de nenhum dos dois. Isso deveria orientar linguagem, elenco de criativo e
sensibilidade de preço.

### 8.7 🆕 O nicho espelho já está monetizado: pós-bariátrica

"Dieta pastosa" pós-bariátrica tem oferta de R$7,99 (entrada), R$49,90, R$57,00 **e mentoria de
R$9.000,00**. É a mesma dor mecânica (textura modificada), outra persona, e **está validado**.
Serve como benchmark de formato, de escada de valor e de linguagem de "fase".

### 8.8 🔴 Ela GASTA dinheiro nesse problema — só não gasta em informação

O dado mais desconfortável do relatório. Comparação direta, mesma persona, mesma dor:

| Produto | Categoria | Avaliações |
|---|---|---|
| **Nutren Senior sem sabor 740g** ([Amazon.com.br](https://www.amazon.com.br/Suplemento-Alimentar-Nutren-Senio-740gr/dp/B07DBC6RMG/)) | Suplemento **físico** | **5.127 avaliações · 4,9/5 · 92% cinco estrelas** |
| Nutren Senior 370g | físico | 2,1 mil |
| Nutren Senior baunilha 740g | físico | 2,4 mil |
| Nutren Senior sem lactose 740g | físico | 1,7 mil |
| **Todas as 8 ofertas de infoproduto do nicho somadas** | **informação** | **3 avaliações** (uma única oferta) |

E ela reclama do preço enquanto compra: *"o leite que ela toma é muito caro não tô dando conta
ela toma 10 latas"*
([2025-02-03](https://www.youtube.com/watch?v=2rJSEhQSmow&lc=UgwN_HFAyukiTK-5art4AaABAg)).

**Leitura:** o dinheiro existe e já está circulando neste nicho — em **produto físico
recorrente**, não em PDF. Isso é simultaneamente a maior oportunidade (ela já provou que paga
para resolver isso) e o maior risco (ninguém provou que ela paga por *informação* para resolver
isso). Ver Seção 9.4.

🟢 **CONFIRMADO** — contagem de avaliações capturada no navegador, 2026-08-19.

### 8.9 🆕 Nenhum concorrente tem avaliação — inclusive isso é um dado ruim

7 de 8 ofertas diretas com **zero avaliações**. Isso costuma ser lido como "gap". Também pode ser
lido como "ninguém conseguiu vender". Ver Seção 9.4.

---

## 9. CONTRADIÇÕES AO BRIEFING

### 9.1 ❌ "Pressão alta é o módulo prioridade 1" — na fala da persona, é ZERO

O briefing ranqueia pressão alta em 1º por prevalência (61,7% dos 80+). Medi **0 menções em 573
comentários**. Colesterol: **0**. Diabetes: **4 (0,7%)**. Intestino preso: **2 (0,3%)**.

**Prevalência clínica ≠ saliência na conversa.** A mulher que está com a mãe engasgando não pensa
em pressão arterial. Ela pensa em engasgo, sonda e emagrecimento.

⚠️ **Ressalva honesta sobre este dado:** o corpus é de 16 vídeos majoritariamente sobre
disfagia/recusa alimentar. Um corpus sobre "alimentação do idoso hipertenso" naturalmente
devolveria outra distribuição. O que este número prova é: **quando a dor de entrada é a
dificuldade de comer, a comorbidade não é mencionada**. Isso é suficiente para decidir o ângulo
do criativo — não é suficiente para eliminar os módulos do produto.

**Recomendação:** manter pressão alta, colesterol e diabetes **como módulos** (completude fecha
venda, como o briefing já prevê) e **retirá-los da fila de ângulos de criativo**, salvo teste
específico de segmentação.

### 9.2 ❌ "A alavanca é dignidade / culpa" — medi 8 e 10 menções em 271

O briefing afirma: *"a ferida central desse nicho, dos dois lados, é perda de dignidade"* e
*"essa persona carrega culpa"*. Medido: DIGNIDADE **8/271 (3%)**, CULPA **10/271 (4%)** — as duas
menores categorias do filtro.

O que domina é **MEDO** e **DESAMPARO**: *"estou assustada"*, *"um pedido de socorro de uma filha
apavorada"*, *"desespero total"*, *"me ajuda pelo amor de Deus"*, *"é muito triste e dilacerante"*.

**A alavanca correta continua sendo ALÍVIO E PERMISSÃO — mas o que ela precisa que você alivie
não é a vergonha. É o pânico e a solidão.** *"Você não está exagerando. É grave mesmo, e tem o
que fazer."* Isso é diferente de *"você não é uma filha ruim"*.

🟡 **INDICATIVO** — medida sobre corpus próprio; não invalida a leitura de campo do operador, que
observou a persona ao vivo. Mas o operador deve saber que **a evidência coletada não a sustenta**.

### 9.3 ❌ "Papinha é passivo por infantilização" — é passivo por colisão semântica e busca zero

Ver Seção 1.4. A persona **usa** a palavra sem constrangimento aparente; cuidadoras em fórum usam
**comida de bebê literal** sem drama. O problema de "papinha" é de **mercado** (24/24 produtos
são de bebê; 0 pontos no Trends), não de ferida.

A conclusão prática do briefing (não usar "papinha") **está certa**. A justificativa, não.
Isso importa porque a justificativa errada leva a copy errada: se você construir a página em
cima de "sua mãe não é um bebê", vai estar respondendo a uma objeção que ela não tem.

### 9.4 ⚠️ "Mercado não é o gargalo" — o gargalo pode ser disposição a pagar, e há sinal disso

O briefing diz: *"Mercado não é o gargalo. Não gaste tempo redimensionando."* Concordo com o
tamanho. Mas encontrei um sinal que o briefing não previu:

- **7 de 8** ofertas diretas para a dor têm **zero avaliação**.
- Os únicos produtos do nicho de idoso com avaliação real são para **cuidador profissional**
  (122, 83, 37 avaliações).
- Não há **nenhuma** página de vendas dedicada indexada no Google.
- A persona reclama explicitamente de falta de dinheiro (#29 e a das "10 latas").

- Em contrapartida, **um único SKU de suplemento tem 5.127 avaliações** (Seção 8.8).

**Duas leituras possíveis, e não consigo decidir entre elas com os dados que tenho:**
- (A) **Gap real**: ninguém executou direito (copy fraca, sem autoridade, sem tráfego). Provável,
  dado que as ofertas existentes são PLR com erro de ortografia no título — e dado que a persona
  comprovadamente **abre a carteira** para este problema (5.127 avaliações no Nutren Senior).
- (B) **Mercado que não compra informação**: a filha paga por **produto que resolve sozinho**
  (suplemento, espessante) e busca informação **de graça** (YouTube, SUS, blog). O nicho de
  "cuidador profissional" compra infoproduto porque é **investimento profissional**, não despesa
  de cuidado.

O dado do Nutren empurra a balança para (A), mas não fecha: comprar uma lata que resolve não é a
mesma decisão que comprar um PDF que dá trabalho. **O produto precisa ser vendido como
substituto de despesa, não como conteúdo.**

⚫ **NÃO MEDIDO** — para separar (A) de (B) seria preciso ver anúncios ativos com tempo de
veiculação (Biblioteca Meta) ou dados de venda. Ver Seções 5.2 e 10.

**Esta é a maior incerteza do relatório e a coisa que eu testaria antes de qualquer outra.**

### 9.5 ⚠️ Persona: a "filha adulta 40–60" está presente, mas divide o palco

O briefing define a persona primária como filha adulta cuidadora. Nos comentários eu encontrei,
misturados e em volume comparável:
- filhas e filhos ("minha mãe", "meu pai") — **maioria, confirma o briefing**
- **cuidadoras profissionais** ("sou cuidadora", "meu paciente") — volume alto
- **cônjuges** ("meu esposo tem azhaime", "o marido da minha tia")
- **netos** ("minha avó", "meu vô") — recorrente
- **noras e genros** ("minha sogra", "meu sogro")
- **os próprios idosos** ("tenho 60 e tenho sentido dificuldade em engolir")

**Não redefina a persona** — ela se sustenta. Mas o criativo que fala só com "filha" perde
neto, nora e cônjuge, que estão lá em volume. Formulação mais eficiente: **"quem cuida"**.

### 9.6 ⚠️ "Cozinha uma vez, monta a semana, sem virar purê cinza" — o mecanismo se sustenta, com um furo

O mecanismo é **validado pela persona** (verbatim #14, o pedido de congelamento sem resposta) e
por prática espontânea (#13: *"congela em potes e tira todos os dias um pouquinho"*).

**O furo:** o mecanismo pressupõe que o problema é **variedade e cor**. Em boa parte dos casos
medidos, o problema é que **a pessoa não come de jeito nenhum** — recusa, cospe, junta na boca,
está com demência. Para essa fatia, 36 combinações não resolvem nada.

**Recomendação:** o sistema de lote é o **mecanismo de entrega** (o que economiza o tempo dela),
mas não pode ser a **promessa central**. A promessa tem que atacar o engasgo e a recusa.

---

## 10. LIMITAÇÕES E O QUE FICOU DE FORA

**Fontes prioritárias do Bloco 1 que NÃO consegui abrir:**

| Fonte | O que aconteceu | Impacto |
|---|---|---|
| **Reddit** (r/AgingParents, r/CaregiverSupport, r/dementia…) | ⚫ **Bloqueado duas vezes**: WebSearch retorna erro de user-agent para reddit.com; o navegador retorna *"old.reddit.com is blocked by policy"* | **Alto.** Era a fonte nº 1 do briefing. Perdi toda a camada de desabafo longo em inglês |
| **Mercado Livre — avaliações negativas de espessante / Nutren Senior / Fresubin** | ⚫ **Muro de login.** A listagem redireciona para tela de conta. Não fiz login (regra de não inserir credenciais) | **Alto.** O briefing marcou como *"fonte riquíssima"* e eu não trouxe **nenhuma** avaliação negativa de suplemento |
| **Grupos de Facebook de cuidadores** | ⚫ Não coletado. Grupos fechados exigem login e a coleta violaria a mesma regra | **Alto.** Era a fonte da "mulher de 48 anos escrevendo às 23h" que o briefing pediu nominalmente |
| **TikTok / Instagram (comentários)** | ⚫ Página de discover do TikTok não renderiza conteúdo via fetch; sem Apify não há coletor | Médio |
| **Quora / Yahoo Respostas** | ⚫ Não tentado — priorizei YouTube e AgingCare pelo retorno por chamada | Baixo |
| **Amazon.com.br — avaliações NEGATIVAS de suplemento** | ⚫ **Muro de login.** A página `product-reviews` com `filterByStar=critical` redireciona para Amazon Sign-In. Consegui só as 8 melhores avaliações (todas 4–5 estrelas) e a distribuição (4,9/5; 5.127 avaliações; 92% cinco estrelas) | **Alto.** É a mesma perda do Mercado Livre: não trouxe **nenhuma** fala de "por que o suplemento não funcionou pra mim" |
| **Biblioteca de Anúncios da Meta** | ⚫ **Coleta iniciada e não concluída dentro do ciclo.** Rodada com as 10 queries do Anexo B (ativos/BR/≤30 dias/teto R$97/classificação de destino ligada). O coletor abre e classifica cada landing page, o que levou mais de 1h sem finalizar. **Nenhum resultado foi produzido** | **Alto para RQ-07 e para a Seção 9.4.** É o teste que separa "gap real" de "mercado que não compra" |

**Concorrentes que mapeei mas não abri individualmente:** "Disfagia com sabor" (R$497),
"Engasgo (Disfagia)" (R$70), "Como cuidar da alimentação do idoso?" (R$14,90), "Receitas que São
um Sucesso para Dietas Líquidas e Pastosa" (R$19,00), "Delícias Especiais" (R$14,99). Preço,
autor e nomenclatura vieram da listagem; **a promessa literal não foi capturada**. 🟡

**Regras de qualidade que não consegui cumprir integralmente:**

- **RQ-01 (recência):** cumprida no corpus PT-BR (6 verbatims dos últimos 4 meses). **Violada
  conscientemente** em 2 verbatims internacionais (2013 e 2018), marcados e usados só como
  evidência estrutural de nomenclatura.
- **RQ-02 (2+ fontes independentes):** cumprida para engasgo, recusa, liquidificador-que-falha,
  perda de peso e sonda. **NÃO cumprida** para "intestino preso" (2 menções, 1 fonte forte) e
  para "dignidade em PT-BR" (marcado 🔴 HIPÓTESE).
- **RQ-03 (mínimo 5 menções independentes):** cumprida para os padrões do ranking 1º–3º.
  **NÃO cumprida** para diabetes (4) e intestino preso (2) — por isso ambos caíram no ranking.
- **RQ-07 (ângulo virgem):** cumprida para o mecanismo de lote/congelamento em 5 superfícies.
  **Parcialmente comprometida** pela Biblioteca da Meta (abaixo) e pelo achado de que o ângulo
  de dignidade **já existe**.

**Viés metodológico que o leitor precisa conhecer:** as contagens por condição (Seção 7) vêm de
um corpus de **16 vídeos selecionados por tema de disfagia/recusa alimentar**. Isso **infla**
engasgo e sonda e **deprime** comorbidades crônicas. O número "pressão alta = 0" significa
*"não é mencionada quando se fala de dificuldade para comer"*, **não** *"não existe no público"*.
Tratei o dado dessa forma na Seção 9.1 e recomendo que o operador faça o mesmo.

**Outras limitações:**
- Índices do Google Trends são **relativos (0–100)**, não volume absoluto. 3 dos 6 termos
  voltaram `parcial` (janelas sem dado) — reportado termo a termo na Seção 5.1.
- Hotmart **não expõe número de vendas**; usei número de avaliações como proxy, que subestima.
- **Nenhuma informação clínica deste relatório foi validada.** Tudo que toca consistência,
  espessante, congelamento ou risco de broncoaspiração está marcado como **a validar com
  nutricionista/fonoaudiólogo**.
- Não produzi nenhuma recomendação nutricional, conforme restrição 4 do briefing.

---

## 11. RECOMENDAÇÃO DE PRÓXIMO PASSO

### Veredito: **SEGUIR PARA O GATE 1 (validador-checklist-100k) — COM TRÊS RESSALVAS BLOQUEANTES**

**Por que seguir.** O nicho passou nos testes que importam:

| Teste | Resultado |
|---|---|
| Dor existe, é literal e é recente | 🟢 37 verbatims, sinal de 2026-08-09 |
| Dor é grave (medo de morte, sonda) | 🟢 76/573 engasgo · 76/573 sonda |
| Tendência não está caindo | 🟢 `disfagia` estável em patamar alto; **`disfagia no idoso` +60% em ascensão**; `espessante alimentar` +75% em 3m |
| Oferta existente é fraca | 🟢 7 de 8 com zero avaliação, nenhuma com autoridade |
| Mecanismo é virgem | 🟢 lote/congelamento não existe em 5 superfícies varridas |
| Mecanismo é desejado | 🟢 pedido espontâneo e **sem resposta** desde 2021 (verbatim #14) |
| Ticket é compatível | 🟢 mercado direto opera em R$14,90–R$97; espelho bariátrico entra em R$7,99 |

### Ressalva bloqueante 1 — trocar o nome E a espinha da promessa

- ❌ **"Papinha para Idosos" não vai para a página.** Motivo medido: 24/24 produtos "papinha" da
  Hotmart são de bebê e o termo tem **zero volume de busca** (Seção 1).
- ❌ **Não substituir por "Marmita para Idosos"** — colide com fitness e também não tem volume.
- ✅ **Entrar pelo sintoma no criativo** ("engasga", "não desce", "não consegue mastigar"),
  **usar "marmita" como mecanismo** dentro da página, e **ancorar em "disfagia" como termo-ponte**
  na FAQ/SEO.
- ✅ **A promessa não é variedade. É "continuar comendo pela boca".** É a única coisa que empata
  em volume com o engasgo e é o que ela realmente teme perder.

### Ressalva bloqueante 2 — reordenar os ângulos antes de produzir criativo

Ordem medida: **engasgo/mastigação → perda de peso → demência → diabetes → intestino preso**.
Pressão alta e colesterol **saem da fila de criativos** (0 menções) e permanecem só como módulos.
**Considerar AVC como ângulo de entrada** (4,7%, é o evento que dispara a busca).

### Ressalva bloqueante 3 — resolver a incerteza de disposição a pagar ANTES de investir em produto

É o buraco real do relatório (Seção 9.4). No nicho de idoso, quem comprovadamente compra
infoproduto é a **cuidadora profissional** (122, 83 e 37 avaliações), não a filha. Nenhuma oferta
para a filha tem uma única avaliação.

**Antes do Gate 1 ou dentro dele, rodar dois testes baratos:**
1. **Biblioteca de Anúncios da Meta** — existe alguém anunciando isso **há mais de 30 dias**?
   Anúncio velho = oferta que paga. Se ninguém anuncia há meses, é sinal (A) ou (B) — mas se
   alguém anuncia há 90 dias, a dúvida morre na hora.
2. **Teste de dor com R$100–200 em criativo único**, ângulo engasgo, para página de captura.
   Custo por lead responde a pergunta mais rápido que qualquer pesquisa adicional.

### O que eu faria diferente se tivesse mais um ciclo

1. **Furar a barreira do Facebook e do Mercado Livre.** As duas fontes que o briefing marcou como
   mais valiosas foram as duas que não abriram. As avaliações negativas de Nutren/Fresubin, em
   especial, dariam a linguagem exata de "por que o que eu comprei não funcionou".
2. **Coletar comentários de vídeos sobre AVC e Alzheimer**, não só sobre disfagia — para corrigir
   o viés de corpus declarado na Seção 10.
3. **Abrir as 5 páginas de concorrente que ficaram só na listagem.**

---

## ANEXO A — Todas as URLs consultadas

**Vídeos do YouTube processados (16)**
1. https://www.youtube.com/watch?v=UMlhwMRLbF4 — *Seu idoso está com dificuldades de mastigar, engolir ou deglutir (disfagia)?*
2. https://www.youtube.com/watch?v=hbCz9jhMozA — *O idoso não consegue comer. O que eu faço?*
3. https://www.youtube.com/watch?v=xEmEE2cI_Ho — *COMO ALIMENTAR UM IDOSO COM DISFAGIA*
4. https://www.youtube.com/watch?v=7IOEuIg1Ku4 — *Disfagia: Receitas de fácil preparo*
5. https://www.youtube.com/watch?v=vxIahUszHo4 — *Receitas deliciosas para pessoas com disfagia*
6. https://www.youtube.com/watch?v=FxjIJ1WpUhY — *PURÊ DE CENOURA PASTOSO*
7. https://www.youtube.com/watch?v=ZcgHpzkA_t8 — *fazendo comida pastosa para idosos*
8. https://www.youtube.com/watch?v=ymAE_0kBcsk — *Dieta Pastosa Frango e Beterraba*
9. https://www.youtube.com/watch?v=iJ9HdP_Hvcw — *Como deve ser a alimentação de uma pessoa com disfagia*
10. https://www.youtube.com/watch?v=BMCI5OJBWgs — *ALIMENTAÇÃO PASTOSA, ALMOÇO, JANTA E SOBREMESA*
11. https://www.youtube.com/watch?v=P9wLNCCRMFo — *Idoso Engasga ao Comer / Guia do Cuidador*
12. https://www.youtube.com/watch?v=2rJSEhQSmow — *Dieta Caseira para Alimentação via Sonda*
13. https://www.youtube.com/watch?v=qdVjb-7yyGw — *Os Tipos de Sondas para Idosos e Seus Cuidados*
14. https://www.youtube.com/watch?v=v7xT5zP2LgA — *A Sonda Gástrica Para os Idosos*
15. https://www.youtube.com/watch?v=-4KSCmY8SCI — *Tudo Sobre Sonda de Gastrostomia*
16. https://www.youtube.com/watch?v=Xj0DHEmyIcg — *Meu familiar idoso não quer comer, o que eu faço?*
17. https://www.youtube.com/watch?v=uDsoRsaCfVs — *Comida pastosa*
18. https://www.youtube.com/watch?v=J8B2GIGuUt0 — *O QUE É COMIDA PASTOSA?*
19. https://www.youtube.com/watch?v=TjvgJH5liNM — *COMIDA PASTOSA 3ª FASE (bariátrica)*
20. https://www.youtube.com/watch?v=2DzQJE4TrUo — *7 ALIMENTOS PARA IDOSO COM FRAQUEZA* (coletado, **descartado da análise** por ser corpus de idoso ativo, não de cuidador)
21. https://www.youtube.com/watch?v=GK52GeO7hik — *IDOSO NÃO QUER COMER* (⚫ falhou: `videoNotFound` na API)

**Hotmart — buscas e produtos**
- https://hotmart.com/pt-br/marketplace/produtos?q=papinha
- https://hotmart.com/pt-br/marketplace/produtos?q=marmita
- https://hotmart.com/pt-br/marketplace/produtos?q=disfagia
- https://hotmart.com/pt-br/marketplace/produtos?q=dieta%20pastosa
- https://hotmart.com/pt-br/marketplace/produtos?q=alimenta%C3%A7%C3%A3o%20idoso
- https://hotmart.com/pt-br/marketplace/produtos?q=mastigar
- https://hotmart.com/pt-br/marketplace/produtos?q=idoso
- https://hotmart.com/pt-br/marketplace/produtos?q=receitas%20disfagia
- https://hotmart.com/pt-br/marketplace/produtos?q=nutri%C3%A7%C3%A3o%20e%20alimenta%C3%A7%C3%A3o%20do%20idoso
- https://hotmart.com/pt-br/marketplace/produtos/receitas-pastosas-para-pessoas-com-disfagia/X105302809Q
- https://hotmart.com/pt-br/marketplace/produtos/guia-pratico-de-nutricao-e-alimentacao-do-idoso/J106326566F
- https://hotmart.com/pt-br/marketplace/produtos/receitas-para-disfagia/U81301937B
- https://hotmart.com/pt-br/marketplace/produtos/receitas-para-pessoas-com-disfagia/D81306316P
- https://hotmart.com/pt-br/marketplace/produtos/cuidador-profissional-de-idosos/F52656534P
- https://hotmart.com/pt-br/marketplace/produtos/curso-de-cuidador-de-idosos-com-certificado/K67580725G

**Amazon.com.br**
- https://www.amazon.com.br/s?k=receitas+idosos+disfagia+dificuldade+mastigar&i=stripbooks
- https://www.amazon.com.br/s?k=alimenta%C3%A7%C3%A3o+para+idosos+receitas&i=stripbooks
- https://www.amazon.com.br/Tratado-Degluti%C3%A7%C3%A3o-Disfagia-Adulto-Crian%C3%A7a/dp/8537202185

**Blogs, fóruns e institucional**
- https://acvida.com.br/saude/disfagia-em-idosos/ *(3 verbatims)*
- https://www.agingcare.com/questions/does-anyone-know-of-pureed-food-for-the-elderly-in-the-supermarkets-i-only-see-pureed-foods-for-babi-440166.htm
- https://www.agingcare.com/questions/mom-wont-eat-should-i-try-baby-food-161168.htm
- https://www.agingcare.com/questions/mom-has-dysphagia-and-it-is-so-hard-to-feed-her-because-she-doesnt-like-the-pureed-food-any-tips-448023.htm
- https://www.agingcare.com/questions/how-to-get-dad-off-a-mechanically-altered-diet-in-nursing-home-442864.htm
- https://www.bakeryandsnacks.com/Article/2026/05/05/dignified-food-for-seniors-closing-gaps-in-an-ageing-world/
- https://panelinha.com.br/blog/ritalobo/post/comida-de-bebe-nao-e-papinha-pe-efinho
- https://www.bauru.usp.br/?p=531 *(Manual de Receitas para Disfágicos — Centrinho-USP)*
- https://www.tuasaude.com/o-que-comer-quando-nao-posso-mastigar/
- https://www.fresubin.com/br/servicos/blog/dificuldade-para-mastigar
- https://danonenutricia.com.br/artigos/details/dicas-de-alimentacao-para-idosos-com-dificuldades-para-mastigar
- https://www.gscuidadoresdeidosos.com.br/dicas-para-adaptar-alimentacao-de-idosos-com-dificuldade-para-mastigar/
- https://drlucasgeriatra.com.br/blog/dificuldades-na-alimentacao-do-idoso-com-alzheimer-estrategias-praticas-e-compassivas
- https://www.kuidarmais.com.br/blog/recusa-alimentar-alzheimer-avancado-como-agir
- https://serenanobre.com.br/blog/alimentacao-idoso-em-casa-cuidador
- https://revistacuidar.com.br/o-que-fazer-se-uma-pessoa-idosa-nao-quer-comer-uma-reflexao-entre-demencia-e-relacao/

**Marmita congelada — concorrentes de formato (físico)**
- https://www.livup.com.br/ · https://www.letskuk.com.br/ · https://prontolight.com/ ·
  https://www.nonnafit.com.br/ · https://www.donanene.com/ · https://cumbucaboa.com.br/ ·
  https://gymchef.com.br/ · https://www.damadale.com.br/assinatura

**Tentativas bloqueadas (⚫)**
- https://old.reddit.com/r/AgingParents/… — bloqueado por política do navegador
- reddit.com via WebSearch — bloqueado por user-agent
- https://lista.mercadolivre.com.br/espessante-alimentar-disfagia — muro de login
- https://www.tiktok.com/discover/papinha-para-idosos-receita — não renderiza
- https://avovo.com.br/idoso-nao-consegue-mastigar — certificado expirado

---

## ANEXO B — Queries executadas

**YouTube Data API v3** (`collect_comments.js`) — 4 execuções, filtros
`--min-length 45|40 --order relevance|time --include-replies false --max-comments 400|120`.
Total: 1.843 comentários crus; 573 únicos nos 16 vídeos do nicho; 271 aprovados no filtro de
vocabulário de dor.

**Google Trends** (`collect_trends.js --geo BR`, 3 janelas/termo):
`papinha para idoso` · `marmita para idoso` · `dieta pastosa` · `disfagia` ·
`comida para idoso que nao mastiga` · `espessante alimentar`

**Biblioteca de Anúncios da Meta** (`collect_and_build.js`, ativos/BR/≤30 dias/teto R$97/
classificação de destino ligada/dedupe ligado, 10 por keyword):
`receitas para idosos` · `cardapio para idoso` · `dieta pastosa` ·
`comida para idoso que nao mastiga` · `papinha para idoso` · `marmita para idoso` ·
`cuidador de idosos alimentacao` · `disfagia` · `alimentacao idoso acamado` ·
`guia pratico cuidador idoso`

**Buscas web executadas**
- `"papinha para idoso" receitas ebook`
- `"marmita" idoso "não consegue mastigar" receitas`
- `"dieta pastosa" idoso receitas ebook hotmart`
- `reddit AgingParents "won't eat" pureed food dysphagia caregiver frustration`
- `"minha mãe" idosa "não quer comer" "engasga" desabafo cuidadora forum`
- `site:youtube.com receita idoso dificuldade mastigar dieta pastosa disfagia`
- `site:youtube.com cuidadora mãe idosa não come alimentação idoso acamado sonda emagrecendo`
- `site:youtube.com "papinha" idoso alimentação congelar marmita semana receita`
- `site:youtube.com idoso recusa comida demência cuidador "não quer comer" o que fazer geriatra`
- `site:youtube.com "comida pastosa" OR "alimentação pastosa" idoso receita cardápio semana congelar`
- `site:youtube.com nutricionista geriátrica idoso não quer comer alzheimer alimentação como fazer`
- `hotmart OR kiwify ebook "receitas" idoso disfagia "dificuldade de mastigar" curso`
- `ebook receitas idoso "que não mastiga" OR "dificuldade de mastigar" comprar R$ página de vendas` *(restrito a hotmart/kiwify/braip/monetizze/eduzz)*
- `amazon.com.br livro receitas idosos disfagia dificuldade mastigar deglutição`
- `"não é papinha" OR "não gosta de papinha" idoso adulto comida batida dignidade "parece comida de bebê"`
- `pureed food elderly dignity "like baby food" humiliating refuse eat caregiver dysphagia study`
- `agingcare.com OR caring.com forum "pureed" mom "baby food" dignity refuses eat batch cook freeze`
- `"idoso" "não mastiga" OR "dificuldade de mastigar" ebook receitas página de vendas "R$" nutricionista comprar agora`
- `"marmita" congelada para idoso delivery "dieta pastosa" empresa Brasil comida adaptada idoso assinatura`
- `"comida para idoso" congelada marmita "não mastiga" empresa São Paulo entrega refeição adaptada textura`

**Filtro de vocabulário aplicado aos comentários** (acento-insensível, 9 categorias):
DOR-FÍSICA · FRUSTRAÇÃO · CULPA · MEDO · TENTATIVA-FALHA · BUSCA-AJUDA · DIGNIDADE · SONDA ·
CONDIÇÃO. Contagem por condição feita sobre os 573 comentários únicos com famílias de termos
(engasgo/mastigação, perda de peso, demência, AVC/Parkinson, diabetes, pressão alta, intestino
preso, colesterol, sonda).
