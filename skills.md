# Skills usadas pelos papéis

Skills são instruções reutilizáveis (`SKILL.md`). Este repo não as redistribui: declara quais cada papel espera e onde obtê-las. Instale-as em `~/.claude/skills/` ou em `.claude/skills/` do projeto.

| Skill | Papel | Para quê | Obrigatória |
|---|---|---|---|
| `humanizer` | desenvolvedor, coordenador | texto de PR e mensagens ao time sem tom de máquina | sim (política 4) |
| `code-simplification` | desenvolvedor | simplificar depois que os testes passam | não |
| `verification-planning` | desenvolvedor, QA | planejar a prova antes de implementar | não |
| `code-review` | reviewer | revisão de correção, reuso e simplificação | sim (política 10) |
| revisão de arquitetura (camada, coesão, arquivos) | reviewer | segunda revisão da política 10 | sim, a do projeto |
| esteira do quadro (mover status e comentar PR) | coordenador, desenvolvedor | manter o quadro em dia | recomendada |

Onde cada uma vive hoje é decisão do operador. Skill sem fonte pública fica no overlay local e o papel segue sem ela, declarando o que deixou de fazer.
