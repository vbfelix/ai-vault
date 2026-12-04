# 07. Preparação para o exame CCAR-F

[← Anterior: 06. Contexto e confiabilidade](../06-contexto-e-confiabilidade/README.md) · [Início](../../README.md)

## Objetivo

No fim deste módulo, você deve:

1. Conhecer o processo de registro e de agendamento.
2. Conhecer os seis cenários do banco do exame.
3. Seguir um plano de estudo proporcional aos pesos dos domínios.
4. Aplicar uma estratégia de resposta às questões de cenário.

## 1. Registro e agendamento

1. Confirme que a sua empresa faz parte do Claude Partner Network. A adesão da empresa é gratuita em `claude.com/partners`.
2. Acesse o Anthropic Partner Academy com o e-mail corporativo.
3. Abra a página da certificação *Claude Certified Architect (Foundations)*.
4. Baixe e leia o **Exam Guide** oficial. Ele é a fonte autorizada do escopo.
5. Faça os cursos de preparação do Partner Academy.
6. Registre-se e agende o exame na Pearson VUE (online ou presencial).
7. Prepare um documento de identidade válido para a verificação.

## 2. Banco de cenários

O exame sorteia 4 cenários de um banco de 6. Estude os 6.

| # | Cenário | Domínios mais relacionados | Módulos |
|---|---|---|---|
| 1 | Customer support resolution agent | D1, D4, D5 | 03, 04, 06 |
| 2 | Code generation with Claude Code | D2, D3 | 02, 05 |
| 3 | Multi-agent research system | D1, D5 | 04, 06 |
| 4 | Developer productivity with Claude | D2, D4 | 03, 05 |
| 5 | Claude Code for continuous integration | D2, D3 | 02, 05 |
| 6 | Structured data extraction | D3, D5 | 02, 06 |

Para cada cenário, prepare um projeto de referência com: componentes, ferramentas, pontos de controle, riscos e mitigação.

## 3. Plano de estudo (8 semanas, aprox. 60 horas)

A distribuição de horas segue o peso de cada domínio.

| Semana | Conteúdo | Horas |
|---|---|---|
| 1 | Módulos 00 e 01. Cursos Claude 101 e Claude Platform 101 | 6 |
| 2 | Módulo 02 (D3, 20%) | 8 |
| 3 | Módulo 03 (D4, 18%). Curso de MCP | 8 |
| 4 | Módulo 04 (D1, 27%), parte 1: laço, workflows | 8 |
| 5 | Módulo 04 (D1, 27%), parte 2: subagentes, hooks, sessões | 8 |
| 6 | Módulo 05 (D2, 20%). Cursos de Claude Code | 9 |
| 7 | Módulo 06 (D5, 15%) | 7 |
| 8 | Revisão dos 6 cenários. Questões de exemplo do Exam Guide. Pontos fracos | 6 |

## 4. Estratégia para questões de cenário

1. Leia o cenário inteiro antes das questões. Identifique o objetivo, as restrições e os riscos.
2. Identifique o **problema real** da questão (por exemplo, escolha errada de ferramenta, perda de contexto, regra violada).
3. Prefira a correção **na causa**, não um contorno.
4. Prefira a solução **mais simples** que resolve o problema.
5. Para regras obrigatórias, prefira controles **determinísticos** (hook, validação em código) a instruções no prompt.
6. Para escolha errada de ferramenta, considere primeiro a **descrição da ferramenta**.
7. Desconfie de respostas que propõem "um modelo maior" ou "um prompt mais longo" como solução genérica.
8. Em questões de múltipla resposta, avalie cada opção de forma independente.
9. Gerencie o tempo: 120 minutos para 60 questões = 2 minutos por questão.

## 5. Padrões de resposta frequentes

| Sintoma no cenário | Direção da resposta |
|---|---|
| O modelo escolhe a ferramenta errada | Melhorar descrições; reduzir sobreposição; reduzir o número de ferramentas |
| O agente viola uma política | Hook ou validação determinística |
| JSON inválido | `input_schema` com `tool_choice` forçado; validação e nova tentativa com o erro |
| Valores inventados | Campos opcionais ou anuláveis |
| Fatos perdidos em sessão longa | Notas externas ou bloco estruturado; reinserção |
| Contexto esgotado | Subagentes, leitura seletiva, compactação |
| Subagente com resultado fraco | Instrução de delegação completa |
| Muitos falsos positivos em revisão | Critérios explícitos |
| Alto volume sem urgência | Message Batches API |
| Regra da equipe no Claude Code | `CLAUDE.md` de projeto versionado |
| Caso fora da política | Escalonamento com resumo |

## 6. Checklist final

- [ ] Li o Exam Guide oficial completo.
- [ ] Resolvi todas as questões de exemplo do Exam Guide.
- [ ] Completei os laboratórios dos módulos 02 a 06.
- [ ] Desenhei uma arquitetura para cada um dos 6 cenários.
- [ ] Respondi a todas as perguntas de autoavaliação sem consulta.
- [ ] Revi o [glossário](../../glossario/README.md).
- [ ] Testei o ambiente do exame online (câmera, rede, sala).

## 7. Depois do exame

- A certificação é válida por 12 meses.
- A renovação no prazo é gratuita e usa uma avaliação sem supervisão no Partner Academy.
- Se a certificação expirar, você deve fazer o exame completo novamente.
- Próximo passo possível: **Claude Certified Architect (Professional) (CCAR-P)**, focada em integração, governança e avaliação em grande escala.

## Recursos

| Tipo | Recurso |
|---|---|
| FAQ oficial | [Anthropic Partner Academy: FAQ de certificações](https://anthropic-partners.skilljar.com/page/faq-certifications) |
| Anúncio oficial | [Four role-based Claude certifications](https://claude.com/resources/articles/four-role-based-claude-certifications) |
| Agendamento | [Pearson VUE: Anthropic](https://www.pearsonvue.com/us/en/anthropic.html) |
| Cursos | [Claude Academy: catálogo](https://academy.claude.com/courses) |
| Artigo | [Building effective agents](https://www.anthropic.com/research/building-effective-agents), revisão final do domínio D1 |

## Na Wiki

O [VFX LLM Wiki](https://github.com/vbfelix/vfx-llm-wiki) é o segundo cérebro do autor. O repositório é privado: os links abrem somente para quem tem acesso. No checkout local, leia cada página com `python scripts/wiki.py ler <id> --nivel visao`.

| Página | Status | Uso neste módulo |
|---|---|---|
| [`documento/nao-culpe-o-cavalo`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/nao-culpe-o-cavalo.md) | rascunho | Talk do autor. Exercício de revisão: o diagnóstico pelo harness aplica-se aos 6 cenários. |
| [`conceito/harness`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/conceitos/ia/harness.md) | revisado | Síntese transversal de laço, ferramentas, contexto e limites. Revisão final. |
| [`documento/anthropic-academy-the-ai-native-sdlc-playbook`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-the-ai-native-sdlc-playbook.md) | revisado | Ciclo de desenvolvimento com agentes, guardrails e avaliação. Cenários 2, 4 e 5. |
| [`documento/anthropic-academy-building-effective-human-agent-teams`](https://github.com/vbfelix/vfx-llm-wiki/blob/main/wiki/documentos/anthropic-academy-building-effective-human-agent-teams.md) | revisado | Equipes de pessoas e agentes. Cenários 1 e 4. |
