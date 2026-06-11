# Parecer Técnico-Científico sobre o Projeto 13870

## 1. Identificação

Objeto avaliado: Projeto "Aprendizado Estatístico aplicado ao Comércio Internacional de Lagosta".

Edital: Mulheres na Pesquisa 2026/2027 (PIBIC-Mulheres), Edital nº 05/2026, Universidade Federal do Ceará.

Data do parecer: 11 de junho de 2026.

## 2. Síntese do Objeto

O projeto propõe analisar dados de exportação e de ingresso em empresas referentes às espécies *Panulirus argus* e *Panulirus laevicauda*, integrando-os a informações institucionais do CPG Lagosta. O objetivo é produzir subsídios estatísticos para o monitoramento da pescaria brasileira de lagosta em contexto de limitação de dados oficiais.

## 3. Análise Fundamentada

No critério de mérito acadêmico e relevância aplicada, o projeto apresenta objeto pertinente e bem delimitado. A evidência principal é a lacuna de estatísticas pesqueiras nacionais contínuas desde 2007, associada ao uso de séries comerciais preliminares para 2005-2024. Soma-se a isso a importância econômica da pescaria: segundo informações do FIP da lagosta brasileira coordenado pelo CeDePesca, a atividade exporta principalmente para os Estados Unidos, movimenta em média cerca de US$ 60 milhões por ano e sustenta a renda de mais de 15 mil pescadores. Isso fortalece a justificativa científica e institucional da proposta. Recomenda-se manter o foco em subsídios estatísticos ao monitoramento, evitando apresentar os resultados como avaliação definitiva de estoque.

No critério de adequação metodológica, o projeto prevê etapas coerentes: revisão de literatura, padronização dos dados, análise exploratória, séries temporais, análise das atas do CPG Lagosta e aplicação de CMSY/catch-MSY. Essa estrutura é compatível com os objetivos e com um cronograma de 12 meses. O ponto crítico é o uso de venda, exportação ou ingresso em empresas como proxy de captura. Em Froese et al., o parâmetro `C_t` corresponde à captura no ano `t` (*catch in year t*), isto é, à remoção anual do estoque pela pesca, não ao volume comercializado. Essa diferença pode afetar a validade das inferências, pois dados comerciais são influenciados por mercado interno, preços, estoques empresariais, defasagens, processamento, pesca não reportada, descartes e conversões entre peso vivo, cauda e produto processado. Recomenda-se explicitar essa limitação e tratar a série comercial como proxy indireta de `C_t`.

No critério de robustez analítica, a principal recomendação é incluir uma validação retrospectiva da proxy comercial. A evidência disponível é que existem dados oficiais de pesca anteriores a 2007, período em que seria possível comparar captura ou desembarque com venda/exportação/ingresso em empresas. Essa comparação permitiria avaliar se a proxy preserva tendências, sazonalidade, defasagens e quebras observadas em `C_t`. Recomenda-se testar correlações, razões exportação/captura, regressões com defasagens e sensibilidade por espécie e tipo de produto antes da aplicação dos modelos de avaliação de estoque.

No critério de viabilidade, o projeto é exequível, mas depende da disponibilidade e qualidade dos dados do CeDePesca e das empresas parceiras. Essa dependência importa porque período coberto, granularidade temporal, unidade de medida, cobertura por espécie e fatores de conversão condicionam diretamente a validade dos resultados. Recomenda-se detalhar essas características da base, definir critérios para codificação dos eventos do CPG Lagosta e explicitar a análise de sensibilidade do CMSY/catch-MSY.

## 4. Conclusão

O parecer é favorável à aprovação do projeto, com recomendações de aprimoramento metodológico. A proposta é relevante, viável e bem alinhada a uma demanda concreta da gestão pesqueira. A aprovação é recomendada desde que os resultados sejam apresentados como subsídios estatísticos e que a proxy comercial de `C_t` seja validada, discutida e interpretada com cautela.
