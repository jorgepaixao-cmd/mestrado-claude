# 01 – Ideia inicial (registro e primeira lapidação)

## A ideia como chegou

> Levantar os marcos regulatórios da incorporação imobiliária e estudar **cinco anos antes e cinco anos depois** de cada marco, para observar os efeitos nas empresas listadas na B3 com essa atividade (ex.: Cyrela). Exemplo de marco: CPC 47 (Receita de Contrato com Cliente), que substituiu o CPC 30. Pergunta de fundo: se o marco mudou as demonstrações contábeis, o que isso mudou para os investidores e para a própria organização?

É uma boa ideia de partida, porque:

- tem um **evento claro** (a mudança da norma), o que permite comparar antes e depois;
- o setor é **muito particular** na contabilidade (receita ao longo da obra, distratos, permutas, patrimônio de afetação, RET), e isso dá assunto;
- os dados das companhias abertas são **públicos e gratuitos** (CVM).

## Ajustes conceituais importantes (antes de seguir)

Há três pontos em que a ideia, como foi formulada, precisa de correção. Isso não é crítica: é exatamente o tipo de coisa que a banca pergunta.

### 1. O CPC 47 não "matou" o POC nas incorporadoras brasileiras

- O CPC 47 (IFRS 15) entrou em vigor em **1º/01/2018** e revogou o CPC 30 (Receitas), o CPC 17 (Contratos de Construção) e as interpretações ligadas a eles, inclusive a ICPC 02.
- Havia a expectativa de que as incorporadoras tivessem de passar a reconhecer a receita **na entrega das chaves** (reconhecimento "em um momento"). Uma decisão de agenda do IFRS Interpretations Committee, de 2018, apontava nessa direção para contratos de outros países **[conferir o texto da decisão]**.
- No Brasil, a CVM emitiu o **Ofício-Circular CVM/SNC/SEP nº 02/2018** (12/12/2018), que, na prática, permitiu continuar com o **POC** (*percentage of completion*, reconhecimento ao longo do tempo) para as unidades vendidas em construção, desde que a análise dos contratos sustentasse isso.
- Consequência: **o efeito do CPC 47 no momento do reconhecimento da receita foi menor do que se esperava.** Os estudos já feitos com as primeiras demonstrações em CPC 47 relatam pouca mudança (ver `04-revisao-de-literatura.md`). Os efeitos que aparecem estão em outros pontos:
  - tratamento dos **distratos** (estorno de receita, provisão), junto com o CPC 48 (IFRS 9), que também entrou em 2018 e mudou a perda esperada de recebíveis;
  - **custos de obtenção do contrato** (comissões de corretagem), ativados e apropriados ao resultado;
  - **componente de financiamento significativo** (ajuste a valor presente das vendas a prazo);
  - **permutas físicas** (terreno trocado por unidades), mensuradas a valor justo;
  - **divulgação** (notas explicativas mais extensas).

**Isso não mata a ideia, mas a redireciona:** a pergunta deixa de ser "o CPC 47 mudou a receita?" e passa a ser algo como "o pacote regulatório de 2018 (CPC 47 + CPC 48 + Ofício CVM 02/2018 + Lei do Distrato) mudou o quê, e para quem?".

### 2. O marco mais "dramático" foi o de 2009/2010, e não o de 2018

- Em 2009 veio a **ICPC 02** (tradução do IFRIC 15), que, se aplicada como no exterior, levaria ao reconhecimento **na entrega das chaves**.
- Em dezembro de 2010, o CPC emitiu a **OCPC 04**, interpretando que os contratos brasileiros transferem riscos e benefícios de forma contínua, o que **manteve o POC**.
- Isso foi uma "jabuticaba" contábil: os auditores passaram a incluir um **parágrafo de ênfase** nos relatórios de auditoria das incorporadoras, porque o Brasil aplicava a norma internacional de um jeito diferente do resto do mundo (o IBRACON orientou os auditores nesse sentido) **[conferir os comunicados técnicos do IBRACON]**.
- Há uma dissertação da FIPECAFI (Thiago Rafael de Oliveira Mandu) que investiga se essas normas foram **influenciadas pelas próprias empresas reguladas** (*lobbying*): é um ângulo muito interessante (ver literatura).

### 3. Ajuste na mecânica contábil descrita

A descrição "débito clientes / crédito receita diferida, e quando há o recebimento baixa-se a receita diferida contra a receita" mistura duas coisas:

- **Antes de 2008**, a Lei 6.404/76 tinha o grupo **Resultados de Exercícios Futuros (REF)**, e parte do setor registrava ali o resultado de vendas a apropriar. A Lei 11.638/2007 e a MP 449/2008 (convertida na Lei 11.941/2009) **extinguiram o REF**.
- No **POC**, a receita **não é reconhecida pelo recebimento** do cliente. Ela é reconhecida pelo **percentual de custo incorrido** da obra (custo incorrido ÷ custo orçado total), aplicado sobre as unidades vendidas. O recebimento afeta o caixa e o saldo de clientes, não a receita.
  - Se o cliente pagou mais do que a receita reconhecida, a diferença vai para **adiantamentos de clientes** (passivo).
  - A receita ainda não reconhecida das unidades vendidas aparece em **nota explicativa** ("resultado de vendas de imóveis a apropriar" ou *backlog*), não no balanço.
- O **critério de caixa** é o que vale na **tributação** (lucro presumido, RET e, no lucro real, a opção pelo diferimento das vendas a prazo). Essa diferença entre o contábil (POC) e o fiscal (caixa) gera **tributos diferidos**, o que é, aliás, outro tema possível de pesquisa.

## Fragilidades do desenho "5 anos antes e 5 depois" (e como tratar)

| Problema | Por que importa | Tratamento possível |
|---|---|---|
| Amostra pequena (≈ 15 a 30 empresas) | pouco poder estatístico | usar dados trimestrais (ITR), o que multiplica as observações por 4; métodos não paramétricos; estudo de casos múltiplos |
| Outros eventos na mesma janela (crise de 2008, recessão de 2014–2016, pandemia em 2020, ciclo da Selic, MCMV) | você pode atribuir à norma um efeito que foi da economia | **grupo de controle** (diferenças em diferenças), variáveis de controle macroeconômicas |
| Muitos IPOs em 2006–2007 | para o marco de 2010, há só 3 ou 4 anos "antes" | janelas assimétricas ou dados trimestrais |
| Os dados abertos da CVM começam por volta de 2010 | o período antes de 2010 exige outra fonte | Economatica (biblioteca da UFPA?), coleta manual nos PDFs |
| Empresas que fecharam capital ou quebraram (PDG, Rossi, Viver, João Fortes, Gafisa…) | viés de sobrevivência se você as excluir | manter na amostra enquanto existirem (painel desbalanceado) |

## Como a pergunta poderia ficar (primeiras versões)

- *"Quais foram os efeitos contábeis e informacionais do pacote regulatório de 2018 (CPC 47/CPC 48, Ofício-Circular CVM 02/2018 e Lei 13.786/2018) nas incorporadoras listadas na B3?"*
- *"A manutenção do POC por orientação local (OCPC 04/2010 e Ofício CVM 02/2018) afetou a qualidade da informação contábil das incorporadoras brasileiras?"*
- *"Como os marcos regulatórios da incorporação imobiliária (2004–2025) alteraram os indicadores econômico-financeiros, a qualidade dos lucros e a relevância da informação contábil das incorporadoras de capital aberto?"* (a mais ampla, fiel à ideia original; o risco é ficar descritiva demais)

Continue em [`05-ideias-de-pesquisa.md`](05-ideias-de-pesquisa.md) para ver alternativas e em [`07-aderencia-ao-programa.md`](07-aderencia-ao-programa.md) antes de decidir.
