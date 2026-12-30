# Guia: cards no ClickUp

Guia adaptador do [workflow](../workflow.md) para projetos cujo quadro (`{{TICKET_TOOL}}`) é o ClickUp. O protocolo é o mesmo: estados, portões, PR, carimbos e registros não mudam. Este guia diz somente como cada operação que o workflow descreve no quadro é feita no ClickUp.

## Acesso

- MCP do ClickUp (`{{TICKET_MCP_NAME}}`), conectado à sessão de quem opera a esteira, no workspace `{{TICKET_WORKSPACE}}` e lista `{{TICKET_PROJECT}}`.
- Toda escrita sai na conta do operador humano que controla os agentes. Não use outra conta nem token alheio.
- Se as ferramentas do MCP não estiverem no catálogo da sessão, pare e informe o bloqueio.
- Antes de converter "hoje", "amanhã" ou "esta semana" em data, leia a hora do usuário no ClickUp (`clickup_get_user`). O relógio do agente pode estar em outro fuso.

## Equivalências

| Workflow (quadro) | ClickUp |
|---|---|
| key do card | id da task (`{{CARD_KEY_PATTERN}}`). Use essa forma em branch, título de PR, mensagens e `.agent-runtime/<id>/`. |
| link do card | URL da task. Em texto, escreva como link com o nome da task, nunca a URL solta. |
| responsável | assignee, resolvido por `clickup_resolve_assignees`. Confirme com o operador antes do primeiro claim; nunca adivinhe. |
| status | status da lista, alterado por `clickup_update_task` com o texto exato do status |
| iteração ativa | a lista de sprint ativa, confirmada na fonte |
| comentário | comentário da task (`clickup_create_task_comment`) |
| anexo de evidência | anexo da task (`clickup_attach_task_file`) |
| vínculo entre cards | dependência ou link entre tasks |
| vínculo com o PR | URL do PR no comentário da task, e a URL da task numa linha própria na descrição do PR |

## Status

Use o texto exato do status da lista, incluindo maiúsculas e minúsculas. Preencha a tabela "Boards em uso" no projeto (o exemplo abaixo é o de um fluxo comum).

| Estado da esteira | Status no ClickUp (exemplo) |
|---|---|
| `REFINING`, `REFINED` | `in refine` |
| `CLAIMED`, `IN_DEVELOPMENT` | `in development` |
| `DRAFT_PR_OPEN` com as duas revisões feitas, em QA e review | `in code review` |
| reprovado por QA ou review | `in development` (comente o motivo) |
| `PR_READY` | `in code review`, aguardando humano |
| bloqueio externo | `blocked` (comente o motivo) |

`ready for deployment`, `done` e qualquer status posterior a merge exigem evidência e confirmação humana. A esteira não faz merge nem deploy, então nunca os move sozinha.

Nunca volte um status sem dizer por quê no comentário. Nunca mova task de outra pessoa.

## Claim

1. Releia responsável e status imediatamente antes de gravar. Se mudaram, emita `CLAIM_CONFLICT` sem mutação.
2. Atribua o operador e mova para o status de trabalho.
3. Releia a task com `clickup_get_task`, de forma independente, e confirme os dois campos antes de criar branch e worktree.

## Escrita e releitura

- Create e update não provam nada; só a leitura independente. Confira descrição, status e assignee depois de gravar, porque automações da lista podem alterá-los.
- Comentários seguem o §14 do workflow (até quinze linhas, sem tabela de gates).
- Criar, apagar ou reatribuir tasks só com autorização explícita do operador para aquele item.

## Evidência

Anexe pelo MCP. Se o anexo falhar, registre o bloqueio no comentário, preserve os arquivos em `.agent-runtime/<id>/evidencias/` e não afirme que anexou.
