# 01. API do Claude

[← Anterior: 00. Fundamentos](../00-fundamentos/README.md) · [Próximo: 02. Prompt e saída estruturada →](../02-prompt-e-saida-estruturada/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Fazer chamadas à Messages API.
2. Escolher o modelo adequado a cada tarefa.
3. Usar streaming, processamento em lote (batch) e cache de prompt.
4. Gerenciar o histórico de uma conversa com múltiplos turnos.

## Relação com o exame

Este módulo é a base técnica dos domínios D1, D3, D4 e D5. O exame espera que você conheça a estrutura de uma chamada à API.

## Conceitos-chave

### 1. Estrutura da Messages API

Uma chamada tem os campos principais abaixo:

```python
import anthropic

client = anthropic.Anthropic()  # Lê a chave da variável ANTHROPIC_API_KEY

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="Você é um analista de dados. Responda de modo objetivo.",
    messages=[
        {"role": "user", "content": "Explique o que é uma chave primária."}
    ],
)

print(response.content[0].text)
print(response.stop_reason)   # end_turn, max_tokens, tool_use, stop_sequence
print(response.usage)         # tokens de entrada e de saída
```

### 2. Papéis das mensagens

| Papel | Função |
|---|---|
| `system` | Define o papel, as regras e o contexto fixo. Fica fora da lista `messages` |
| `user` | Entrada do usuário ou resultados de ferramentas (`tool_result`) |
| `assistant` | Resposta do modelo, incluindo pedidos de ferramenta (`tool_use`) |

### 3. Campo `stop_reason`

O campo `stop_reason` informa por que o modelo parou. Este campo é essencial no laço de um agente (módulo 04):

- `end_turn`: o modelo terminou a resposta.
- `tool_use`: o modelo pede a execução de uma ferramenta.
- `max_tokens`: a resposta atingiu o limite. A resposta pode estar incompleta.
- `stop_sequence`: o modelo encontrou uma sequência de parada.

### 4. Família de modelos

| Família | Uso típico |
|---|---|
| Haiku | Tarefas simples, alto volume, baixa latência, baixo custo |
| Sonnet | Equilíbrio entre capacidade, custo e velocidade. Padrão para a maioria dos agentes |
| Opus | Tarefas complexas, raciocínio longo, planejamento |

Decisão comum no exame: usar um modelo maior como orquestrador e modelos menores como subagentes de tarefas simples.

### 5. Recursos de otimização

| Recurso | Quando usar |
|---|---|
| **Streaming** | Interfaces que mostram a resposta enquanto ela é gerada |
| **Message Batches API** | Grandes volumes sem necessidade de resposta imediata. Custo menor. Processamento assíncrono |
| **Prompt caching** | Prefixos longos e repetidos (documentos, instruções, definições de ferramentas) |
| **Extended thinking** | Problemas que exigem raciocínio em várias etapas |

### 6. Erros e limites

- Trate erros HTTP 429 (limite de taxa) e 529 (sobrecarga) com novas tentativas e *backoff* exponencial.
- Não repita automaticamente erros 400 (pedido inválido). Corrija o pedido.

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| Extração de dados de 100 mil documentos, sem urgência | Message Batches API |
| Mesmo documento longo consultado em muitas perguntas | Prompt caching |
| Chat interativo com usuário final | Streaming |
| Classificação simples de alto volume | Modelo Haiku |

## Laboratório

1. Crie uma conta no Claude Console e gere uma chave de API.
2. Instale o SDK: `pip install anthropic`.
3. Escreva um script que mantém uma conversa de três turnos. Guarde o histórico numa lista.
4. Imprima `usage` em cada turno. Observe o aumento dos tokens de entrada.
5. Force `max_tokens=20`. Verifique o valor de `stop_reason`.

## Recursos

| Tipo | Recurso |
|---|---|
| Curso | [Claude Platform 101](https://anthropic.skilljar.com/claude-platform-101) |
| Curso | [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) |
| Documentação | [Documentação da plataforma Claude](https://platform.claude.com/docs/en/home) |
| Opcional | [Claude with Amazon Bedrock](https://anthropic.skilljar.com/claude-in-amazon-bedrock) · [Claude on Google Cloud](https://anthropic.skilljar.com/claude-with-google-vertex) |
| Documentação | [Models overview](https://platform.claude.com/docs/en/models/overview) · [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) |
| Documentação | [Working with the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) |
| Documentação | [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming) · [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) |
| Documentação | [Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) · [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting) |
| Documentação | [Errors](https://platform.claude.com/docs/en/api/errors) · [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`documento/aihero-messages-system-prompts-and-reasoning-tokens`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-messages-system-prompts-and-reasoning-tokens.md) | rascunho | Mensagens, prompt de sistema e tokens de raciocínio. Seções 1, 2 e 5. |
| [`documento/claude-dev-which-claude-model-should-you-build-with`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-which-claude-model-should-you-build-with.md) | rascunho | Guia da Anthropic para escolher entre Fable, Opus, Sonnet e Haiku e para misturar modelos com subagentes. Seção 4. |
| [`ferramenta/claude-haiku-5-5`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/ferramentas/claude-haiku-5-5.md) | rascunho | Ficha do Haiku 5.5. Seção 4. |
| [`ferramenta/claude-sonnet-5-5`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/ferramentas/claude-sonnet-5-5.md) | rascunho | Ficha do Sonnet 5.5. Seção 4. |
| [`ferramenta/claude-opus-5-5`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/ferramentas/claude-opus-5-5.md) | rascunho | Ficha do Opus 5.5. Seção 4. |
| [`ferramenta/claude-fable-5-2`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/ferramentas/claude-fable-5-2.md) | rascunho | Ficha do Fable 5.2. Seção 4. |
| [`conceito/prompt-caching`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/prompt-caching.md) | rascunho | Reutilização de prefixos do prompt. Seção 5. |
| [`documento/claude-dev-prompt-caching-is-everything`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-prompt-caching-is-everything.md) | rascunho | Como o Claude Code organiza o prompt para aproveitar o cache. Seção 5. |
| [`conceito/custo-por-tarefa`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/custo-por-tarefa.md) | rascunho | Custo de ponta a ponta, não só preço por token. Decisões de arquitetura. |

## Autoavaliação

1. Onde você coloca as instruções fixas de comportamento numa chamada à API?
2. O que significa `stop_reason = "max_tokens"` e que ação a aplicação deve tomar?
3. Quando você escolhe a Message Batches API em vez de chamadas síncronas?
4. Que parte de um prompt é uma boa candidata para cache? Por quê?
5. Como você trata um erro 529?
