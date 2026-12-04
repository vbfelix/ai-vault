# 03. Design de ferramentas e integração MCP

[← Anterior: 02. Prompt e saída estruturada](../02-prompt-e-saida-estruturada/README.md) · [Próximo: 04. Arquitetura de agentes →](../04-arquitetura-de-agentes/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Escrever descrições de ferramentas que ajudam o modelo a escolher a ferramenta correta.
2. Projetar respostas de erro estruturadas.
3. Distribuir ferramentas entre agentes.
4. Configurar servidores MCP.
5. Explicar o uso das ferramentas nativas do Claude Code (Read, Edit, Bash, Grep).

## Relação com o exame

| Domínio | Peso |
|---|---|
| **D4: Tool Design & MCP Integration** | **18%** |

## Conceitos-chave

### 1. Ciclo de uso de ferramentas

1. A aplicação envia a lista de ferramentas (`tools`) com nome, descrição e `input_schema`.
2. O modelo devolve um bloco `tool_use` e `stop_reason = "tool_use"`.
3. A aplicação executa a ferramenta.
4. A aplicação devolve um bloco `tool_result` com o mesmo `tool_use_id`, numa mensagem `user`.
5. O modelo continua até `stop_reason = "end_turn"`.

O modelo não executa ferramentas. A aplicação executa as ferramentas.

### 2. Descrições de ferramentas

A descrição é o principal fator na escolha da ferramenta. Uma boa descrição informa:

- O que a ferramenta faz.
- **Quando** usar a ferramenta.
- **Quando não** usar a ferramenta, sobretudo se existe uma ferramenta parecida.
- O significado de cada parâmetro e os formatos aceitos.
- O que a ferramenta devolve.

Exemplo de duas ferramentas parecidas:

```json
{
  "name": "buscar_pedido_por_id",
  "description": "Busca um único pedido pelo ID exato (formato PED-000000). Use quando o cliente informa o número do pedido. Não use para buscar pedidos por nome ou e-mail; nesse caso use buscar_pedidos_do_cliente."
}
```

```json
{
  "name": "buscar_pedidos_do_cliente",
  "description": "Lista os pedidos de um cliente pelo e-mail. Use quando o cliente não sabe o número do pedido. Devolve no máximo 20 pedidos, do mais recente para o mais antigo."
}
```

Se o modelo escolhe a ferramenta errada, corrija primeiro a descrição. Esta é, em geral, a correção de menor custo e de maior efeito.

### 3. Erros estruturados

Uma ferramenta deve devolver erros que o modelo pode usar para decidir a próxima ação:

```json
{
  "is_error": true,
  "error_type": "NOT_FOUND",
  "message": "Pedido PED-123456 não encontrado.",
  "retryable": false,
  "suggestion": "Confirme o número com o cliente ou use buscar_pedidos_do_cliente."
}
```

Diferencie:

- **Erros transitórios** (tempo limite, indisponibilidade): podem ter nova tentativa.
- **Erros de entrada** (parâmetro inválido): o modelo deve corrigir a entrada.
- **Erros de negócio** (sem permissão, regra violada): o modelo não deve repetir; deve informar ou escalar.
- **Resultado vazio**: não é um erro. Informe claramente "nenhum resultado".

### 4. Quantidade e distribuição de ferramentas

- Muitas ferramentas num único agente reduzem a precisão da escolha.
- Dê a cada agente somente as ferramentas da sua função (princípio do menor privilégio).
- Agrupe operações relacionadas numa ferramenta com um parâmetro de ação, quando isso reduz a ambiguidade.
- Um subagente de pesquisa não precisa de ferramentas de escrita.

### 5. `tool_choice`

| Valor | Comportamento |
|---|---|
| `auto` | O modelo decide se usa uma ferramenta (padrão) |
| `any` | O modelo deve usar alguma ferramenta |
| `tool` | O modelo deve usar a ferramenta indicada |
| `none` | O modelo não pode usar ferramentas |

### 6. Model Context Protocol (MCP)

O MCP é um protocolo aberto para conectar aplicações de IA a ferramentas e a dados externos.

| Elemento | Descrição |
|---|---|
| **Host** | Aplicação que usa o modelo (por exemplo, Claude Code, Claude Desktop) |
| **Cliente** | Componente do host que mantém a conexão com um servidor |
| **Servidor** | Processo que expõe capacidades |
| **Tools** | Funções que o modelo pode chamar (controladas pelo modelo) |
| **Resources** | Dados que a aplicação pode ler (controlados pela aplicação) |
| **Prompts** | Modelos de prompt reutilizáveis (controlados pelo usuário) |

Transportes:

- **stdio**: servidor local, processo filho do host.
- **Streamable HTTP**: servidor remoto.

### 7. Configuração de MCP no Claude Code

- Escopo **de projeto**: arquivo `.mcp.json` na raiz do repositório. É versionado e compartilhado com a equipe.
- Escopo **de usuário/local**: configuração pessoal, não compartilhada.
- Use variáveis de ambiente para segredos. Não grave tokens em `.mcp.json`.

```json
{
  "mcpServers": {
    "banco-dados": {
      "command": "npx",
      "args": ["-y", "@exemplo/mcp-postgres"],
      "env": { "DATABASE_URL": "${DATABASE_URL}" }
    }
  }
}
```

### 8. Ferramentas nativas do Claude Code

| Ferramenta | Uso |
|---|---|
| `Read` | Ler arquivos |
| `Edit` / `Write` | Alterar ou criar arquivos |
| `Grep` | Buscar conteúdo em arquivos |
| `Glob` | Buscar arquivos por padrão de nome |
| `Bash` | Executar comandos de terminal |

Prefira `Grep` e `Glob` para encontrar código antes de ler arquivos inteiros. Isto preserva a janela de contexto.

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| O agente confunde duas ferramentas parecidas | Melhorar as descrições com "quando usar" e "quando não usar" |
| O agente repete chamadas que falham | Devolver erros estruturados com `retryable` e sugestão |
| Um agente tem 40 ferramentas | Dividir em subagentes especializados |
| A equipe precisa do mesmo servidor MCP | Configurar em `.mcp.json` no escopo de projeto |
| Token de acesso num servidor MCP | Variável de ambiente, nunca no arquivo versionado |

## Laboratório

1. Faça o curso *Introduction to Model Context Protocol*.
2. Crie um servidor MCP em Python com duas ferramentas parecidas.
3. Escreva descrições fracas. Teste a escolha do modelo em 10 pedidos.
4. Reescreva as descrições. Repita o teste. Compare a taxa de acerto.
5. Adicione erros estruturados a uma ferramenta. Observe a reação do modelo.
6. Configure o servidor no Claude Code com `.mcp.json`.

## Recursos

| Tipo | Recurso |
|---|---|
| Curso | [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) |
| Curso | [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) |
| Documentação | [Tool use (documentação Claude)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) |
| Especificação | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| Artigo | [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) |
| Documentação | [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) · [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) |
| Documentação | [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) · [MCP no Claude Code](https://code.claude.com/docs/en/mcp) |
| Artigo | [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol), Anthropic |
| Artigo | [Advanced tool use](https://www.anthropic.com/research/advanced-tool-use) · [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) · [The think tool](https://www.anthropic.com/research/claude-think-tool), Anthropic |
| Curso gratuito | [MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic), DeepLearning.AI |
| Curso gratuito | [Model Context Protocol (MCP) Course](https://huggingface.co/learn/mcp-course/unit0/introduction), Hugging Face |

## Leituras complementares

| Tipo | Recurso | Uso neste módulo |
|---|---|---|
| Artigo | [Seeing like an agent: how we design tools in Claude Code](https://claude.dev/blog/seeing-like-an-agent/), claude.dev | Como o time do Claude Code desenha, testa e aposenta ferramentas. Seções 2 e 4. |
| Documentação | [What is the Model Context Protocol?](https://modelcontextprotocol.io/docs/getting-started/intro) | Introdução oficial ao MCP. Seção 6. |
| Artigo | [How Does The Model Context Protocol Work?](https://www.aihero.dev/how-does-the-model-context-protocol-work), Matt Pocock | Host, cliente e servidor. Seção 6. |
| Artigo | [Logging: A Huge MCP Footgun](https://www.aihero.dev/logging-a-huge-mcp-footgun), Matt Pocock | Armadilha: log em stdout quebra o transporte stdio. Seção 6. |
| Documentação | [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) | Conectores e permissões herdadas. Seção 7. |

## Autoavaliação

1. Quem executa uma ferramenta: o modelo ou a aplicação?
2. Que informações uma boa descrição de ferramenta deve conter?
3. Qual é a diferença entre um erro transitório e um erro de negócio? Como o agente deve reagir a cada um?
4. Qual é a diferença entre *tools* e *resources* no MCP?
5. Onde você configura um servidor MCP que toda a equipe deve usar?
6. Por que você não deve dar ferramentas de escrita a um subagente de pesquisa?
