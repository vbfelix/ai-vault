# 04. Arquitetura e orquestração de agentes

[← Anterior: 03. Ferramentas e MCP](../03-ferramentas-e-mcp/README.md) · [Próximo: 05. Claude Code →](../05-claude-code/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Implementar o laço de um agente.
2. Escolher entre um fluxo de trabalho (workflow) e um agente autônomo.
3. Projetar sistemas com coordenador e subagentes.
4. Usar hooks para garantir regras de fluxo.
5. Decompor tarefas complexas.
6. Decidir entre retomar, bifurcar (fork) ou reiniciar uma sessão.

## Relação com o exame

| Domínio | Peso |
|---|---|
| **D1: Agentic Architecture & Orchestration** | **27% (maior peso)** |

Cenários do exame relacionados: *Customer support resolution agent*, *Multi-agent research system*.

## Conceitos-chave

### 1. Workflow ou agente

| Tipo | Definição | Quando usar |
|---|---|---|
| **Workflow** | O código define a sequência de passos | Tarefa previsível, passos conhecidos |
| **Agente** | O modelo decide os passos e as ferramentas | Tarefa aberta, passos desconhecidos |

Regra: use a solução mais simples que resolve o problema. Adicione autonomia somente quando ela traz valor mensurável.

### 2. Padrões de workflow

| Padrão | Descrição |
|---|---|
| **Prompt chaining** | Uma etapa usa a saída da etapa anterior. Pode ter validações entre etapas |
| **Routing** | Um classificador encaminha a entrada para um fluxo especializado |
| **Parallelization** | Subtarefas independentes em paralelo; ou várias execuções para votação |
| **Orchestrator-workers** | Um orquestrador divide a tarefa de forma dinâmica e delega a trabalhadores |
| **Evaluator-optimizer** | Um modelo gera; outro avalia e devolve feedback até atingir o critério |

### 3. Laço do agente

```python
messages = [{"role": "user", "content": tarefa}]

for passo in range(MAX_PASSOS):            # Limite de segurança
    resp = client.messages.create(
        model=MODELO, max_tokens=4096,
        system=SYSTEM, tools=TOOLS, messages=messages,
    )
    messages.append({"role": "assistant", "content": resp.content})

    if resp.stop_reason == "end_turn":
        break                               # Tarefa concluída

    if resp.stop_reason == "tool_use":
        resultados = []
        for bloco in resp.content:
            if bloco.type == "tool_use":
                saida = executar_ferramenta(bloco.name, bloco.input)
                resultados.append({
                    "type": "tool_result",
                    "tool_use_id": bloco.id,
                    "content": saida,
                })
        messages.append({"role": "user", "content": resultados})
else:
    escalar_para_humano(messages)           # Limite atingido
```

Pontos de atenção:

- Use `stop_reason` para controlar o laço. Não analise o texto da resposta para decidir se o agente terminou.
- Defina um limite de passos.
- Devolva todos os `tool_result` de um turno numa única mensagem `user`.

### 4. Coordenador e subagentes

- O **coordenador** recebe a tarefa, planeja, delega e sintetiza.
- Cada **subagente** tem um contexto próprio e isolado.
- O subagente **não vê** o histórico do coordenador. O coordenador deve passar todo o contexto necessário na instrução de delegação:
  1. Objetivo da subtarefa.
  2. Restrições e escopo (o que não fazer).
  3. Formato da resposta esperada.
  4. Fatos já conhecidos que o subagente precisa.
- O subagente devolve um resultado resumido. Isto protege a janela de contexto do coordenador.
- Subtarefas independentes podem executar em paralelo.

Erros comuns:

- Instrução de delegação vaga ("pesquise sobre X").
- Dois subagentes com escopos sobrepostos, que fazem trabalho duplicado.
- O coordenador recebe resultados brutos muito grandes em vez de resumos.

### 5. Hooks

- Um hook é um código que executa em pontos fixos do ciclo do agente (por exemplo, antes ou depois do uso de uma ferramenta).
- O hook é **determinístico**. Uma instrução no prompt é **probabilística**.
- Use hooks para regras que **sempre** devem ser cumpridas:
  - Bloquear comandos perigosos.
  - Exigir aprovação antes de um reembolso acima de um valor.
  - Executar o formatador após cada edição.
  - Registrar auditoria.

Regra: se uma violação é inaceitável, não confie somente no prompt. Use um hook ou uma validação no código.

### 6. Decomposição de tarefas

- Divida a tarefa em etapas com critérios de conclusão verificáveis.
- Peça um plano antes da execução em tarefas longas ou de alto risco.
- Coloque pontos de verificação (testes, validações, revisão humana) entre etapas.

### 7. Sessões: retomar, bifurcar ou reiniciar

| Ação | Quando usar |
|---|---|
| **Retomar** (resume) | O contexto anterior continua válido e útil |
| **Bifurcar** (fork) | Explorar uma alternativa sem perder o estado atual |
| **Reiniciar** | O contexto está poluído, contém informação errada ou está próximo do limite. Inicie com um resumo limpo |

### 8. Claude Agent SDK

- O Claude Agent SDK oferece o mesmo harness de agente usado no Claude Code: laço, ferramentas, subagentes, hooks e gestão de contexto.
- Use o SDK para construir agentes próprios sem reimplementar o laço.

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| Passos fixos e conhecidos | Workflow (prompt chaining), não agente autônomo |
| Agente de suporte faz reembolso acima da política | Hook ou validação no código que bloqueia a ação |
| Subagente devolve um resultado fora do escopo | Melhorar a instrução de delegação com escopo e formato |
| Coordenador perde o foco por excesso de dados | Subagentes devolvem resumos, não dados brutos |
| Pesquisa com 5 fontes independentes | Subagentes em paralelo |
| Agente em laço infinito | Limite de passos e escalonamento |

## Laboratório

1. Implemente o laço de agente da seção 3 com duas ferramentas simuladas.
2. Adicione um limite de passos e um escalonamento.
3. Crie um coordenador que delega 3 subtarefas de pesquisa a subagentes.
4. Escreva duas versões da instrução de delegação: uma vaga e uma completa. Compare os resultados.
5. Adicione uma validação determinística que bloqueia uma ação proibida.

## Recursos

| Tipo | Recurso |
|---|---|
| Artigo | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) |
| Artigo | [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) |
| Curso | [Introduction to Subagents](https://anthropic.skilljar.com/introduction-to-subagents) |
| Curso | [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api), seções de agentes e workflows |
| Documentação | [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) |
| Repositório | [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks), padrões de agentes |
| Artigo | [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), Anthropic |
| Artigo | [Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk), Anthropic |
| Documentação | Agent SDK: [sessions](https://code.claude.com/docs/en/agent-sdk/sessions) · [subagents](https://code.claude.com/docs/en/agent-sdk/subagents) · [hooks](https://code.claude.com/docs/en/agent-sdk/hooks) · [permissions](https://code.claude.com/docs/en/agent-sdk/permissions) |
| Blog | [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent), Lilian Weng |
| Curso gratuito | [AI Agents Course](https://huggingface.co/learn/agents-course), Hugging Face |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`conceito/agente`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/agente.md) | revisado | Definição de agente e diferença para workflow. Seção 1. |
| [`conceito/autonomia-de-agentes`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/autonomia-de-agentes.md) | rascunho | Grau de autonomia e como a Anthropic o mede. Seção 1. |
| [`documento/aihero-building-effective-agents`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-building-effective-agents.md) | rascunho | Resumo comentado do artigo Building effective agents. Seção 2. |
| [`conceito/workflow-dinamico`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/workflow-dinamico.md) | rascunho | Script que o agente escreve para orquestrar subagentes. Seção 2. |
| [`documento/claude-dev-a-harness-for-every-task-dynamic-workflows`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-a-harness-for-every-task-dynamic-workflows.md) | rascunho | Padrões de composição dos workflows dinâmicos do Claude Code. Seção 2. |
| [`conceito/loop-agentico`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/loop-agentico.md) | revisado | Laço de raciocínio, ação e observação. Seção 3. |
| [`conceito/react`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/react.md) | rascunho | Padrão de origem do laço pensamento, ação e observação. Seção 3. |
| [`conceito/subagente`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/subagente.md) | revisado | Subagente com contexto isolado. Seção 4. |
| [`documento/anthropic-academy-introduction-to-subagents`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-introduction-to-subagents.md) | revisado | Anotações do curso Introduction to Subagents. Seção 4. |
| [`conceito/sistema-multiagente`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/sistema-multiagente.md) | revisado | Arquiteturas com vários agentes. Seção 4. |
| [`documento/anthropic-research/multiagent-systems`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/multiagent-systems.md) | rascunho | Falhas de coordenação em enxames de agentes Claude. Seção 4, erros comuns. |
| [`conceito/hook`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/hook.md) | revisado | Gatilho determinístico no fluxo do agente. Seção 5. |
| [`conceito/guardrail`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/guardrail.md) | revisado | Restrição antes, durante ou depois da execução. Seção 5. |
| [`conceito/middleware-de-agente`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/middleware-de-agente.md) | rascunho | Código em pontos fixos do laço. Complementa a seção 5. |
| [`conceito/ralph-loop`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/ralph-loop.md) | rascunho | Laço que repete o mesmo prompt sobre uma lista de tarefas. Seções 6 e 7. |
| [`documento/anthropic-research/harness-design-long-running-apps`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/harness-design-long-running-apps.md) | rascunho | Harness com planejador, gerador e avaliador. Seções 4 e 6. |
| [`conceito/harness`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/harness.md) | revisado | Tudo que cerca o modelo: laço, ferramentas, contexto e limites. Seção 8. |
| [`documento/anthropic-research/managed-agents`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/managed-agents.md) | rascunho | Separação entre sessão, harness e sandbox no Managed Agents. Seção 8. |
| [`documento/claude-dev-building-effective-agent-automations`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-building-effective-agent-automations.md) | rascunho | Automação agendada com Managed Agents e os seus modos de falha. Laboratório. |
| [`documento/nao-culpe-o-cavalo`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/nao-culpe-o-cavalo.md) | rascunho | Talk do autor: quando o agente erra, olhe primeiro para o harness. Visão geral do módulo. |

## Autoavaliação

1. Que campo da resposta controla o laço do agente? Por que não usar o texto da resposta?
2. Quando você escolhe um workflow em vez de um agente autônomo?
3. Que quatro elementos uma instrução de delegação a um subagente deve conter?
4. Por que um hook é mais confiável que uma instrução no prompt de sistema?
5. Um agente de suporte, às vezes, concede reembolsos acima do limite. O prompt já proíbe isto. Qual é a correção adequada?
6. Quando você reinicia uma sessão em vez de retomar?
