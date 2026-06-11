# Repositorios De Agent Skills Resources

## Knowledge

- [Agent Skills Overview - agentskills.io](https://agentskills.io/)
  Fonte primaria do formato aberto. Use para explicar o modelo mental: pasta com `SKILL.md`, recursos opcionais e progressive disclosure.
- [Agent Skills Specification - agentskills.io](https://agentskills.io/specification)
  Especificacao do formato: campos obrigatorios, estrutura de diretorios, limites e convencoes de validacao.
- [Claude Code Skills documentation - Anthropic](https://docs.anthropic.com/en/docs/claude-code/skills)
  Implementacao especifica do Claude Code. Use para diferenciar padrao aberto de extensoes de cliente, como controles de invocacao e localizacoes `.claude/skills`.
- [anthropics/skills - GitHub](https://github.com/anthropics/skills)
  Repositorio de exemplos e referencia de engenharia. Use para estudar padroes reais, lembrando que o proprio README declara fins demonstrativos/educacionais.
- [Agent Skills - Codex documentation](https://developers.openai.com/codex/skills)
  Implementacao especifica do Codex. Use para comparar locais de descoberta, invocacao explicita/implicita, plugins e metadados opcionais `agents/openai.yaml`.
- [skills.sh](https://www.skills.sh/)
  Diretorio de descoberta de skills. Use para encontrar exemplos, nao como garantia de seguranca.
- [OpenAgentSkill](https://openagentskill.com/)
  Registry com posicionamento de recomendacao, ranking, auditoria e planos de instalacao. Use como fonte secundaria e sempre confirme o repositorio de origem.

## Wisdom (Communities)

- [agentskills/agentskills discussion links via agentskills.io](https://agentskills.io/)
  Ponto de entrada para discussoes do padrao aberto no GitHub/Discord. Use quando houver duvida sobre compatibilidade ou evolucao do formato.
- [GitHub repositories tagged agent-skills](https://github.com/topics/agent-skills)
  Comunidade ampla e ruidosa. Use para observar padroes emergentes, mas valide cada repositorio individualmente.

## Gaps

- A lista de clientes em `agentskills.io/clients` apareceu vazia no fetch atual, entao o suporte por cliente deve ser confirmado na documentacao de cada ferramenta.
- Nao foi encontrada fonte primaria confiavel para tratar `SkillsMK` como hub consolidado; deve permanecer como item a verificar antes de recomendar.
