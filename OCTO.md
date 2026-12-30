# OCTO.md

Regras do orquestrador do Octo para a esteira. A spec completa está em `.specs/agent-workflow/`; este arquivo só diz como o orquestrador deve se comportar.

## Modo

Moderate. Nunca Bypass. O orquestrador responde o que estas regras e o card já resolvem e deixa para o operador tudo que for aberto ou irreversível.

## O que o orquestrador pode responder sozinho

- Qual comando de teste, lint ou build usar: está em `runtime.json`.
- Em que ordem seguir os estados: está em `workflow.md`.
- Pedido de releitura de card, de SHA ou de status do PR.

## O que sempre vai para o operador

- Claim de card (`CLAIM_AUTHORIZED`) e `PR_READY`.
- Qualquer escrita em produção, apagar ou recriar dados, tópico, banco, container ou ledger.
- Merge, deploy, criar, apagar ou reatribuir task do quadro.
- Dúvida de negócio que a spec do card não resolve.
- Cinco reprovações seguidas no mesmo card.

## Papéis

Cada agente roda um papel de `.specs/agent-workflow/roles/`, em worktree próprio: coordenador, desenvolvedor, QA e reviewer. QA e reviewer trabalham no mesmo SHA do Draft PR e nunca editam código.

## Políticas

`.specs/agent-workflow/operating-policies.md` vale para todos. Em conflito com um papel, a política vence.

## Gasto

Defina o teto por card nas configurações do Octo. Ao atingir, o agente para e reporta.
