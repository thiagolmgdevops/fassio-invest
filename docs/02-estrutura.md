# 02 · Estrutura da versão 1 — Fassio Invest

> Etapa 2 do método. Validada por Thiago em 01/12/2026.
> Aqui se define **quais abas existem e que pergunta cada uma responde**. O conteúdo detalhado de
> cada aba (campos, regras, critérios de aceite) vem depois, no PRD.

## 1. A ideia em uma frase

Juntar o que os apps fazem de melhor (posição e proventos que batem com a B3) com o que só a planilha
faz (carteira recomendada, teto e aporte do mês), num produto **simples**: abrir uma vez por mês,
atualizar, ver como está e saber onde colocar o dinheiro.

## 2. A dor principal (hipótese a validar)

> **"Não confio no número que o app mostra e, mesmo quando confio, ele não me diz onde aportar."**

São duas metades da mesma dor (descoberta, D1–D3 e D8). Os apps erram o preço médio e não deixam
corrigir; quem segue uma casa de research volta para a planilha para decidir o aporte. Se a v1
resolver só isso, bem resolvido, já tem motivo para existir.

## 2.1 Para quem (decidido por Thiago, 01/12)

**Público principal:** o investidor comum brasileiro e quem nunca começou por achar que "investir é
coisa de gente técnica". Quer registrar compras e vendas com facilidade e entender, de forma rápida,
o que acontece com o dinheiro, em que fase está e como chegar mais rápido a viver de renda.

**Regras que valem para todo o produto:**

1. **Celular primeiro.** O produto comercial é pensado para a palma da mão. O Power BI é a primeira
   tela do case (computador); o app vem depois, com as mesmas telas adaptadas (tabelas viram cartões).
2. **Sem termo técnico.** Nada de índice de Sharpe, volatilidade, beta ou "variação patrimonial".
   Se um número precisa de explicação longa, ele sai. Termo inevitável ganha nome comum:
   "dividend yield" vira "renda ao ano"; "margem até o preço-teto" vira "espaço até o teto".
3. **Claro e curto.** Cada quadro tem título que diz o que é e no máximo duas linhas de explicação.
4. **Fase do investidor sempre visível:** acumulação (construindo), preservação (perto da meta,
   proteger) e distribuição (vivendo de renda), com "quanto falta" e "o que adianta chegar lá".

## 2.2 Que investimentos o produto cobre (decidido por Thiago, 01/12)

**Cobre só estas classes**, no app pessoal e no comercial:

| Brasil | EUA |
|---|---|
| Ações | Ações (stocks) |
| FIIs | REITs |
| Fundos e ETFs (inclusive ETFs internacionais negociados aqui) | ETFs |
| Renda fixa | — |

**Não cobre** e não registra: opções, day trade (mini-índice WIN, mini-dólar WDO), forex e qualquer
outro ativo fora da tabela. A aba DT da planilha não vira tela.

## 3. O ciclo do mês (o produto inteiro gira em torno dele)

```
1. Atualizar  →  2. Ver como estou  →  3. Decidir o aporte  →  4. Registrar
 (arquivo B3)     (Início, Carteira)     (Aporte do mês)        (Lançamentos)
```

Tudo que não serve a um desses quatro passos fica fora da v1.

## 4. Mapa das abas da v1

| # | Aba | Pergunta que responde | Vem da planilha | Melhor ideia dos concorrentes | O que ninguém faz (nosso) |
|---|---|---|---|---|---|
| 1 | **Início** | Como estou este mês? | CAPITAL (patrimônio, metas) | Resumo do Kinvo/Gorila | Aviso de pendência: "3 lançamentos sem conferir", "B3 importada até 31/10" |
| 2 | **Minha carteira** | O que eu tenho e quanto rendeu? | BRASIL, EUA | Setor (Investidor10); rentabilidade real (Kinvo) | Cada número mostra "de onde veio" e pode ser corrigido (N1) |
| 3 | **Carteiras sugeridas** | Estou seguindo a estratégia? | CARTEIRAS (ranking, teto, % até o teto) | Alerta de preço-alvo (Investidor10) | Carteira real × recomendada, aderência e margem até o teto (N4) |
| 4 | **Aporte do mês** | Onde coloco o dinheiro? | CARTEIRAS (quantidade ideal, Solver) | — nenhum faz | Informa o valor, recebe a compra em lotes inteiros respeitando teto e peso (N5) |
| 5 | **Lançamentos** | O que eu fiz e quando? | HISTORICO BR, HISTÓRICO EUA | Subir o arquivo da B3 (dlombello) | Correção manual nunca é apagada pela importação; eventos corporativos certos (N1, N2) |
| 6 | **Proventos** | Quanto recebi e quanto vou receber? | DIVI RECEB BR, DIV RECEB USA | Agenda de dividendos (Investidor10) | Yield on cost por ano; EUA com 30% retido e câmbio do dia |
| 7 | **Metas e aportes** | Quando chego lá? | CAPITAL (metas de renda e de patrimônio) | Metas (Kinvo) | Aportes feitos por mês × meta de aporte; projeção "no ritmo atual, chego em…" (N7) |

**Sugestão:** "aportes feitos" entra dentro de **Metas e aportes** (aportes por mês, com a meta ao
lado) e a lista detalhada fica em **Lançamentos**, filtrando compras. Assim são 7 abas, não 8.

### Como as abas viram telas no Power BI (decidido em 01/12)

A planilha original junta três perguntas numa aba só. No Fassio Invest elas viram três telas,
ligadas por um menu fixo:

- **Minha carteira:** 4 números no topo (patrimônio, investido, resultado, renda mensal dos últimos
  12 meses) e botões de classe (Tudo, Ações, FIIs, Fundos e ETFs, Renda fixa, EUA). O botão troca as
  colunas da tabela para o que importa naquela classe. Cerca de 8 colunas visíveis; o resto vai para
  a página de detalhe do ativo (drill-through). No Power BI: botões + indicadores; depois, parâmetros
  de campo.
- **Alocação e aporte:** meta de patrimônio, barras "atual × alvo" por classe, quanto falta em reais
  em cada uma e o cálculo do aporte do mês em lotes inteiros.
- **Renda passiva:** meta de renda mensal com barra de progresso, renda média de 12 meses, projeção e
  tabela por ativo (dividendo por ano, yield, lotes que faltam).

Ajustes de Thiago no protótipo (01/12):

- **Carteira em dois níveis:** primeiro o mercado (Tudo, Brasil, EUA), depois o segmento. Brasil:
  ações, FIIs, fundos e ETFs, renda fixa. EUA: ações (stocks), REITs, ETFs, renda fixa (bonds).
- **EUA em dólar**, como na corretora (ex.: Avenue), com o equivalente em reais pela PTAX do dia. A
  visão "Tudo" consolida em reais.
- **Renda passiva:** seletor de período (últimos 12 meses ou ano). Sem mês selecionado, o painel sob o
  gráfico mostra o resumo do período (total, média, melhor mês, comparação com o período anterior);
  ao clicar num mês, mostra quais ativos pagaram e quanto. O quadro ao lado vira **Top 10 pagadores**
  do período (ou do mês selecionado).
- **Brasil × EUA (ideia de Thiago):** na Renda passiva, o botão "Brasil × EUA" mostra as barras
  lado a lado por mês e compara os dois mercados no período: recebido líquido, parte do total e
  **yield líquido sobre o valor investido** ("cada R$ 1.000 investido rendeu…"). O yield é a
  comparação justa; o valor absoluto só mostra onde há mais dinheiro. Ajuda a decidir onde focar o aporte.
- **Alocação e aporte, mais dois quadros (Thiago):** "Como a carteira está dividida" (barra de hoje ×
  barra do alvo, com o peso de cada classe e a diferença em pontos percentuais) e "Aportes: feito ×
  meta" (meta mensal definida pelo usuário, último mês, acumulado do ano, meses que bateram a meta e
  gráfico de 12 meses com a linha da meta). Classe acima do alvo aparece em laranja e não recebe aporte.
- **Pesos definidos pelo usuário:** em dois níveis, o peso de cada classe na carteira e o peso de cada
  ativo dentro da classe. A soma das classes precisa dar 100%. O aporte do mês segue esses pesos.

- **Quadro de alvo por classe (revisto):** colunas "Alvo (R$)" (meta × % da classe), "Tenho hoje" e
  "Diferença": negativa = falta aportar; positiva = passou do alvo e não recebe aporte. A barra mostra
  o caminho até o alvo em reais.
- **Carteiras sugeridas (tela própria):** uma aba por carteira que o usuário acompanha (digitada por
  ele: ativo, setor, peso, data e preço de entrada, teto). O app mostra preço de hoje, variação desde
  a entrada, espaço até o teto, renda ao ano e se o usuário já tem o ativo.
- **Minha carteira ideal:** mistura os melhores ativos das carteiras sugeridas, com peso escolhido
  pelo usuário, e mostra quantas cotas cabem no valor-alvo, a renda esperada e o espaço até o teto.
  É ela que define os pesos por ativo usados no aporte do mês.
- **Pesos em dois níveis (Thiago, 01/12):** primeiro a meta (sempre em reais) é dividida entre
  Brasil e EUA (ex.: 50/50); depois cada país é dividido entre as suas classes (ex.: EUA = 40% ETFs,
  30% ações, 30% REITs). Alvo de uma classe = meta × % do país × % da classe. Cada nível precisa somar
  100%. O quadro mostra, para o país e para cada classe: alvo em reais, quanto tem hoje e a diferença.
- **Montagem automática da carteira ideal (Thiago, 01/12):** toda classe que tiver carteira
  sugerida recebe pelo menos 1 ativo; o número de ativos por classe tem padrão que evita concentrar
  (ex.: 5 ações BR, 4 FIIs, 4 ações EUA, 3 REITs) e o usuário pode mudar. parte dos pesos por classe definidos pelo
  usuário (ex.: ETFs internacionais 50%, renda fixa 20%, FIIs 15%, ações BR 15%). Em cada classe, o
  usuário escolhe quantos ativos quer (padrão, ex.: 10 ações); valor por ativo = valor da classe ÷ nº
  de ativos. Os ativos vêm das carteiras sugeridas, ordenados por uma nota simples: espaço até o teto,
  renda ao ano e constância dos proventos; um ativo por setor antes de repetir; acima do teto fica de
  fora. Classes sem teto (ETFs, renda fixa) têm critérios próprios, a definir no PRD. O app ordena
  pelos critérios do usuário; a decisão é dele (informar, não recomendar).
- **Renda máxima por ativo** (a coluna "Capacidade" da planilha): (valor da classe ÷ nº de ativos da
  classe) ÷ preço atual = quantidade máxima; × provento por cota no ano = o que o ativo pagaria por ano
  com o valor cheio.
- **Fase do investidor** na Renda passiva (depois vai para o Início): fase atual, quanto da meta a
  renda cobre e quantos anos faltam com o aporte atual e com R$ 500 a mais.

Regras que vieram da planilha: ativo sem cotação mostra "sem cotação", nunca −100%; linha sem dado
não aparece; cada coluna tem nome sem ambiguidade (resultado ≠ peso).

### Ideias modeladas do Investidor10 (aprovadas por Thiago, 03/12)

Nenhuma cria aba nova. São inspiração de funcionalidade: textos, dados e visual deles não são copiados.

| Ideia | Onde entra | Como fica no Fassio Invest |
|---|---|---|
| **Ficha do ativo** | Ao tocar num ativo, em qualquer aba | O que é em duas frases; preço e histórico; proventos; nos fundos e ETFs, maiores posições, países, taxa, moeda e bolsa; riscos; "sua posição", se o usuário tiver o ativo. Todo dado com fonte e data; sem dado aparece "sem dado", nunca 0% |
| **Meus favoritos** | Minha carteira, filtro "Acompanhando" | Lista feita só pelo usuário, com ativos que ele ainda não tem; não entra no patrimônio nem no aporte |
| **Se eu tivesse investido** | Dentro da ficha | Valor e período escolhidos pelo usuário, comparados com CDI e inflação; mostra também a pior queda e "resultado passado não garante o futuro" |

Regras: a ficha não tem nota, "vale a pena?", preço-alvo da Fassio nem botão de compra, e traz o aviso
"Conteúdo informativo. Não é recomendação." As fontes de dados e o direito de uso se decidem na arquitetura.

## 5. O que fica fora da v1 (e por quê)

| Fica para depois | Motivo |
|---|---|
| IR mensal e DARF (N9) | Grande e cheio de regra; entra quando a posição estiver confiável |
| Day trade (aba DT) | Fora do produto de vez: day trade, opções e forex não são cobertos (seção 2.2) |
| Histórico de recomendações (N6) | Precisa de meses de carteiras sugeridas registradas |
| IA sobre os dados (N10) | Só faz sentido com os dados certos e organizados |
| Open Finance, celular, vários usuários, cobrança | Fora do MVP local |
| **Versão 2 · N11 · Lançar por voz** (decidido por Thiago, 01/12) | A pessoa grava um áudio no app ("comprei 100 ITSA4 a 10,50") → voz vira texto → IA monta o lançamento → app mostra cartão de confirmação → só grava depois do "confirmo". Se fica no grátis ou no premium decide-se quando o app for vendido |
| **Versão 3 · N12 · Assistente no WhatsApp** (ideia de Thiago, 01/12, não esquecer) | Resumo diário, notícias dos ativos da carteira, pergunta "fez algum aporte?", edição por voz. Mais complexo: exige servidor (conflita com "local primeiro"), API oficial do WhatsApp, cuidado com a CVM (informar, não recomendar) e LGPD |
| Comparar dois ativos, alerta de preço criado pelo usuário, aviso de concentração com limite do usuário, aulas curtas (proposta de 03/12) | Versão 2: úteis, mas não resolvem a dor principal |
| Notícias só dos ativos da carteira (proposta de 03/12) | Depois: depende de fonte com direito de uso |
| Lista de ativos que a Fassio acompanha; consultoria (adiadas por Thiago, 03/12) | Próximas versões: a lista pode ser lida como indicação e as duas pedem análise de advogado |

## 6. Regras de simplicidade (valem para todas as abas)

1. **Uma aba, uma pergunta.** Se a aba responde duas, vira duas ou uma sai.
2. **No máximo 4 números grandes** no topo de cada aba; o resto é detalhe sob demanda.
3. **Uma ação principal por aba** (ex.: "Importar B3", "Calcular aporte").
4. **Nenhum número sem origem:** clicar mostra os lançamentos que o formaram.
5. **Linguagem de investidor, não de contador:** "quanto rendeu", não "variação patrimonial líquida".

## 7. O que não queremos (lista do "não")

- Gráfico decorativo que não responde pergunta nenhuma.
- Tela cheia de indicadores fundamentalistas (o Status Invest já faz; não é nossa briga).
- Importação que sobrescreve correção manual.
- Carteiras de casas de research vindo prontas no produto (conteúdo pago de terceiros).
- Cores e fontes diferentes de aba para aba (tudo sai do design system).

## 8. Próximos passos

1. **PRD** (`03-prd.md`): conteúdo de cada aba, histórias e critérios de aceite.
2. **Design system** (`04-design-system.md`): base (cores, fontes, espaçamento → tema do Power BI),
   componentes (cartão de número, tabela de posição, gráfico de proventos) e uma tela-exemplo.
3. **Arquitetura** (`05-arquitetura.md`): modelo de dados, pilha, decisões (ADR).
4. Construção **uma aba por vez**, revisada antes da próxima.
