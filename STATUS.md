# Status

Atualizado ao fechar cada fase.

| Fase | Estado | Verificado |
|---|---|---|
| 0. Leitura do ai-squad, do Octo e do inventário local | feito | leitura de `workflow.md` parcial: guia Jira, `runtime.json`, `developer.md` lidos por inteiro; demais papéis, só a estrutura |
| 1. Esqueleto do repo, guia ClickUp, adaptadores | feito | `runtime.json` do projeto-piloto em `.local/` é JSON válido e sem `{{`; os subagentes ainda não foram carregados numa sessão nova |
| 2. Políticas e skills | feito em texto | não testado com agente |
| 3. Flow no Octo (lucasmarujo) | montado, 6 blocos, 4 voltas de 3 | conferido no arquivo salvo do app; exportado em `flows/squad.json`; ainda não executado; teto de gasto herdado do padrão, unidade não confirmada |
| 4. Piloto em um card pequeno | pendente | nada provado: sem QA reprovando de fato, sem mutação |

## Não verificado

- Que o Octo lê `OCTO.md` neste formato e consegue iniciar um papel por card.
- Que o MCP do ClickUp anexa arquivos.
- Que os papéis do ai-squad, que citam `CLAUDE.md` e `AGENTS.md`, convivem com as políticas sem conflito.
