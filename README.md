# Fassio Invest

Case principal do meu portfólio de análise de dados: a construção, do zero, de um produto de acompanhamento de investimentos.

O **Fassio Invest** nasce como um dashboard no Power BI e evolui, ao longo do curso de Analista de Dados da Hashtag Treinamentos, até um MVP — aplicando Excel, Power Query, DAX, SQL, Python e inteligência artificial (Claude e Grok). Este repositório documenta o processo de criação, as decisões de modelagem e a aplicação das habilidades pedidas com frequência em vagas de dados.

A estrutura de telas e o detalhamento das funcionalidades ainda estão em definição. O que está abaixo é o recorte do produto e o roteiro de fases, em alto nível.

## O que o produto pretende cobrir

Acompanhamento de investimentos para quem opera em:

- Renda variável no Brasil e nos Estados Unidos (ações, FIIs e ETFs)
- Renda fixa (incluindo Tesouro Direto)
- Fundos de investimento

O projeto começa do zero, sem histórico de operações pessoais. Qualquer dado usado aqui para demonstração é fictício ou público. Dados reais de carteira não entram neste repositório.

Um possível desdobramento futuro é transformar o dashboard em aplicativo ou SaaS. Isso fica para um segundo momento, depois do MVP.

## Por que este case

Em vez de exercícios isolados, o portfólio acompanha um único produto de ponta a ponta: ingestão e modelagem, indicadores, automação de cotações e um MVP usável. A ideia é mostrar, com um caso concreto do mercado financeiro, proficiência no que costuma ser pedido em vagas de análise de dados.

## Método e documentos

Antes de construir, o produto passa por quatro documentos, em [`docs/`](docs/):

1. [Descoberta](docs/01-descoberta.md): benchmark de Kinvo, Gorila, Investidor10, Status Invest e B3; dores do mercado; o que ninguém faz.
2. [Estrutura da versão 1](docs/02-estrutura.md): a dor principal, as abas e a pergunta que cada uma responde, o que fica para depois.
3. PRD: conteúdo de cada aba, histórias e critérios de aceite *(próximo)*.
4. Design system e arquitetura: regras visuais, modelo de dados e decisões técnicas.

Depois disso, a construção é feita uma tela por vez.

## Status

**Em construção.** As pastas de entrega, o modelo de dados e os painéis entram aqui conforme cada fase for concluída.

## Roteiro de fases

1. **Modelagem e Excel / Power Query** — desenho do modelo (ativos, lotes, eventos, cotações, câmbio e índices), planilha organizada e consultas de dados.
2. **Power BI e DAX** — dashboard interativo, medidas de posição, rentabilidade e indicadores de carteira.
3. **SQL** — persistência e consultas do modelo em banco, com dados de demonstração.
4. **Python** — automação de cotações e de séries públicas (câmbio, juros, preços de referência).
5. **Inteligência artificial** — apoio à análise, à documentação e à evolução do produto (Claude e Grok).
6. **MVP** — primeira versão usável do Fassio Invest, pronta para ser apresentada e iterada.

## Ferramentas

- **Excel** e **Power Query**
- **Power BI** (modelagem e DAX)
- **SQL**
- **Python**
- **IA** aplicada a dados e ao processo de construção (Claude e Grok)

## Como o repositório é organizado

Cada entrega fica em [`projetos/`](projetos/), em uma pasta própria, com:

- **Objetivo**: o que aquela etapa resolve
- **Dados**: fonte, recorte e data da extração (apenas dados fictícios ou públicos)
- **Solução**: modelo, consultas, medidas ou scripts
- **Resultado**: prints ou artefatos
- **O que aprendi**

## Fontes de dados (previstas)

As fontes definitivas serão escolhidas e testadas ao longo do projeto. Entre as opções em avaliação:

- Cotações de renda variável no Brasil e nos EUA (APIs e bibliotecas gratuitas, com histórico armazenado localmente)
- [SGS do Banco Central](https://www3.bcb.gov.br/sgspub/) e [Dados Abertos do BCB](https://dadosabertos.bcb.gov.br/) — por exemplo PTAX, Selic e CDI
- [Tesouro Transparente](https://www.tesourotransparente.gov.br/temas/divida-publica-federal/tesouro-direto) — preços e taxas do Tesouro Direto
- [Dados Abertos da CVM](https://dados.cvm.gov.br/dataset/fi-doc-inf_diario) — cotas de fundos (informe diário)

## Sobre mim

Sou formado em Marketing e estou fazendo a transição de carreira para **Análise de Dados no setor financeiro**. Tenho as certificações **ANBIMA CPA, CPRO-I e CPRO-R** e concluí o **Programa de Formação PJ da B7 Business School**, com base em produtos financeiros, crédito e regulação.

Áreas de interesse: crédito e risco, CRM e inteligência de clientes, e análise de investimentos.
