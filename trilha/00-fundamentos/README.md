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

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`conceito/modelo-de-linguagem-de-grande-escala`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/modelo-de-linguagem-de-grande-escala.md) | revisado | Definição de LLM, fases de treino e limites. Seções 1 e 5. |
| [`conceito/atencao`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/atencao.md) | revisado | Mecanismo do Transformer que pondera as partes do contexto. Seção 1. |
| [`conceito/constituicao-do-claude`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/constituicao-do-claude.md) | rascunho | Documento de princípios que a Anthropic usa no treino do Claude. Seção 1, pós-treinamento. |
| [`conceito/token`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/token.md) | revisado | Unidade de custo e de limite da API. Seção 2. |
| [`conceito/tokenizacao`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/tokenizacao.md) | revisado | Como o texto vira tokens. Seção 2. |
| [`conceito/janela-de-contexto`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/janela-de-contexto.md) | revisado | Limite de tokens por chamada e janela como recurso escasso. Seção 3. |
| [`documento/anthropic-academy-intro-to-ai-capabilities-and-limitations`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-intro-to-ai-capabilities-and-limitations.md) | revisado | Anotações do curso AI Capabilities and Limitations. Seção 5. |
| [`conceito/sicofancia-de-llm`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/sicofancia-de-llm.md) | rascunho | Limitação: o modelo concorda com quem pergunta. Complementa a seção 5. |
| [`conceito/aprendizado-por-atalho`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/aprendizado-por-atalho.md) | rascunho | Limitação: regra de decisão apoiada numa pista superficial. Complementa a seção 5. |
| [`conceito/4d-framework`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/4d-framework.md) | revisado | As quatro competências do AI Fluency. Seção 6. |
| [`documento/anthropic-academy-ai-fluency-framework-and-foundations`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-ai-fluency-framework-and-foundations.md) | revisado | Anotações do curso AI Fluency. Seção 6. |

## Autoavaliação

1. Por que uma aplicação deve reenviar o histórico de mensagens em cada chamada?
2. Que elementos ocupam espaço na janela de contexto?
3. Qual é a diferença entre pré-treinamento e pós-treinamento?
4. Dê um exemplo de tarefa que você não deve delegar a um LLM sem revisão humana. Justifique.
5. Que parâmetro você deve ajustar para obter respostas mais consistentes numa tarefa de classificação?
