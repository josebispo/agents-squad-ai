# Flow do squad no Octo (lucasmarujo/octo)

Flow desenhado na aba Flows do app. Cada bloco Agente usa Claude e roda em worktree separado. A atividade entra como texto ao iniciar o flow.

| # | Bloco | Papel | Instrução resumida | Sai para |
|---|---|---|---|---|
| 1 | Agente | refinador | Ler `spec/roles/analyst.md`. Entregar escopo, critérios de aceite verificáveis, camadas e dúvidas. Julga: passou se não há dúvida de negócio aberta. | 2 se passou, 7 se falhou |
| 2 | Agente | desenvolvedor | Ler `spec/roles/developer.md` e as políticas. Implementar, testar, commitar local. Sem push. | 3 |
| 3 | Teste | n/a | Comando de teste do projeto (`runtime.json`). | 4 se passou, 2 se falhou |
| 4 | Agente | QA | Ler `spec/roles/qa.md`. Validar cada critério no SHA, sem editar. Julga. | 5 se passou, 2 se falhou |
| 5 | Agente | reviewer | Ler `spec/roles/reviewer.md`. Diff completo contra a base, mutação das regras novas. Julga. | 6 se passou, 2 se falhou |
| 6 | Você | operador | Revisão humana do diff e do relato. | 8 se sim |
| 7 | Você | operador | Refino bloqueado: decidir a dúvida de negócio. | 1 |
| 8 | Merge | n/a | Junta o worktree na branch do projeto. Sem push. | fim |

- Linhas que voltam ao bloco 2: limite 5 (política 19).
- Teto de gasto por execução: definir antes de ligar.
- Só Claude e Codex julgam; use Claude nos blocos 1, 4 e 5.
- Cada bloco aponta para os arquivos copiados em `.specs/agent-workflow/` do projeto alvo.
- QA e reviewer rodam depois do teste e no mesmo SHA; um commit novo do dev reinicia a partir do bloco 3.

Não verificado: este desenho ainda não rodou. O formato JSON de `octo flow add --file` não foi lido; depois de criar o flow no app, `octo flow show <id> --json` o exporta para versionar aqui.
