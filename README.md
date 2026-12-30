# agents-squad-ai

Esteira de agentes que leva um card do quadro até um PR pronto para revisão humana, com refinamento, implementação, QA e review independentes. Humano decide o claim e o merge; o resto é dos agentes.

Base: [lucasmarujo/ai-squad](https://github.com/lucasmarujo/ai-squad) (MIT). Runtime sugerido: [lucasmarujo/octo](https://github.com/lucasmarujo/octo), mas a spec é markdown puro e roda em Claude Code sem ele.

## O que há aqui

| Caminho | Conteúdo |
|---|---|
| `spec/` | spec do ai-squad (workflow, papéis, `runtime.json` modelo) mais o que este repo acrescenta |
| `spec/guides/clickup.md` | adaptador de quadro para ClickUp (o ai-squad traz só Jira e Azure DevOps) |
| `spec/operating-policies.md` | políticas que valem para todo agente, acima dos papéis |
| `adapters/claude/agents/` | subagentes do Claude Code (coordenador, desenvolvedor, QA, reviewer) |
| `OCTO.md` | regras do orquestrador do Octo (modo Moderate) |
| `skills.md` | skills que cada papel espera e como obtê-las |
| `STATUS.md` | o que está feito, em andamento e provado |

## Adotar em um projeto

1. Copie `spec/` para `.specs/agent-workflow/` na raiz do projeto e copie `adapters/claude/agents/` para `.claude/agents/`.
2. Preencha `runtime.json`: `grep -n "{{" runtime.json` deve voltar vazio e o JSON deve ser válido. Comando que não se aplica recebe `"n/a"`.
3. Aponte `project.ticketTool.guide` para `guides/clickup.md` e preencha o workspace e a lista.
4. Acrescente `.agent-runtime/` ao `.gitignore` do projeto.
5. Valores e regras específicos do projeto ficam fora do versionamento público, em `.local/` (ignorado neste repo).
6. Instale as skills de `skills.md`.

## Limites conhecidos

A esteira foi montada a partir da leitura dos documentos. Nenhum card real passou por ela ainda; veja `STATUS.md`.

## Licença

MIT. Partes derivadas do ai-squad mantêm o copyright de Lucas Marujo (veja `LICENSE`).
