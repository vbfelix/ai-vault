# 05. Configuração e fluxos de trabalho do Claude Code

[← Anterior: 04. Arquitetura de agentes](../04-arquitetura-de-agentes/README.md) · [Próximo: 06. Contexto e confiabilidade →](../06-contexto-e-confiabilidade/README.md)

## Objetivo

No fim deste módulo, você deve:

1. Configurar a hierarquia de arquivos `CLAUDE.md`.
2. Criar comandos personalizados (slash commands) e skills.
3. Configurar regras por caminho (path-specific rules).
4. Escolher entre modo de plano e execução direta.
5. Aplicar refinamento iterativo.
6. Executar o Claude Code em pipelines de CI/CD.

## Relação com o exame

| Domínio | Peso |
|---|---|
| **D2: Claude Code Configuration & Workflows** | **20%** |

Cenários do exame relacionados: *Code generation with Claude Code*, *Developer productivity with Claude*, *Claude Code for continuous integration*.

## Conceitos-chave

### 1. Hierarquia do `CLAUDE.md`

O `CLAUDE.md` é a memória de instruções do projeto. O Claude Code carrega estes arquivos no início da sessão.

| Nível | Local | Uso |
|---|---|---|
| **Usuário** | `~/.claude/CLAUDE.md` | Preferências pessoais em todos os projetos. Não é compartilhado |
| **Projeto** | `./CLAUDE.md` ou `./.claude/CLAUDE.md` | Regras da equipe. É versionado no Git |
| **Subdiretório** | `./pasta/CLAUDE.md` | Regras de uma parte do código. Carregado quando o Claude trabalha nessa pasta |
| **Local** | `CLAUDE.local.md` (fora do Git) | Preferências pessoais num projeto |

Boas práticas:

- Mantenha o arquivo curto e específico.
- Inclua: comandos de build e teste, convenções de código, arquitetura, regras proibidas.
- Use importações (`@caminho/arquivo.md`) para dividir conteúdo extenso.
- Regras da equipe ficam no nível de projeto, não no nível de usuário.

### 2. Regras por caminho

- Regras que se aplicam somente a certos arquivos (por exemplo, `src/api/**`) podem ficar em arquivos de regras com padrão de caminho, ou num `CLAUDE.md` do subdiretório.
- Isto evita carregar instruções irrelevantes no contexto.

### 3. Slash commands e skills

| Recurso | Descrição | Local de projeto |
|---|---|---|
| **Slash command** | Prompt reutilizável chamado pelo usuário com `/nome` | `.claude/commands/` |
| **Skill** | Pasta com `SKILL.md`, instruções e scripts. O Claude carrega a skill quando a tarefa corresponde à descrição | `.claude/skills/` |
| **Subagente** | Agente com prompt, ferramentas e contexto próprios | `.claude/agents/` |

- Use argumentos (`$ARGUMENTS`) em comandos para torná-los reutilizáveis.
- A descrição de uma skill decide quando ela é ativada. Escreva a descrição com cuidado.
- Versione comandos, skills e subagentes no repositório para compartilhar com a equipe.

### 4. Configurações e permissões

- `.claude/settings.json`: configurações do projeto (versionado).
- `.claude/settings.local.json`: configurações pessoais (não versionado).
- Defina listas de ferramentas e comandos permitidos e bloqueados.
- Configure hooks no arquivo de configurações (por exemplo, `PreToolUse`, `PostToolUse`).

### 5. Modo de plano ou execução direta

| Modo | Quando usar |
|---|---|
| **Modo de plano** | Mudança grande, várias partes do código, arquitetura incerta, alto risco. O Claude analisa e propõe um plano sem alterar arquivos |
| **Execução direta** | Mudança pequena, clara e localizada |

### 6. Refinamento iterativo

1. Peça ao Claude que explore o código antes de alterar.
2. Peça um plano.
3. Implemente em etapas pequenas.
4. Dê ao Claude uma forma de verificar o resultado: testes, linter, screenshot.
5. Corrija com feedback específico.

Fornecer um critério de verificação (por exemplo, testes que devem passar) é uma das práticas de maior efeito.

### 7. Claude Code em CI/CD

- Use o modo não interativo: `claude -p "instrução"`.
- Use saída estruturada (por exemplo, `--output-format json`) para processar o resultado no pipeline.
- Restrinja as ferramentas permitidas no pipeline.
- Guarde a chave da API em segredos do CI, nunca no código.
- Casos de uso: revisão automática de pull requests, triagem de issues, geração de testes.
- Para revisão de PR, defina critérios explícitos para reduzir comentários sem valor (ver módulo 02).

```yaml
# Exemplo conceitual de etapa num pipeline
- name: Revisão automática
  run: |
    claude -p "Revise o diff deste PR. Reporte somente erros e falhas de segurança." \
      --output-format json \
      --allowedTools "Read,Grep,Glob"
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

## Decisões de arquitetura

| Situação | Decisão recomendada |
|---|---|
| Regra de código para toda a equipe | `CLAUDE.md` de projeto, versionado |
| Preferência pessoal de estilo | `~/.claude/CLAUDE.md` ou `CLAUDE.local.md` |
| Regra que vale só para `/frontend` | `CLAUDE.md` do subdiretório ou regra por caminho |
| Procedimento repetido por toda a equipe | Slash command ou skill em `.claude/` |
| Refatoração em 30 arquivos | Modo de plano antes da execução |
| Formatador deve rodar após toda edição | Hook `PostToolUse`, não instrução no `CLAUDE.md` |
| Revisão de PR no pipeline | `claude -p` com saída JSON e ferramentas restritas |

## Laboratório

1. Instale o Claude Code e abra um repositório de teste.
2. Execute `/init` para gerar um `CLAUDE.md`. Revise e reduza o conteúdo.
3. Crie um `CLAUDE.md` num subdiretório com uma regra específica.
4. Crie um slash command `/revisar` em `.claude/commands/`.
5. Crie uma skill simples em `.claude/skills/`.
6. Configure um hook que executa o formatador após cada edição.
7. Execute uma tarefa no modo de plano e outra em execução direta. Compare.
8. Execute o Claude Code em modo não interativo num GitHub Action.

## Recursos

| Tipo | Recurso |
|---|---|
| Curso | [Claude Code 101](https://anthropic.skilljar.com/claude-code-101) |
| Curso | [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) |
| Curso | [Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills) |
| Curso | [Introduction to Subagents](https://anthropic.skilljar.com/introduction-to-subagents) |
| Documentação | [Claude Code: overview](https://code.claude.com/docs/en/overview) |
| Artigo | [Claude Code best practices](https://code.claude.com/docs/en/best-practices) |
| Documentação | [Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) · [Settings](https://code.claude.com/docs/en/settings) · [Permissions](https://code.claude.com/docs/en/permissions) |
| Documentação | [Skills](https://code.claude.com/docs/en/skills) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Plugins](https://code.claude.com/docs/en/plugins/overview) |
| Documentação | [Hooks: guia](https://code.claude.com/docs/en/hooks-guide) · [Hooks: referência](https://code.claude.com/docs/en/hooks) |
| Documentação | [Common workflows](https://code.claude.com/docs/en/common-workflows) · [Headless](https://code.claude.com/docs/en/headless) · [GitHub Actions](https://code.claude.com/docs/en/github-actions) |
| Artigo | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) · [Claude Code sandboxing](https://www.anthropic.com/research/claude-code-sandboxing), Anthropic |
| Curso gratuito | [Claude Code: A Highly Agentic Coding Assistant](https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant), DeepLearning.AI |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`ferramenta/claude-code`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/ferramentas/claude-code.md) | revisado | Síntese do Claude Code. Todo o módulo. |
| [`documento/anthropic-academy-claude-code-101`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-claude-code-101.md) | revisado | Anotações do curso Claude Code 101. Todo o módulo. |
| [`documento/anthropic-academy-claude-code-in-action`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-claude-code-in-action.md) | revisado | Anotações do curso Claude Code in Action. Todo o módulo. |
| [`conceito/agents-md`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/agents-md.md) | revisado | Arquivos de instrução persistente, inclusive o CLAUDE.md. Seções 1 e 2. |
| [`documento/aihero-never-run-claude-init`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-never-run-claude-init.md) | rascunho | Contraponto: argumentos contra o `/init` e a favor de um CLAUDE.md quase vazio. Laboratório, passo 2. |
| [`conceito/comando`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/comando.md) | revisado | Invocação explícita de uma operação. Seção 3. |
| [`conceito/agent-skill`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/agent-skill.md) | revisado | Pacote de instruções carregado quando a tarefa corresponde à descrição. Seção 3. |
| [`documento/anthropic-academy-introduction-to-agent-skills`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-introduction-to-agent-skills.md) | revisado | Anotações do curso Introduction to Agent Skills. Seção 3. |
| [`documento/claude-dev-how-we-use-skills`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-how-we-use-skills.md) | rascunho | Categorias de skills e dicas de escrita usadas na Anthropic. Seção 3. |
| [`conceito/plugin`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/plugin.md) | revisado | Pacote que reúne skills, comandos e integrações. Seção 3. |
| [`conceito/hook`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/hook.md) | revisado | Hooks como regra determinística. Seção 4. |
| [`documento/aihero-how-to-use-claude-code-hooks-to-enforce-the-right-cli`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-how-to-use-claude-code-hooks-to-enforce-the-right-cli.md) | rascunho | Hook `PreToolUse` no lugar de instrução no CLAUDE.md. Seção 4. |
| [`conceito/sandbox-de-agentes`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/sandbox-de-agentes.md) | rascunho | Isolamento do processo do agente. Seção 4. |
| [`documento/anthropic-research/claude-code-auto-mode`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-research/claude-code-auto-mode.md) | rascunho | Modo automático: classificadores no lugar de aprovações manuais. Seção 4. |
| [`conceito/plan-mode`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/plan-mode.md) | revisado | Modo de plano. Seção 5. |
| [`documento/aihero-plan-mode-introduction`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/aihero-plan-mode-introduction.md) | rascunho | Introdução prática ao modo de plano. Seção 5. |
| [`conceito/verificacao-de-agentes`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/verificacao-de-agentes.md) | rascunho | Meios para o agente verificar o próprio trabalho. Seção 6. |
| [`documento/claude-dev-how-the-claude-code-team-thinks-about-verification`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-how-the-claude-code-team-thinks-about-verification.md) | rascunho | Tipos de teste que o time do Claude Code usa para verificar. Seção 6. |
| [`documento/claude-dev-solving-code-review-at-anthropic`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/claude-dev-solving-code-review-at-anthropic.md) | rascunho | Sete camadas de revisão, inclusive revisão por IA no CI. Seção 7. |

## Autoavaliação

1. Onde você coloca uma regra que todos os desenvolvedores devem seguir? E uma preferência pessoal?
2. Qual é a diferença entre um slash command e uma skill?
3. Quando você usa o modo de plano?
4. Por que um hook é melhor que uma instrução no `CLAUDE.md` para executar o formatador?
5. Que opções você usa para executar o Claude Code num pipeline de CI?
6. Como você reduz comentários irrelevantes numa revisão automática de PR?
