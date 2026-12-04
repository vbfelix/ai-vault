# 00. Fundamentos de IA e LLMs

[← Início](../../README.md) · [Próximo: 01. API do Claude →](../01-api-claude/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Explicar como um modelo de linguagem grande (LLM) gera texto.
2. Explicar os conceitos de token, janela de contexto e temperatura.
3. Identificar as capacidades e as limitações de um LLM.
4. Aplicar o framework AI Fluency (4D) no trabalho com IA.

## Relação com o exame

Este módulo não corresponde a um domínio do exame. Ele é um pré-requisito para todos os domínios.

## Conceitos-chave

### 1. Como um LLM funciona

- Um LLM é uma rede neural do tipo *transformer*.
- O modelo recebe uma sequência de tokens e calcula a probabilidade do próximo token.
- O modelo gera texto token a token. Cada token gerado entra na sequência de entrada do passo seguinte.
- O treinamento tem duas fases principais:
  1. **Pré-treinamento**: o modelo aprende padrões de linguagem a partir de grandes volumes de texto.
  2. **Pós-treinamento**: o modelo aprende a seguir instruções e a agir de modo seguro (por exemplo, RLHF e Constitutional AI).

### 2. Tokens

- Um token é uma unidade de texto. Um token pode ser uma palavra, parte de uma palavra ou um sinal.
- O custo e os limites da API são calculados em tokens.
- Textos em português usam, em geral, mais tokens que o mesmo texto em inglês.

### 3. Janela de contexto

- A janela de contexto é a quantidade máxima de tokens que o modelo processa numa única chamada.
- A janela inclui: prompt de sistema, histórico de mensagens, definições de ferramentas, resultados de ferramentas e a resposta.
- O modelo não tem memória entre chamadas. A aplicação deve enviar o contexto necessário em cada chamada.

### 4. Parâmetros de geração

| Parâmetro | Função |
|---|---|
| `max_tokens` | Limite de tokens na resposta |
| `temperature` | Controla a aleatoriedade. Valores baixos produzem respostas mais deterministas |
| `stop_sequences` | Sequências que interrompem a geração |

### 5. Capacidades e limitações

| Capacidades | Limitações |
|---|---|
| Raciocínio sobre texto e código | Alucinação (afirmações falsas com aparência de verdade) |
| Sumarização, extração, classificação | Data de corte do conhecimento |
| Uso de ferramentas externas | Ausência de memória entre chamadas |
| Análise de imagens e documentos | Sensibilidade à formulação do prompt |

### 6. AI Fluency: framework 4D

O framework AI Fluency da Anthropic define quatro competências:

1. **Delegation**: decidir que trabalho a IA faz e que trabalho o humano faz.
2. **Description**: descrever a tarefa, o contexto e o resultado esperado.
3. **Discernment**: avaliar a qualidade e a precisão da saída.
4. **Diligence**: assumir a responsabilidade pelo uso e pelo resultado.

## Laboratório

1. Abra o Claude (claude.ai).
2. Peça ao modelo um fato muito específico e pouco conhecido. Verifique a resposta numa fonte confiável.
3. Envie o mesmo pedido duas vezes. Compare as respostas.
4. Registre, num arquivo `notas.md`, um exemplo de alucinação e um exemplo de resposta correta.

## Recursos

| Tipo | Recurso |
|---|---|
| Curso | [AI Capabilities and Limitations](https://anthropic.skilljar.com/ai-capabilities-and-limitations) |
| Curso | [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) |
| Curso | [Claude 101](https://anthropic.skilljar.com/claude-101) |
| Vídeo | [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g), Andrej Karpathy (gratuito) |
| Vídeo | [Large Language Models explained briefly](https://3blue1brown.substack.com/p/large-language-models-explained-briefly), 3Blue1Brown (gratuito) |
| Artigo | [Tracing the thoughts of a large language model](https://www.anthropic.com/research/tracing-thoughts-language-model), Anthropic |
| Artigo | [Constitutional AI: Harmlessness from AI Feedback](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback), Anthropic |
| Documentação | [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) |

## Leituras complementares

| Tipo | Recurso | Uso neste módulo |
|---|---|---|
| Artigo científico | [Attention Is All You Need](https://arxiv.org/abs/1706.03762), Vaswani et al., 2017 | Origem do Transformer e do mecanismo de atenção. Seção 1. |
| Curso gratuito | [Tokenizers](https://huggingface.co/learn/llm-course/chapter2/4), Hugging Face LLM Course | Como o texto vira tokens. Seção 2. |

## Autoavaliação

1. Por que uma aplicação deve reenviar o histórico de mensagens em cada chamada?
2. Que elementos ocupam espaço na janela de contexto?
3. Qual é a diferença entre pré-treinamento e pós-treinamento?
4. Dê um exemplo de tarefa que você não deve delegar a um LLM sem revisão humana. Justifique.
5. Que parâmetro você deve ajustar para obter respostas mais consistentes numa tarefa de classificação?
