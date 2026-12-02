# 01 · Descoberta do produto

> Etapa 1 de 4 do método: **descoberta** → definição do produto (PRD) → arquitetura → construção em entregas pequenas.
> Data: 30/11/2026. Base: a planilha THM2.iNVESTIMENTOS (uso desde 2015), páginas oficiais dos apps,
> Reclame Aqui e discussões no r/investimentos (2024–2026). Fontes no fim.

## 1. Por que este produto existe

Um investidor pessoa física de longo prazo (dividendos, FIIs, ações nos EUA) que segue uma casa de
research precisa responder todo mês a quatro perguntas:

1. **Quanto eu tenho e quanto rendeu de verdade?** (posição, preço médio, rentabilidade, proventos)
2. **Estou seguindo a estratégia?** (carteira real × carteira recomendada, preço-teto)
3. **Onde coloco o aporte deste mês?**
4. **Quanto devo de imposto?** (swing trade, day trade, exterior, proventos)

Nenhum app responde bem às quatro. A planilha de 2015 responde às duas do meio, que são justamente as que os
apps não respondem.

## 2. O que cada concorrente tem de melhor (e de pior)

| App | O melhor dele (copiar a ideia) | O pior dele (evitar) |
|---|---|---|
| **Kinvo** (BTG) | Rentabilidade real (descontada a inflação) por ativo; "sensibilidade": quais ativos mais mexem na carteira; FGC por instituição; metas; conexão direta com o BTG. Premium R$ 179,90/ano | Importação da B3 errada: preço médio, quantidade, data da 1ª compra, ativos vendidos que continuam na carteira; Open Finance em beta com "ativos zerados e rentabilidade zerada" |
| **Gorila** (GorilaVIEW) | Rentabilidade que bate com a da corretora; relatório mensal detalhado; volatilidade e Sharpe; enquadramento por perfil; perguntas em linguagem natural (Gorila AI); grátis até 3 carteiras | Foco migrou para assessores (B2B); não aceita ETF de outros países nem bonds; ativo manual fica em reais mesmo sendo estrangeiro; sem visão por risco ou por vencimento da renda fixa |
| **Investidor10** | Proventos e diversificação por setor (o mais elogiado); apoio ao IRPF; agenda e "radar" de dividendos; alerta de preço-alvo. PRO 12× R$ 19,90 | B3 demora 2–3 dias; bonificação e subscrição sobem o preço médio pelo preço de tela em vez do custo real |
| **Status Invest** | Análise fundamentalista gratuita muito completa; rentabilidade real; setor de cada ativo | "Confuso" e "lento"; ativos duplicados na integração com a B3; preço médio errado após bonificação; "só vem piorando" |
| **B3** (Área do Investidor / app) | **Fonte oficial**: posição, movimentação e proventos de todas as corretoras, informe de rendimentos. "Estável, correto e é a fonte que os outros usam" | Poucos recursos de análise; não vê renda fixa bancária nem exterior |
| *Bônus:* dlombello, Meus Dividendos | Usuário sobe o arquivo da B3 uma vez por mês e tudo se atualiza; IR que "bate com a planilha" | Precisa subir arquivo manualmente; interface de planilha |

## 3. Dores que se repetem (o que as pessoas cobram)

| # | Dor | Evidência | Peso |
|---|---|---|---|
| D1 | **Preço médio errado em eventos** (bonificação, subscrição, desdobramento) | Status Invest, Investidor10 e Kinvo, no Reclame Aqui e no Reddit | Alto: estraga rentabilidade e IR |
| D2 | **Importação que duplica, some ou atrasa** (B3 e Open Finance) | Kinvo e Status Invest no Reclame Aqui; "importação nunca funciona direito" | Alto |
| D3 | **Não dá para corrigir o erro da importação** | "Os outros sempre distorceram algo e não é possível corrigir" | Alto: é o que manda gente de volta à planilha |
| D4 | **Exterior mal suportado**: moeda, ETF de outros países, bonds, IR retido | Gorila; e as próprias abas EUA da planilha | Médio-alto para quem investe fora |
| D5 | **Privacidade**: carteira inteira no servidor de terceiros | Tópico de 2026 no Reddit; usuário que apagou a conta e voltou ao Excel | Médio, e é diferencial de posicionamento |
| D6 | **Recursos grátis que passam a ser cobrados** | TradeMap, Kinvo | Médio |
| D7 | **Falta rendimento por período comparável** e renda fixa por vencimento | Gorila, Kinvo | Médio |
| D8 | **Nenhum app compara a carteira com uma carteira recomendada** nem diz onde aportar | Não encontrei em nenhum consolidador de varejo; só alerta de preço-alvo | Alto para quem segue research, e é o que a planilha faz |

Resumo: o mercado tem muita **integração** e pouca **confiança no número**. Quem desiste dos apps volta à
planilha porque nela o número é dele e dá para corrigir.

## 4. O que a planilha já tem e os apps não têm

- **Carteira recomendada ao lado da real**: ranking, setor, preço de entrada, preço-teto e "% até o teto" (aba CARTEIRAS).
- **Quantidade ideal e aporte**: cálculo de lotes inteiros pela carteira ideal (há até Solver configurado).
- **Meta de renda passiva** e de patrimônio, com progresso.
- **Yield on cost por ano** e "capacidade" de dividendos por ativo.
- **Dividendos dos EUA com os 30% retidos e câmbio do dia** (DIV RECEB USA).
- **IR de swing trade mensal** com a regra de isenção de R$ 20 mil.
- **Day trade** com resultado líquido e dias operados.

É a lógica de um investidor que segue uma estratégia, não só de quem quer ver o saldo.

## 5. O que podemos criar que ninguém tem

| # | Ideia | Resolve |
|---|---|---|
| N1 | **Livro-razão auditável.** Toda posição sai de lançamentos; cada número mostra "de onde veio"; a correção manual nunca é sobrescrita pela importação | D2, D3 |
| N2 | **Motor de eventos corporativos correto e testado.** Bonificação pelo custo informado pela empresa, subscrição pelo valor pago, desdobramento, grupamento; testes automáticos com casos reais | D1 |
| N3 | **Privacidade em primeiro lugar.** Dados no seu computador; entrada pelo arquivo da B3, sem dar senha a ninguém | D5 |
| N4 | **Carteira-modelo genérica.** Você cadastra qualquer carteira recomendada (Suno, outra casa ou a sua) com pesos e tetos; o app mostra aderência e margem até o teto | D8 |
| N5 | **"Onde aporto este mês?"** Informa o valor, recebe a sugestão em lotes inteiros, respeitando teto e peso-alvo | D8 |
| N6 | **Histórico de recomendações.** Quando a casa muda o teto ou troca um ativo, fica registrado; dá para medir "se eu tivesse seguido à risca" × "o que eu fiz" | Ninguém faz |
| N7 | **Projeção da renda passiva.** "No ritmo atual, chego à minha meta de renda em…" | Meta da planilha, automatizada |
| N8 | **Exterior de verdade.** Moeda original + real pela PTAX da data, IR retido, apuração anual (regras do exterior mudaram em 2024; confirmar na fase de IR) | D4 |
| N9 | **Fechamento mensal de IR.** DARF de swing e day trade, compensação de prejuízo, relatório para a declaração | D1, IR |
| N10 | **IA sobre os seus dados.** Perguntas em linguagem natural; leitura do PDF do relatório da casa para preencher a carteira-modelo (uso pessoal) | Gorila tem a 1ª parte; ninguém tem a 2ª |

**Cuidado com N4, N6 e N10:** o conteúdo da Suno é pago. No uso pessoal, tudo bem. Num produto vendido, o app
nunca traz carteiras de casas de research prontas: cada usuário lança as que assina.

## 6. Princípios do produto (propostos)

1. **O número tem que bater com a B3.** Confiança antes de gráfico bonito.
2. **Tudo é corrigível e rastreável.**
3. **Seus dados são seus** (local primeiro, exportável).
4. **Feito para quem segue estratégia**, não para trader.
5. **Pequeno e certo antes de grande e frágil.**

## 7. Escopo proposto

**MVP (uso pessoal de Thiago):** lançamentos manuais e pelo arquivo da B3; posição e preço médio corretos
(incluindo eventos); proventos; cotações automáticas; carteira-modelo com teto; aporte do mês; meta de
renda passiva; dashboard.

**Depois do MVP:** exterior completo (N8), IR mensal (N9), histórico de recomendações (N6), IA (N10).

**Fora por enquanto:** Open Finance, vários usuários, app de celular, cobrança.

## 8. Próximos passos do método

1. **02-estrutura.md**: mapa das abas da v1, a pergunta que cada uma responde e o que fica fora.
2. **03-prd.md**: conteúdo de cada aba (personas, histórias com critérios de aceite, métricas de sucesso).
3. **04-design-system.md**: base (cores, fontes, espaçamento), componentes e tela-exemplo, antes de qualquer tela.
4. **05-arquitetura.md**: modelo de dados, pilha de tecnologia e registros de decisão (ADR).
5. Entregas pequenas, **uma aba por vez**, cada uma ligada a um módulo do curso, com commit e post no GitHub.

Regras de criação (aprendidas na aula de Claude Design da Asimov, 01/12): planejar no chat antes de
construir; dizer o que **não** queremos, não só o que queremos; design system primeiro; um pedido
(uma aba) por vez; corrigir pelo design system, nunca editando uma peça solta.

## Fontes

- Kinvo Premium: https://suporte.kinvo.com.br/articles/a600c0d8-be33-4eb3-993e-501b791ab731
- Reclame Aqui Kinvo: [integração B3](https://www.reclameaqui.com.br/kinvo/problemas-de-integracao-com-a-b3_29nhL_Inn3O4N-mA/), [preço médio errado](https://www.reclameaqui.com.br/kinvo/chamado-3033-ainda-sem-solucao-preco-medio-errado_oDyhkF71iBHYPv2Q/), [importação errada](https://www.reclameaqui.com.br/kinvo/importacao-errada-da-b3-e-pessimo-suporte_MlyPRlCvjf9cIc4w/)
- Reclame Aqui Status Invest: [preço médio após bonificação](https://www.reclameaqui.com.br/status-invest/preco-medio-errado-apos-bonificacao_ZTVGxryp3v0LeEv5/), [ativos duplicados](https://www.reclameaqui.com.br/status-invest/falha-na-integracao-com-a-b3-ativos-duplicados-e-dados-incorretos-na-carteira-de-investimentos_w_4ekzEXlKOFLsix/), [valores errados](https://www.reclameaqui.com.br/status-invest/valores-errados-desatualizado_hAA7Rlx4p4Ic9SQO/)
- Gorila: [GorilaVIEW](https://gorila.com.br/blog/conheca-o-novo-gorilaview), [novidades](https://gorila.com.br/blog/category/novidades)
- Investidor10: [gerenciador](https://investidor10.com.br/conteudo/gerenciador-de-carteira-de-investimentos-investidor10-como-funciona-e-quais-recursos-oferece-121429/), [comparativo 2026](https://investidor10.com.br/conteudo/ferramentas-controle-de-investimento/)
- B3: [Área do Investidor](https://www.b3.com.br/pt_br/produtos-e-servicos/central-depositaria/canal-com-investidores/area-do-investidor/)
- Reddit r/investimentos: [controle carteira (2024)](https://www.reddit.com/r/investimentos/comments/1bomkuu/controle_carteira/), [privacidade (2026)](https://www.reddit.com/r/investimentos/comments/1qqg1od/preocupa%C3%A7%C3%A3o_com_privacidade_ao_usar_agregadores/), [app consolidador (2026)](https://www.reddit.com/r/investimentos/comments/1tt6gje/app_consolidador_de_investimentos/), [acompanhar carteira (2024)](https://www.reddit.com/r/investimentos/comments/1eqf22o/app_acompanhar_a_carteira_de_investimento/)
- Tecnoblog (2022, peso menor): https://tecnoblog.net/comunidade/t/agregadores-de-investimentos-qual-o-melhor/65254
