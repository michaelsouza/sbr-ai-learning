# Mission: Precondicionador SMLR

## Why
Aprender a descrição matemática do método SMLR para conseguir ler, explicar e manipular a formulação do precondicionador baseado em complemento de Schur, multicoloração de domínios e correções de baixo posto.

## Success looks like
- Explicar como o sistema original e reordenado por multicoloração é escrito em forma de blocos.
- Derivar os complementos de Schur locais usados no SMLR.
- Interpretar onde entram as correções de baixo posto e o que elas aproximam.
- Relacionar a construção do precondicionador com a aceleração de métodos de Krylov.
- Ler as equações centrais do artigo de Zheng (2026) sem depender de uma explicação externa linha a linha.

## Constraints
- As lições devem ser em português, curtas e matematicamente precisas.
- A fonte primária inicial é `sources/zheng2026-smlr.md`.
- O foco inicial é a formulação matemática antes de implementação, benchmarks ou otimização paralela.

## Out of scope
- Implementação completa do SMLR em código.
- Reprodução dos experimentos numéricos do artigo.
- Discussão detalhada de arquitetura paralela antes da álgebra em blocos.
