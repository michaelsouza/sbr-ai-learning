# Material inicial fornecido pelo usuario

Sim, o ecossistema de agentes de IA consolidou um padrão aberto e unificado chamado **Agent Skills** (inicialmente proposto pela Anthropic, mas hoje adotado por diversas ferramentas como Claude Code, Cursor, Gemini CLI e Codex).

Esse formato padroniza o uso de capacidades dinâmicas por meio de um arquivo `SKILL.md` (contendo metadados no frontmatter YAML e instruções procedurais no corpo) combinado, quando necessário, com diretórios de código executável (`scripts/`) e documentação (`references/`).

Os principais repositórios e marketplaces consolidados para buscar essas habilidades são:

---

### 1. Hubs Oficiais e Hubs de Descoberta Open Source

* **OpenAgentSkill (openagentskill.com):** Um dos maiores marketplaces abertos atualmente. Funciona de forma agnóstica e permite buscar e instalar milhares de habilidades criadas pela comunidade (ou por empresas oficiais, como ElevenLabs, Crawl4AI e Browser-use) usando o CLI unificado:
```bash
npx skills add nome-do-autor/nome-da-skill
```

* **SkillsMK (skillsmk.com):** Outro indexador consolidado focado em curadoria de habilidades para fluxos de trabalho agentivos. Ele avalia e dá "pontuações LLM" para classificar a qualidade e a segurança das ferramentas antes de você integrá-las ao seu workspace.
* **agentskills.io:** O portal oficial que documenta a especificação aberta do padrão Agent Skills, contendo o guia de implementação e um *Client Showcase* com ferramentas compatíveis.

### 2. Repositórios de Curadoria (Awesome Lists)

* **`Prat011/awesome-llm-skills` (GitHub):** Uma lista "Awesome" altamente relevante no ecossistema atual. Ela compila recursos, ferramentas e dezenas de habilidades prontas divididas por categorias (geração de código, pesquisa de conteúdo, integrações de APIs, testes de aplicações web, etc.) compatíveis com múltiplos LLMs.
* **`anthropics/skills` (GitHub):** O repositório oficial da Anthropic que serve como referência técnica de engenharia de prompts e automação estruturada utilizando esse formato.

---

### Como funciona a arquitetura dessas Skills?

Para evitar o desperdício de tokens na janela de contexto dos modelos, o repositório consome a estrutura de maneira preguiçosa (*lazy loading*):

1. O agente escaneia apenas o cabeçalho YAML para saber que a habilidade existe (gasto mínimo de contexto).
2. Se o agente julgar que precisa daquela capacidade, ele lê o arquivo `SKILL.md`.
3. Códigos e dependências mais pesadas (na pasta `scripts/`) só são invocados no momento exato da execução.
