# AI Vault: trilha de aprendizado em IA com foco na certificação Claude Certified Architect (Foundations)

Este repositório contém uma trilha de estudo sobre IA generativa e sistemas com agentes.
A trilha tem um objetivo final: a aprovação no exame **Claude Certified Architect, Foundations (CCAR-F)**, da Anthropic.

Todo o conteúdo está em formato Markdown (`README.md` por módulo).
Leia os módulos na ordem indicada.

> **Aviso de elegibilidade.** Atualmente, o exame CCAR-F está disponível somente para profissionais de organizações do **Claude Partner Network**. O registro exige um e-mail corporativo de uma empresa parceira. E-mails pessoais não são aceitos. Os cursos gratuitos da Anthropic Academy são abertos a todos.

---

## 1. Dados do exame

| Item | Valor |
|---|---|
| Nome | Claude Certified Architect (Foundations) |
| Código | CCAR-F (versões anteriores: CCA-F, CCA-001) |
| Público-alvo | Arquitetos de soluções que projetam e constroem sistemas com agentes usando Claude |
| Formato | 60 questões de múltipla escolha e de múltipla resposta, baseadas em cenários |
| Cenários | 4 cenários sorteados de um banco de 6 |
| Duração | 120 minutos de prova (aprox. 135 minutos no total, com check-in) |
| Aplicação | Online com supervisão (Pearson OnVUE) ou em centro de testes Pearson |
| Consulta | Proibida. Sem anotações, documentação, assistentes de IA ou tradutor de navegador |
| Nota mínima | 720 numa escala de 100 a 1.000 |
| Idioma | Inglês ou japonês |
| Preço | US$ 125 (antes de desconto de parceiro) |
| Validade | 12 meses. A renovação no prazo é gratuita |

Fonte oficial do escopo: o **Exam Guide** do CCAR-F, disponível na página da certificação no Anthropic Partner Academy.

---

## 2. Domínios do exame e mapa da trilha

| # | Domínio do exame | Peso | Módulo da trilha |
|---|---|---|---|
| Pré | Base conceitual (pré-requisito) | Sem peso | [00. Fundamentos de IA e LLMs](trilha/00-fundamentos/README.md) |
| Pré | Base técnica (pré-requisito) | Sem peso | [01. API do Claude](trilha/01-api-claude/README.md) |
| D3 | Prompt Engineering & Structured Output | 20% | [02. Prompt e saída estruturada](trilha/02-prompt-e-saida-estruturada/README.md) |
| D4 | Tool Design & MCP Integration | 18% | [03. Ferramentas e MCP](trilha/03-ferramentas-e-mcp/README.md) |
| D1 | Agentic Architecture & Orchestration | **27%** | [04. Arquitetura de agentes](trilha/04-arquitetura-de-agentes/README.md) |
| D2 | Claude Code Configuration & Workflows | 20% | [05. Claude Code](trilha/05-claude-code/README.md) |
| D5 | Context Management & Reliability | 15% | [06. Contexto e confiabilidade](trilha/06-contexto-e-confiabilidade/README.md) |
| Final | Preparação final | Sem peso | [07. Preparação para o exame](trilha/07-preparacao-exame/README.md) |

Material de apoio:

- [Recursos oficiais e complementares](recursos/README.md)
- [Glossário](glossario/README.md)
- [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) (repositório privado): cada módulo tem uma seção **Na Wiki** com as páginas relacionadas

### Por que esta ordem

A ordem da trilha não segue a ordem dos pesos. A ordem segue as dependências entre os temas:

1. Os fundamentos e a API são a base de todos os domínios.
2. O prompt e a saída estruturada são a base do uso de ferramentas.
3. As ferramentas e o MCP são a base dos agentes.
4. Os agentes são a base da orquestração no Claude Code.
5. O contexto e a confiabilidade aplicam-se a todos os itens anteriores.

---

## 3. Como usar esta trilha

1. Leia o `README.md` de cada módulo na ordem da tabela.
2. Faça os cursos oficiais indicados em cada módulo.
3. Execute os laboratórios práticos. O exame avalia decisões de projeto, não memorização.
4. Responda às questões de autoavaliação no fim de cada módulo.
5. Marque o seu progresso no checklist abaixo.
6. No fim, siga o plano do [módulo 07](trilha/07-preparacao-exame/README.md).

Estrutura de cada módulo:

- **Objetivo**: o que você deve saber fazer no fim do módulo.
- **Relação com o exame**: domínio e peso.
- **Conceitos-chave**: conteúdo técnico resumido.
- **Decisões de arquitetura**: escolhas que o exame avalia.
- **Laboratório**: exercício prático.
- **Recursos**: cursos, documentação, artigos e materiais gratuitos. Todos os links foram verificados em 04/12/2026.
- **Na Wiki**: páginas do segundo cérebro do autor ([VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki), repositório privado) ligadas a cada seção do módulo.
- **Autoavaliação**: perguntas para revisão.

---

## 4. Checklist de progresso

- [ ] 00. Fundamentos de IA e LLMs
- [ ] 01. API do Claude
- [ ] 02. Prompt e saída estruturada
- [ ] 03. Ferramentas e MCP
- [ ] 04. Arquitetura de agentes
- [ ] 05. Claude Code
- [ ] 06. Contexto e confiabilidade
- [ ] 07. Preparação para o exame
- [ ] Leitura completa do Exam Guide oficial
- [ ] Exame agendado
- [ ] Exame aprovado

---

## 5. Avisos

- Este repositório não é um material oficial da Anthropic.
- Este repositório não contém questões reais do exame. O conteúdo do exame é confidencial.
- As questões de autoavaliação são de autoria própria.
- As informações do exame (preço, formato, elegibilidade) podem mudar. Consulte sempre o Exam Guide e o FAQ oficiais.
- Informações verificadas em: dezembro de 2026.
