# 03 – Amostra: incorporadoras e construtoras com registro na CVM e B3

> **Atenção:** a lista abaixo é um **ponto de partida** montado a partir de buscas e de conhecimento geral do setor. Os tickers e a situação de cada empresa (listada, deslistada, em recuperação judicial) **precisam ser conferidos** na B3 ("Empresas Listadas") e no cadastro da CVM antes de virarem amostra. A classificação oficial é: setor **Consumo Cíclico** › subsetor **Construção Civil** › segmento **Incorporações** (B3).
>
> Índice de referência do setor: **IMOB** (Índice Imobiliário da B3).

## Grupo 1 – Incorporadoras listadas e ativas (núcleo da amostra)

| Empresa | Ticker | Foco principal | Observação |
|---|---|---|---|
| Cyrela Brazil Realty | CYRE3 | média/alta renda | maior do setor; IPO em 2005 |
| MRV Engenharia | MRVE3 | baixa renda (MCMV) | |
| Even Construtora | EVEN3 | média/alta renda (SP/RS) | |
| EZTec | EZTC3 | média/alta (SP) | |
| Helbor | HBOR3 | média/alta | |
| Trisul | TRIS3 | média (SP) | |
| Tecnisa | TCSA3 | média/alta (SP) | |
| Direcional Engenharia | DIRR3 | baixa renda (MCMV) | atuação no Norte **[conferir se atua no Pará]** |
| Construtora Tenda | TEND3 | baixa renda (MCMV) | cisão da Gafisa (2017) |
| Cury | CURY3 | baixa renda | IPO em 2020 |
| Plano & Plano | PLPL3 | baixa renda | IPO em 2020 |
| Lavvi | LAVV3 | média/alta (SP) | IPO em 2020 |
| Mitre Realty | MTRE3 | média (SP) | IPO em 2020 |
| Melnick | MELK3 | média/alta (RS) | IPO em 2020 |
| Moura Dubeux | MDNE3 | média/alta (Nordeste) | IPO em 2020; interessante pelo contexto regional |
| JHSF | JHSF3 | alta renda + shoppings | atividade mista (cuidado na comparação) |
| Gafisa | GFSA3 | média/alta | histórico de crise |
| Alphaville | AVLL3 | loteamentos | loteamento ≠ incorporação (Lei 6.766/79) |
| RNI (ex-Rodobens) | RDNI3 | média/baixa, interior | **[conferir situação]** |
| Construtora Adolpho Lindenberg | CALI3 | alta (SP) | pequena |

## Grupo 2 – Empresas que saíram, quebraram ou estão em recuperação (importantes contra o viés de sobrevivência)

| Empresa | Ticker (histórico) | Observação **[conferir]** |
|---|---|---|
| PDG Realty | PDGR3 | foi a maior do setor; recuperação judicial a partir de 2017 |
| Rossi Residencial | RSID3 | crise a partir de 2014–2015 |
| Viver Incorporadora | VIVR3 | recuperação judicial |
| João Fortes Engenharia | JFEN3 | recuperação judicial |
| Brookfield Incorporações | BISA3 | fechou o capital (~2014) |
| CR2 Empreendimentos | CRDE3 | pequena |

## Grupo 3 – Registradas na CVM, mas sem ações negociadas

Algumas incorporadoras têm registro na CVM (categoria A) para emitir dívida (debêntures, CRI) e publicam demonstrações contábeis, **mas não têm ações negociadas**. Exemplo: **Patrimar Engenharia** (registrada na categoria A desde nov./2020, segundo documento da CVM). Para esses casos:

- **servem** para estudos que usam só dados contábeis (indicadores, qualidade dos lucros, notas explicativas, PAA);
- **não servem** para estudos de mercado (preço da ação, *value relevance*, retorno anormal).

## Ideias de recorte da amostra

1. **Por renda:** baixa renda/MCMV (MRV, Tenda, Direcional, Cury, Plano & Plano) × média/alta renda (Cyrela, EZTec, Even, Lavvi, Mitre…). É o desenho natural para estudar o **MCMV** como "tratamento".
2. **Por região:** atuação no **Norte/Nordeste** (Direcional, Moura Dubeux, MRV) × Sudeste/Sul, o que ajuda na aderência ao "contexto local" do programa da UFPA.
3. **Grupo de controle para diferenças em diferenças:**
   - empresas de **outros setores** da B3 sem contratos de longo prazo;
   - **construtoras de obras públicas/infraestrutura** (contratos de construção, que também usam reconhecimento ao longo do tempo, mas não são incorporação);
   - **incorporadoras estrangeiras** em IFRS que adotam a entrega das chaves (por exemplo, Europa e Ásia), o que é complexo, mas bastante original.
4. **Incorporadoras fechadas de Belém/PA:** não publicam demonstrações. Seria preciso entrevista, questionário ou estudo de caso, o que é viável para você como consultor contábil e se encaixa no "Organizações Locais".

## Fontes de dados (ver também `dados/README.md`)

- **CVM – Portal de Dados Abertos** (DFP anual e ITR trimestral, em CSV, desde ~2010): <https://dados.cvm.gov.br>
- **B3 – Empresas listadas** e composição do IMOB: <https://www.b3.com.br>
- **Relações com Investidores** de cada empresa: prévias operacionais (lançamentos, vendas, VSO, **distratos**, *landbank*), que **não estão** nas demonstrações e são muito ricas
- **Economatica / Refinitiv / Capital IQ**: dados antes de 2010 e preços (verificar acesso pela biblioteca da UFPA)
- **ABRAINC** (indicadores setoriais) e **CBIC** (dados da construção civil)
