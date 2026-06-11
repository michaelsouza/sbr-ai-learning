Universidade Federal do Ceará
Pró-Reitoria de Pesquisa e Pós-Graduação
Mulheres na Pesquisa 2026/2027 (PIBIC-Mulheres) - Edital N° 05/2026

Aprendizado Estatístico aplicado ao Comércio Internacional de
Lagosta

Possui Financiamento? Não
Alguma ferramenta de Inteligência Artificial foi utilizada na produção do texto? Sim
De que forma? Revisão de Texto, Formatação do Texto

Resumo

Este projeto propõe aprofundar a análise do comércio internacional de lagosta no Brasil por meio da aplicação de métodos estatísticos, integrando dados comerciais, institucionais e elementos relacionados à dinâmica dos estoques pesqueiros das espécies Panulirus argus e Panulirus laevicauda.

A pesquisa parte da constatação de que, na ausência de um sistema nacional abrangente de estatísticas pesqueiras, os dados de exportação e ingresso nas empresas têm sido amplamente utilizados como proxy de abundância, ainda que sujeitos a influências econômicas e logísticas. Nesse contexto, o projeto incorpora registros mensais e anuais de exportação provenientes do Centro Desarrollo y Pesca Sustentable (CeDePesca) e suas empresas parceiras, permitindo análises mais refinadas da dinâmica temporal e sazonal das exportações.

Adicionalmente, serão analisadas as atas das reuniões ordinárias do Comitê Permanente de Gestão da Pesca das Lagostas (CPG Lagosta), com o objetivo de identificar eventos regulatórios, mudanças institucionais e elementos relevantes para a interpretação dos padrões observados nas séries de dados.

A metodologia envolve etapas de organização e padronização dos dados, análise exploratória, modelagem de séries temporais e aplicação de métodos de avaliação de estoques para dados limitados, com destaque para o método CMSY/catch-MSY, operacionalizado com apoio do pacote fishmethods no ambiente R.

Espera-se produzir subsídios estatísticos à avaliação e ao monitoramento dos estoques, contribuindo para o entendimento integrado entre comércio, gestão pesqueira e disponibilidade do recurso, além de promover a formação da bolsista em Estatística em análise de dados complexos e pesquisa aplicada. O projeto também reforça a importância das parcerias multissetoriais entre universidade, ONGs, exportadores e pescadores, articulando esforços para avançar no cumprimento de metas dos Objetivos de Desenvolvimento Sustentável, especialmente o ODS 14-Vida na Água

1. Introdução

A lagosta constitui um dos principais produtos da pauta exportadora pesqueira brasileira, com forte

---

relevância econômica para a região Nordeste. Apesar disso, o país não dispõe, desde 2007, de um sistema nacional abrangente de estatísticas pesqueiras, o que limita o monitoramento direto da atividade e impõe o uso de dados indiretos, como exportações e registros comerciais, para inferências sobre a dinâmica do recurso.

Essa estratégia metodológica, embora necessária, apresenta limitações importantes. Os volumes exportados refletem não a disponibilidade biológica, mas fatores econômicos, como preços internacionais, demanda externa e condições logísticas, não incorporando o mercado interno. Andrade (2015), ao utilizar séries históricas de desembarque e exportação, já destacava que a interpretação desses dados como proxy de abundância deve ser feita com cautela, uma vez que diferentes forças podem influenciar simultaneamente o comportamento observado.

No mesmo sentido, Aragão e Cintra (2018) concentraram-se em dados de captura e amostras biológicas, evidenciando a importância de incorporar informações estruturais da população na análise do estoque. Já Cruz et al. (2020), ao discutir avaliações em diferentes regiões, ressaltam que abordagens baseadas em parâmetros globais podem não capturar adequadamente as especificidades locais da pescaria, reforçando a necessidade de análises contextualizadas.

No Brasil, parte significativa dos avanços recentes na organização das informações sobre a pescaria da lagosta tem ocorrido por meio de iniciativas como o Fishery Improvement Project (FIP), conduzido com participação do Centro Desarrollo y Pesca Sustentable (CeDePesca), que articula atores da cadeia produtiva e promove melhorias na rastreabilidade e no monitoramento da atividade.

Paralelamente, a gestão da pescaria é conduzida no âmbito do Comitê Permanente de Gestão da Pesca e do Uso Sustentável das Lagostas (CPG Lagosta), cujas atas registram discussões técnicas, divergências entre atores e decisões sobre instrumentos de ordenamento, como cotas e períodos de defeso. Esses documentos constituem uma fonte relevante para compreender o contexto institucional em que os dados são produzidos e interpretados.

Diante desse cenário, este projeto propõe integrar dados de exportação e ingresso nas empresas com técnicas estatísticas e elementos da avaliação de estoques, buscando produzir subsídios estatísticos à avaliação e ao monitoramento dos estoques de Panulirus argus e Panulirus laevicauda. A proposta não se configura como uma avaliação completa de estoque, mas como uma abordagem complementar, alinhada a métodos para dados limitados, conforme discutido por Froese et al. (2017), que enfatizam o uso de séries de captura e parâmetros de resiliência na ausência de dados completos.

## 2. Perguntas de Partida

1. Quais padrões temporais e sazonais podem ser identificados nos registros de exportação e de ingresso nas empresas de Panulirus argus e Panulirus laevicauda, considerando espécie, tipo de produto e mercado de destino?
2. Em que medida variações observadas nas séries comerciais podem estar associadas a fatores institucionais e regulatórios, como defeso, definição de cotas e mudanças discutidas no âmbito do CPG Lagosta?
3. Métodos estatísticos aplicados a séries temporais e abordagens de avaliação de estoques para dados limitados podem produzir subsídios úteis ao monitoramento da pescaria de lagosta no Brasil?

---

4. A integração entre dados comerciais, registros institucionais e métodos quantitativos permite identificar sinais consistentes com mudanças na disponibilidade relativa do recurso ao longo do tempo?

5. Quais são os principais limites e potencialidades do uso de dados de exportação e ingresso nas empresas como fonte de informação para o acompanhamento da dinâmica da pescaria?

## 3. Hipóteses

1. As séries de exportação e de ingresso nas empresas apresentam padrões sazonais identificáveis, influenciados tanto pela dinâmica comercial quanto por marcos do ordenamento pesqueiro.

2. Eventos regulatórios e institucionais discutidos no âmbito do CPG Lagosta estão associados a mudanças observáveis no comportamento das séries ao longo do tempo.

3. Métodos de séries temporais e abordagens de avaliação de estoques para dados limitados, como o CMSY/catch-MSY, podem gerar indicadores úteis para interpretar a dinâmica da pescaria, mesmo na ausência de um sistema nacional abrangente de estatísticas pesqueiras.

4. Embora os dados comerciais não representem diretamente a biomassa disponível, sua análise integrada com informações institucionais e conhecimento prévio sobre a pescaria pode produzir subsídios estatísticos relevantes ao monitoramento dos estoques.

5. A organização e padronização de registros mensais e anuais por espécie, produto, mercado, ano e mês tende a ampliar a capacidade analítica da base, permitindo uma leitura mais refinada da dinâmica temporal da atividade.

## 4. Objetivos

### Objetivo Geral

Analizar estatisticamente os dados de exportação e ingresso nas empresas de Panulirus argus e Panulirus laevicauda, integrando informações comerciais e institucionais, com vistas à geração de subsídios estatísticos à avaliação e ao monitoramento desses estoques pesqueiros.

### Objetivos Específicos

- Realizar revisão sistemática da literatura sobre parâmetros biológicos e métodos de avaliação de estoque aplicados à lagosta;
- Receber, organizar e padronizar os registros mensais e anuais provenientes do CeDePesca e suas empresas parceiras;
- Estruturar a base de dados considerando dimensões temporais, comerciais e sazonais, incluindo o defeso;
- Sistematizar e analisar as atas do CPG Lagosta, identificando eventos regulatórios e padrões de discussão;
- Aplicar técnicas de análise de séries temporais para caracterização das exportações;
- Investigar possíveis quebras estruturais associadas a eventos institucionais;
- Aplicar métodos de avaliação de estoques para dados limitados, como CMSY/catch-MSY;
- Produzir relatórios técnicos e material científico.

---

# 5. Materiais e Métodos

A metodologia será desenvolvida em etapas, integrando dados quantitativos e qualitativos.

1. Revisão sistemática da literatura

Inicialmente, será realizada uma revisão sistemática com foco em parâmetros biológicos e métodos de avaliação de estoques aplicados à lagosta. Serão priorizados estudos com aplicação ao contexto brasileiro ou a pescarias comparáveis, incluindo abordagens baseadas em modelos de produção, análise de população virtual e métodos bayesianos para dados limitados.

2. Organização e padronização dos dados

Serão coletados registros mensais e anuais de exportação e ingresso nas empresas das espécies Panulirus argus e P. laevicauda, obtidos junto ao Centro Desarrollo y Pesca Sustentable (CeDePesca) e suas empresas parceiras.

Os dados serão importados para o ambiente R e submetidos a procedimentos de limpeza, incluindo remoção de duplicatas, padronização de nomes, uniformização de formatos de data e tratamento de valores ausentes.

A base será estruturada por espécie, tipo de produto, mercado de destino, ano e mês, possibilitando a análise de efeitos sazonais.

3. Análise das atas das reuniões ordinárias do CPG Lagosta

Serão coletadas e sistematizadas as atas do CPG Lagosta disponíveis publicamente. A análise terá caráter qualitativo e buscará identificar eventos regulatórios, alterações em cotas, discussões sobre defeso e padrões recorrentes nas posições dos diferentes atores.

Essas informações serão utilizadas para contextualizar os resultados das análises quantitativas e auxiliar na interpretação de possíveis mudanças estruturais nas séries.

4. Análise estatística das séries

Serão realizadas análises descritivas e gráficas das séries de exportação, com foco na identificação de tendências, sazonalidade e mudanças ao longo do tempo.

Na sequência, serão ajustados modelos de séries temporais apropriados ao perfil dos dados, buscando capturar padrões persistentes e avaliar a presença de quebras estruturais. Também serão explorados indicadores derivados que permitam interpretar a relação entre exportações e disponibilidade relativa do recurso.

5. Métodos de avaliação de estoques para dados limitados

Como apoio à interpretação dos resultados, serão aplicados métodos de avaliação de estoques voltados a contextos com limitação de dados.

Nesse sentido, o método CMSY/catch-MSY será utilizado como referência, conforme abordagens propostas por Froese et al. (2017), que permitem estimar pontos de referência pesqueiros a partir de séries de captura e parâmetros de resiliência.

No ambiente R, será utilizado o pacote fishmethods, que disponibiliza funções para aplicação desse

---

tipo de abordagem. A utilização desses métodos será conduzida de forma criteriosa, com ênfase na interpretação dos resultados e na análise de sensibilidade, reconhecendo as limitações inerentes aos dados disponíveis.

## 6. Integração e comunicação

Os resultados das análises quantitativas e qualitativas serão integrados, permitindo uma leitura mais abrangente da dinâmica observada. Serão elaborados relatórios técnicos e material científico, destacando implicações para a gestão pesqueira e possibilidades de aprofundamento futuro.

## 6. Dados Preliminares

Os dados preliminares do projeto indicam a existência de um conjunto consistente de evidências empíricas que justificam a abordagem proposta, tanto do ponto de vista da disponibilidade de informações quanto da relevância do problema de pesquisa.

Em nível nacional, análises da balança comercial de pescado evidenciam um padrão estrutural de déficit ao longo do período de 2005 a 2024, resultado do crescimento das importações em ritmo superior ao das exportações. Esse comportamento sugere que, embora o Brasil possua potencial produtivo, sua inserção no comércio internacional de pescado é desigual entre produtos e segmentos, o que reforça a importância de análises desagregadas por espécie e tipo de produto.

Nesse contexto, a lagosta destaca-se como uma exceção relevante. Trata-se de um produto de alto valor agregado, com participação significativa nas exportações brasileiras de crustáceos. A análise das séries históricas indica que, mesmo diante de oscilações no valor FOB ao longo do tempo, a lagosta mantém presença constante na pauta exportadora, com preços unitários elevados em comparação a outros produtos do setor. Esse comportamento sugere uma relativa estabilidade da atividade exportadora associada a esse recurso, ainda que sujeita a variações de mercado.

A análise regional reforça essa interpretação. O estado do Ceará mantém, ao longo de toda a série histórica considerada (2005-2024), um superávit na balança comercial de pescado, consolidando-se como principal polo exportador do país. Esse desempenho está fortemente associado à produção de lagosta, além de outros produtos como atum e camarão. A persistência desse padrão ao longo do tempo indica a existência de uma estrutura produtiva e comercial relativamente consolidada, o que favorece a disponibilidade de dados e a consistência das análises.

Do ponto de vista da dinâmica temporal, observa-se que as exportações de lagosta apresentam variações ao longo dos diferentes períodos analisados, com mudanças tanto no valor total exportado quanto no preço por quilograma. Essas oscilações não parecem ser puramente aleatórias, mas sim associadas a fatores econômicos, institucionais e possivelmente biológicos, o que sugere a presença de estruturas subjacentes passíveis de modelagem estatística.

Adicionalmente, a classificação dos produtos segundo a Nomenclatura Comum do Mercosul, especialmente no código 0306, permite distinguir diferentes formas de comercialização da lagosta, como produto congelado, fresco ou processado. Essa diversidade de categorias amplia o potencial analítico da base de dados, permitindo investigações mais detalhadas sobre padrões de mercado e estratégias de exportação.

No cenário internacional, a relevância econômica do setor é evidenciada pela atuação de grandes exportadores, como o Canadá, que movimenta volumes expressivos no comércio global de lagosta. Esse contexto indica que o produto está inserido em um mercado competitivo e estruturado, o que

---

reforça a necessidade de análises que considerem não apenas a dimensão local, mas também o ambiente internacional.

Considerados em conjunto, esses elementos indicam que os dados disponíveis possuem características favoráveis à análise estatística, incluindo continuidade temporal, possibilidade de desagregação e relevância econômica. Ao mesmo tempo, evidenciam limitações importantes, especialmente no que se refere à ausência de dados diretos de esforço de pesca e biomassa, o que reforça a pertinência de abordagens voltadas a dados limitados.

Dessa forma, os dados preliminares não constituem ainda resultados analíticos consolidados, mas evidenciam a existência de uma base empírica consistente e de um problema de pesquisa bem delimitado. Esse cenário sustenta a viabilidade do projeto e justifica a aplicação de métodos estatísticos para gerar subsídios à avaliação e ao monitoramento da pescaria de lagosta no Brasil.

## 7. Referências Bibliográficas

ANDRADE, Humber A. Stock assessment of the red spiny lobster (Panulirus argus) caught in the tropical southwestern Atlantic. Latin American Journal of Aquatic Research, Valparaíso, v. 43, n. 1, p. 201-214, 2015. DOI: 10.3856/vol43-issue1-fulltext-17. Disponível em: https://www.scielo.cl/scielo.php?pid=S0718-560X2015000100017&amp;script=sci_abstract. Acesso em: 7 abr. 2026.

ARAGÃO, J. A. N.; CINTRA, I. H. A. Avaliação do estoque de lagosta vermelha Panulirus argus na costa brasileira. Arquivos de Ciências do Mar, Fortaleza, v. 51, n. 2, p. 7-26, 2018. Disponível em: https://repository.ufc.br/handle/riufc/42020. Acesso em: 7 abr. 2026.

BRASIL. Ministério da Pesca e Aquicultura. CPG Lagosta. Brasília, 2026. Disponível em: https://www.gov.br/mpa/pt-br/assuntos/pesca-amadora-e-esportiva/rede-pesca-brasil/comites-permanentes-de-gestao-cpgs/cpg-lagosta. Acesso em: 7 abr. 2026.

CEDEPESCA. Brazilian Lobster. [S. l.], 2026. Disponível em: https://cedepesca.net/prome/brazilian-lobster/. Acesso em: 7 abr. 2026.

FROESE, R.; DEMIREL, N.; CORO, G.; KLEISNER, K. M.; WINKER, H. Estimating fisheries reference points from catch and resilience. Fish and Fisheries, Hoboken, v. 18, n. 3, p. 506-526, 2017. DOI: 10.1111/faf.12190. Disponível em: https://doi.org/10.1111/faf.12190. Acesso em: 7 abr. 2026.

NELSON, Gary A. fishmethods: Fishery Science Methods and Models. Version 1.13-1. [S. l.]: CRAN, 2025. Disponível em: https://cran.r-project.org/package=fishmethods. Acesso em: 7 abr. 2026.

OCEANA BRASIL. Avaliação de estoque da lagosta-vermelha (Panulirus argus): análise sequencial de populações e dinâmica de biomassa. Brasília: Oceana Brasil, 2020. Disponível em: https://brasil.oceana.org/wp-content/uploads/sites/23/avaliacao_de_estoque_lagosta.pdf. Acesso em: 7 abr. 2026.

R CORE TEAM. R: a language and environment for statistical computing. Vienna: R Foundation for Statistical Computing, 2025. Disponível em: https://www.R-project.org/. Acesso em: 7 abr. 2026.

## 8. Plano de Atividades

---

|  Mês | Bolsista 1  |
| --- | --- |
|  1 | Revisão inicial da literatura sobre pesca da lagosta, comércio internacional e métodos estatísticos aplicados.  |
|  2 | Levantamento, recepção e organização preliminar dos dados de exportação e ingresso nas empresas.  |
|  3 | Limpeza, padronização e estruturação da base de dados no ambiente R.  |
|  4 | Análise exploratória dos dados, com construção de gráficos e estatísticas descritivas.  |
|  5 | Identificação e análise de padrões sazonais, com ênfase nos períodos de defeso.  |
|  6 | Estudo e aplicação inicial de métodos de séries temporais.  |
|  7 | Sistematização e análise das atas do CPG Lagosta.  |
|  8 | Integração entre resultados quantitativos e informações institucionais.  |
|  9 | Estudo e implementação do método CMSY/catch-MSY no ambiente R.  |
|  10 | Análise e interpretação dos resultados obtidos na avaliação para dados limitados.  |
|  11 | Elaboração do relatório parcial e preparação de material para apresentação.  |
|  12 | Redação do relatório final e consolidação dos resultados do projeto.  |