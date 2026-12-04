# 06. Gestão de contexto e confiabilidade

[← Anterior: 05. Claude Code](../05-claude-code/README.md) · [Próximo: 07. Preparação para o exame →](../07-preparacao-exame/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Preservar fatos críticos em sessões longas.
2. Tratar ambiguidade e escalonamento para humanos.
3. Controlar a propagação de erros entre agentes.
4. Explorar bases de código grandes sem esgotar o contexto.
5. Projetar fluxos de revisão humana.
6. Rastrear a origem (proveniência) de informações combinadas.

## Relação com o exame

| Domínio | Peso |
|---|---|
| **D5: Context Management & Reliability** | **15%** |

Este domínio aparece em todos os cenários do exame.

## Conceitos-chave

### 1. O contexto é um recurso finito

- Mais contexto não significa melhor resultado. Contexto irrelevante reduz a qualidade.
- Informações no meio de um contexto muito longo recebem menos atenção.
- Objetivo: manter no contexto o **menor conjunto de informações relevantes**.

### 2. Preservar fatos críticos

Em sessões longas, a compactação (resumo automático) pode perder detalhes. Medidas:

- Guarde fatos críticos (IDs, valores, decisões, restrições) num bloco estruturado ou num arquivo externo (por exemplo, `NOTES.md`, `progress.json`).
- Reinsira os fatos críticos após a compactação.
- Mantenha regras permanentes no prompt de sistema ou no `CLAUDE.md`, não no histórico.
- Não confie que um valor citado há 50 turnos ainda está disponível sem alteração.

### 3. Técnicas de gestão de contexto

| Técnica | Descrição |
|---|---|
| **Compactação** | Resumir o histórico quando ele se aproxima do limite |
| **Notas externas** | O agente grava o progresso em arquivo e lê quando necessário |
| **Subagentes** | Isolam trabalho exploratório e devolvem um resumo |
| **Recuperação sob demanda** | Buscar dados com ferramentas quando necessário, em vez de carregar tudo antes |
| **Limpeza de resultados de ferramentas** | Remover resultados antigos e volumosos que já foram usados |

### 4. Explorar bases de código grandes

1. Comece com a estrutura: `Glob` e listagem de pastas.
2. Use `Grep` para localizar símbolos e padrões.
3. Leia somente os arquivos relevantes.
4. Delegue explorações amplas a subagentes que devolvem um resumo.
5. Registre as descobertas em notas.

Não leia todos os arquivos no início. Isso esgota o contexto.

### 5. Ambiguidade e escalonamento

O agente deve escalar para um humano quando:

- A política não cobre o caso.
- A ação é irreversível ou de alto risco.
- Há conflito entre fontes.
- O limite de tentativas ou de passos foi atingido.
- O usuário pede um humano.

O agente deve pedir esclarecimento quando a solicitação tem mais de uma interpretação razoável e um erro tem custo alto.

Um bom escalonamento inclui um resumo do caso, o que já foi feito e o motivo do escalonamento. O humano não deve precisar refazer a investigação.

### 6. Propagação de erros entre agentes

- Um erro num subagente pode contaminar a síntese do coordenador.
- Medidas:
  1. O subagente informa explicitamente falhas e incertezas no resultado.
  2. O subagente não apresenta falhas como sucesso nem omite resultados vazios.
  3. O coordenador valida resultados antes de usá-los.
  4. Use formatos estruturados entre agentes (por exemplo, `status`, `dados`, `confianca`, `fontes`).
  5. Uma falha parcial não deve interromper todo o sistema quando os outros resultados são válidos.

### 7. Revisão humana

- Defina **onde** a revisão humana é obrigatória (por exemplo, antes de publicar, pagar, apagar).
- Use níveis de confiança para encaminhar somente os casos incertos para revisão.
- Registre as decisões humanas para melhorar o sistema.

### 8. Proveniência

- Ao combinar várias fontes, mantenha a ligação entre cada afirmação e a sua fonte.
- Peça ao modelo citações com identificador da fonte.
- Mantenha os metadados (fonte, data, versão) nos resultados dos subagentes até a síntese final.
- Quando as fontes divergem, mostre a divergência. Não escolha uma fonte em silêncio.

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| O agente esquece um número de pedido após muitos turnos | Gravar fatos críticos em bloco estruturado ou arquivo e reinserir |
| O contexto enche ao explorar um monorepo | Grep/Glob, leitura seletiva, subagentes de exploração |
| Pedido de cliente fora da política | Escalar com resumo do caso |
| Subagente falha silenciosamente | Formato de resultado com `status` e erro explícito |
| Relatório combina 10 fontes | Citações com ID de fonte e metadados preservados |
| Ação irreversível | Revisão humana obrigatória |

## Laboratório

1. Crie um agente que trabalha numa tarefa longa (mais de 30 turnos).
2. Introduza um fato crítico no início. Verifique se ele se mantém no fim.
3. Implemente um arquivo `progress.json` que o agente atualiza e lê.
4. Crie um sistema com 2 subagentes. Force uma falha num deles.
5. Verifique se o coordenador detecta e reporta a falha.
6. Gere um relatório com 3 fontes e citações rastreáveis.

## Recursos

| Tipo | Recurso |
|---|---|
| Artigo | [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) |
| Artigo | [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) |
| Curso | [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) |
| Documentação | [Context windows (documentação Claude)](https://platform.claude.com/docs/en/build-with-claude/context-windows) |
| Documentação | [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) · [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) |
| Artigo | [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), Anthropic |
| Artigo | [Contextual retrieval](https://www.anthropic.com/research/contextual-retrieval), Anthropic |
| Artigo | [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), Anthropic |
| Relatório | [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot), Chroma ([código](https://github.com/chroma-core/context-rot)) |
| Artigo científico | [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), Liu et al., TACL 2024 |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`conceito/engenharia-de-contexto`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/engenharia-de-contexto.md) | rascunho | Montagem de tudo o que o modelo recebe. Seção 1. |
| [`conceito/context-rot`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/context-rot.md) | rascunho | Queda de qualidade com o crescimento da entrada. Seção 1. |
| [`documento/context-rot-pesquisa`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/context-rot-pesquisa.md) | rascunho | Origem do termo, relatório da Chroma e leitura da Anthropic. Seção 1. |
| [`documento/claude-dev-new-rules-of-context-engineering`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-new-rules-of-context-engineering.md) | rascunho | Regras de contexto para a geração Claude 5. Seções 1 e 3. |
| [`conceito/janela-de-contexto`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/janela-de-contexto.md) | revisado | Janela como recurso escasso. Seções 1 e 3. |
| [`conceito/compactacao-de-contexto`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/compactacao-de-contexto.md) | rascunho | Resumo da conversa perto do limite e a perda de detalhe. Seção 2. |
| [`conceito/memoria-de-longo-prazo-de-agentes`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/memoria-de-longo-prazo-de-agentes.md) | rascunho | Memória entre sessões. Seção 2. |
| [`documento/anthropic-research/components-of-agent-memory`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/components-of-agent-memory.md) | rascunho | Como o Claude grava e organiza memória entre sessões. Seção 2. |
| [`conceito/agentes-de-longa-duracao`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/agentes-de-longa-duracao.md) | rascunho | Agentes que trabalham por muitas horas ou sessões. Seções 2 e 3. |
| [`conceito/contexto-de-agente`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/contexto-de-agente.md) | revisado | Camadas de contexto de um agente. Seção 3. |
| [`conceito/rag`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/rag.md) | revisado | Recuperação sob demanda. Seção 3. |
| [`documento/anthropic-research/trustworthy-agents`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/trustworthy-agents.md) | rascunho | Princípios da Anthropic para agentes confiáveis, perguntas de esclarecimento e permissões. Seção 5. |
| [`documento/anthropic-research/agents-judgment-calls`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/agents-judgment-calls.md) | rascunho | Estudo: especialistas seguem a inclinação do agente sem perceber. Seção 7. |
| [`documento/anthropic-research/demystifying-evals-for-ai-agents`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/demystifying-evals-for-ai-agents.md) | rascunho | Roteiro da Anthropic para avaliar agentes. Seções 6 e 7. |

## Autoavaliação

1. Por que mais contexto pode piorar o resultado?
2. Como você preserva um fato crítico numa sessão com compactação?
3. Que passos você segue para explorar uma base de código com 5 mil arquivos?
4. Cite três situações em que um agente deve escalar para um humano.
5. Que campos um subagente deve devolver para evitar a propagação silenciosa de erros?
6. Como você garante a rastreabilidade das afirmações num relatório com várias fontes?
