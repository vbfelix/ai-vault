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

## Leituras complementares

| Tipo | Recurso | Uso neste módulo |
|---|---|---|
| Artigo | [Anthropic thinks you should build agents like this](https://www.aihero.dev/building-effective-agents), Matt Pocock | Resumo comentado de Building effective agents. Seção 2. |
| Artigo | [A harness for every task: dynamic workflows in Claude Code](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/), claude.dev | Padrões de composição de subagentes. Seção 2. |
| Pesquisa | [Multiagent systems](https://www.anthropic.com/research/multiagent-systems), Anthropic | Falhas de coordenação entre agentes. Seção 4, erros comuns. |
| Pesquisa | [Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps), Anthropic | Harness com planejador, gerador e avaliador. Seções 4 e 6. |
| Artigo | [Managed Agents](https://www.anthropic.com/research/managed-agents), Anthropic | Separação entre sessão, harness e sandbox. Seção 8. |
| Artigo | [Building effective agent automations](https://claude.dev/blog/building-effective-agent-automations/), claude.dev | Automação agendada e os seus modos de falha. Laboratório. |

## Autoavaliação

1. Que campo da resposta controla o laço do agente? Por que não usar o texto da resposta?
2. Quando você escolhe um workflow em vez de um agente autônomo?
3. Que quatro elementos uma instrução de delegação a um subagente deve conter?
4. Por que um hook é mais confiável que uma instrução no prompt de sistema?
5. Um agente de suporte, às vezes, concede reembolsos acima do limite. O prompt já proíbe isto. Qual é a correção adequada?
6. Quando você reinicia uma sessão em vez de retomar?
