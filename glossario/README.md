# Glossário

[← Início](../README.md)

Os termos ficam em inglês quando o exame os usa em inglês.

| Termo | Definição | Módulo |
|---|---|---|
| **Agent loop** | Ciclo em que o modelo chama ferramentas e recebe resultados até concluir a tarefa | 04 |
| **Agent SDK** | Biblioteca da Anthropic com o harness de agente do Claude Code | 04 |
| **Backoff exponencial** | Aumento progressivo do intervalo entre novas tentativas | 01 |
| **Batch (Message Batches API)** | Processamento assíncrono de muitos pedidos com custo menor | 01, 02 |
| **CLAUDE.md** | Arquivo de instruções persistentes carregado pelo Claude Code | 05 |
| **Compactação** | Resumo do histórico para liberar espaço na janela de contexto | 06 |
| **Context window** | Quantidade máxima de tokens que o modelo processa numa chamada | 00 |
| **Coordinator / Orchestrator** | Agente que planeja, delega a subagentes e sintetiza | 04 |
| **Escalation** | Encaminhamento de um caso a um humano | 06 |
| **Evaluator-optimizer** | Padrão em que um modelo gera e outro avalia em ciclo | 04 |
| **Extended thinking** | Recurso que permite ao modelo raciocinar antes de responder | 01 |
| **Few-shot** | Técnica de incluir exemplos de entrada e saída no prompt | 02 |
| **Fork (sessão)** | Cópia de uma sessão para explorar uma alternativa | 04 |
| **Hallucination** | Afirmação falsa gerada com aparência de verdade | 00 |
| **Hook** | Código determinístico executado em pontos fixos do ciclo do agente | 04, 05 |
| **input_schema** | JSON Schema que define os parâmetros de uma ferramenta | 02, 03 |
| **MCP (Model Context Protocol)** | Protocolo aberto para conectar modelos a ferramentas e dados | 03 |
| **MCP resource** | Dado exposto por um servidor MCP e controlado pela aplicação | 03 |
| **MCP tool** | Função exposta por um servidor MCP e chamada pelo modelo | 03 |
| **Plan mode** | Modo do Claude Code em que o modelo analisa e propõe um plano sem alterar arquivos | 05 |
| **Prompt caching** | Reutilização de prefixos de prompt para reduzir custo e latência | 01 |
| **Prompt chaining** | Sequência de chamadas em que cada etapa usa a saída da anterior | 04 |
| **Provenance** | Rastreamento da fonte de cada informação | 06 |
| **Routing** | Classificação da entrada para encaminhamento a um fluxo especializado | 04 |
| **Skill** | Pasta com `SKILL.md` e recursos que o Claude carrega quando a tarefa corresponde | 05 |
| **Slash command** | Prompt reutilizável chamado com `/nome` no Claude Code | 05 |
| **stop_reason** | Campo que indica por que o modelo parou de gerar | 01, 04 |
| **Structured output** | Saída que segue um formato definido, em geral JSON Schema | 02 |
| **Subagent** | Agente com contexto isolado que executa uma subtarefa delegada | 04 |
| **System prompt** | Instruções fixas de papel, regras e contexto | 01, 02 |
| **Token** | Unidade de texto processada pelo modelo | 00 |
| **tool_choice** | Parâmetro que controla se e qual ferramenta o modelo deve usar | 02, 03 |
| **tool_result** | Bloco com o resultado da execução de uma ferramenta | 03 |
| **tool_use** | Bloco em que o modelo pede a execução de uma ferramenta | 03 |
| **Workflow** | Sistema em que o código define a sequência de passos | 04 |
