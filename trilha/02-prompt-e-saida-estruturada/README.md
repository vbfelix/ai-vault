# 02. Prompt Engineering e saída estruturada

[← Anterior: 01. API do Claude](../01-api-claude/README.md) · [Próximo: 03. Ferramentas e MCP →](../03-ferramentas-e-mcp/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Escrever prompts com critérios explícitos.
2. Usar exemplos (few-shot) para controlar o formato e o estilo.
3. Obter saídas estruturadas com JSON Schema e uso de ferramentas.
4. Projetar ciclos de validação e de nova tentativa.
5. Projetar revisões em múltiplas passagens.

## Relação com o exame

| Domínio | Peso |
|---|---|
| **D3: Prompt Engineering & Structured Output** | **20%** |

Cenário do exame relacionado: *Structured data extraction*.

## Conceitos-chave

### 1. Princípios de um bom prompt

1. **Seja claro e direto.** Diga exatamente o que você quer.
2. **Dê contexto.** Explique o objetivo, o público e o uso do resultado.
3. **Defina critérios explícitos.** Diga o que é uma resposta boa e o que é uma resposta ruim.
4. **Use tags XML** para separar instruções, dados e exemplos: `<documento>`, `<instrucoes>`, `<exemplos>`.
5. **Dê um papel** no prompt de sistema quando o domínio exige especialização.
6. **Peça raciocínio antes da resposta** em tarefas complexas.

### 2. Critérios explícitos

Prompt fraco:

```text
Revise este código e diga se ele está bom.
```

Prompt forte:

```text
Revise o código em <codigo>. Reporte somente:
1. Erros que causam falha em tempo de execução.
2. Vulnerabilidades de segurança (injeção, exposição de segredos).
Não reporte problemas de estilo.
Para cada problema, informe: linha, severidade (alta/média/baixa) e correção.
```

Critérios vagos produzem muitos falsos positivos. Critérios explícitos reduzem o ruído.

### 3. Few-shot

- Inclua de 2 a 5 exemplos de entrada e saída.
- Use exemplos variados. Inclua casos de borda.
- Coloque os exemplos dentro de `<exemplos>`.
- Os exemplos controlam o formato com mais força que as instruções em texto.

### 4. Saída estruturada

Há três métodos principais, do mais confiável para o menos confiável:

| Método | Descrição |
|---|---|
| **Uso de ferramenta com JSON Schema** | Defina uma ferramenta cujo `input_schema` é o formato desejado. Force o uso com `tool_choice`. O modelo devolve um objeto que segue o schema |
| **Structured outputs** | Recurso da API que restringe a saída a um JSON Schema |
| **Instrução + exemplo + pré-preenchimento** | Peça JSON no prompt e mostre um exemplo. Menos garantias |

Exemplo com ferramenta:

```python
tools = [{
    "name": "registrar_nota_fiscal",
    "description": "Registra os dados extraídos de uma nota fiscal.",
    "input_schema": {
        "type": "object",
        "properties": {
            "cnpj_emitente": {"type": "string"},
            "data_emissao": {"type": "string", "format": "date"},
            "valor_total": {"type": "number"},
            "itens": {"type": "array", "items": {"type": "object"}}
        },
        "required": ["cnpj_emitente", "data_emissao", "valor_total"]
    }
}]

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=2048,
    tools=tools,
    tool_choice={"type": "tool", "name": "registrar_nota_fiscal"},
    messages=[{"role": "user", "content": f"<nota>{texto_nota}</nota>"}],
)
```

### 5. Validação e nova tentativa

1. Valide a saída contra o schema e contra regras de negócio (por exemplo, a soma dos itens é igual ao total).
2. Se a validação falhar, envie ao modelo o erro **específico** e peça a correção.
3. Defina um número máximo de tentativas.
4. Se o limite for atingido, encaminhe o caso para revisão humana.

Atenção: uma nova tentativa sem a mensagem de erro específica raramente corrige o problema.

### 6. Campos ausentes e ambiguidade

- Torne opcionais os campos que podem não existir na fonte.
- Permita `null` em vez de forçar um valor. Um campo obrigatório sem dado na fonte induz o modelo a inventar um valor.
- Inclua um campo para indicar incerteza ou "não encontrado" quando necessário.

### 7. Revisão em múltiplas passagens

- **Passagem 1:** gerar ou extrair.
- **Passagem 2:** revisar com uma instância independente e critérios explícitos.
- Uma instância nova, sem o raciocínio da primeira, detecta mais erros que uma autoavaliação na mesma conversa.

### 8. Processamento em lote

- Use a Message Batches API para extrações em grande volume sem urgência.
- Associe cada pedido a um `custom_id` para relacionar o resultado à entrada.
- Planeje o tratamento dos pedidos com falha no lote.

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| O modelo inventa valores para campos ausentes | Tornar o campo opcional ou anulável |
| O JSON às vezes vem malformado | Usar ferramenta com `input_schema` e `tool_choice` forçado |
| Muitos falsos positivos numa revisão de código | Definir critérios explícitos e categorias a ignorar |
| Formato de saída inconsistente | Adicionar exemplos few-shot |
| Validação falha repetidamente | Reenviar o erro específico; após N tentativas, revisão humana |

## Laboratório

1. Escolha 10 documentos curtos (por exemplo, e-mails ou notas fiscais fictícias).
2. Defina um JSON Schema com campos obrigatórios e opcionais.
3. Implemente a extração com uma ferramenta e `tool_choice` forçado.
4. Implemente um validador com uma regra de negócio.
5. Implemente o ciclo de nova tentativa com a mensagem de erro.
6. Meça a taxa de sucesso antes e depois do ciclo.

## Recursos

| Tipo | Recurso |
|---|---|
| Documentação | [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) |
| Curso | [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api), seções de prompt e avaliação |
| Repositório | [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) |
| Repositório | [anthropics/courses](https://github.com/anthropics/courses) |
| Documentação | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): [tags XML](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#structure-prompts-with-xml-tags), [exemplos](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#use-examples-effectively), [encadeamento](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#chain-complex-prompts) |
| Documentação | [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) |
| Documentação | [Create strong empirical evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) |
| Referência | [JSON Schema: getting started](https://json-schema.org/learn/getting-started-step-by-step) |
| Guia | [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide), DAIR.AI (gratuito) |
| Blog | [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/), Hamel Husain |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`conceito/prompt`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/prompt.md) | revisado | Definição e componentes de um prompt. Seção 1. |
| [`documento/aihero-the-prompt-report`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-the-prompt-report.md) | rascunho | Indicação do estudo The Prompt Report e da sua taxonomia de técnicas. Seções 1 e 3. |
| [`conceito/saida-estruturada`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/saida-estruturada.md) | rascunho | Geração de dados que obedecem a um esquema. Seções 4 a 6. |
| [`conceito/llm-as-a-judge`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/llm-as-a-judge.md) | rascunho | Avaliação por um modelo com rubrica e a calibração contra julgamento humano. Seção 7. |
| [`documento/claude-dev-solving-code-review-at-anthropic`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-solving-code-review-at-anthropic.md) | rascunho | Revisão de código em camadas no time do Claude Code. Seção 7 e cenário de CI. |
| [`conceito/avaliacao-de-sistemas-de-ia`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/avaliacao-de-sistemas-de-ia.md) | revisado | Como medir a taxa de sucesso pedida no laboratório. |
| [`tese/o-salto-vem-do-sistema-nao-do-prompt`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/teses/o-salto-vem-do-sistema-nao-do-prompt.md) | revisado | Tese do autor: o ganho vem do sistema, não de um prompt melhor. Contraponto à seção 1. |

## Autoavaliação

1. Por que tags XML ajudam o modelo a interpretar um prompt?
2. Qual é o método mais confiável para obter JSON válido? Por quê?
3. Um extrator preenche a data de vencimento mesmo quando o documento não a contém. Qual é a causa provável e a correção?
4. Que informação você deve enviar ao modelo numa nova tentativa após uma falha de validação?
5. Por que uma revisão por uma instância independente é melhor que uma autoavaliação na mesma conversa?
