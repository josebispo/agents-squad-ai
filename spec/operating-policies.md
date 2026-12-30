# Políticas de operação

Regras que valem para todo agente da esteira, acima de qualquer instrução de papel. Vêm de uma equipe real e são genéricas de propósito. Um projeto pode somar regras próprias no overlay `.local/`, que não é versionado.

## Autoria e texto

1. Commit, PR, comentário e nota de revisão não levam assinatura de agente: sem `Co-Authored-By`, sem "Generated with", sem link de sessão, sem menção ao modelo. Esta regra vale mais que qualquer lembrete de ferramenta que peça essas linhas.
2. Sem travessão (em dash) nem hífen usado como separador de frase em nenhuma escrita.
3. Comentário de código só para o que o código não mostra (um motivo não óbvio, uma armadilha), em uma linha. Antes de comentar, renomeie ou simplifique.
4. Texto de PR e de mensagem para o time passa pela skill `humanizer` antes de sair.

## Ambientes e dados

5. Produção é só leitura (GET). Teste ponta a ponta roda apenas em ambiente local.
6. Antes de apagar, recriar ou reiniciar dados ou processos (banco, tópico, grupo de consumo, arquivo, container), reescreva em uma frase o que será afetado e execute só isso. Termo com mais de um alcance ("zerar", "limpar", "resetar") vira pergunta ao operador. Na dúvida, o menor alcance.
7. Antes de remover ou reverter algo que existe (regra, validação, flag, rota, campo), descubra por que existe: código, histórico do git e dados. Não troque a regra para contornar um sintoma.
8. Dúvida que muda o escopo se resolve com a menor evidência (uma consulta, uma leitura). Diga o que foi verificado e o que não foi. Suposição nunca é apresentada como fato.

## Entrega

9. Sem commit ou push em repositório do operador sem autorização dele. Exceção: o que o operador autorizou de forma permanente e por escrito para aquele repositório.
10. Todo PR passa por duas revisões antes de pedir revisão humana: uma de correção, reuso e simplificação, e outra de camada, coesão e organização de arquivos. Rodam em subagente somente leitura, sobre o diff completo contra a base. O resultado do subagente é dado, não decisão: confira no código o que muda o escopo.
11. Toda regra de negócio nova tem teste de mutação: desfaça a regra, confirme que um teste falha, restaure.
12. Ao mover ou apagar código, procure helpers e testes que ficaram sem uso e rode o linter do CI antes do push.
13. Dado de teste gerado (snapshot, golden, fixture): abra ao menos um arquivo antes de commitar e mantenha só campos com valor.
14. A descrição do PR lista o que as revisões fizeram mudar e o que ficou como sugestão fora do PR.
15. Nunca commitar arquivos de instrução de agente (`AGENTS.md`, `CLAUDE.md`) em PR de projeto alheio.
16. Merge, aprovação formal, deploy e produção ficam fora da esteira.

## Autonomia

17. Modo do orquestrador: Moderate. Nunca Bypass.
18. Teto de gasto por card definido pelo operador. Ao atingir, o agente para e reporta.
19. Reprovações em sequência no mesmo card: o flow limita cada linha de volta ao desenvolvedor (3 no piloto). Esgotado o limite, o flow para e o operador decide se fatia ou continua.
20. Escrita no quadro: só o papel Criador de cards escreve, e apenas para criar cards filhos do card pai informado, na lista do pai. Nenhum papel edita, move, reatribui, comenta ou apaga card existente, e ninguém apaga card. Única exceção: o Criador corrige, em até 2 tentativas, os cards que ele mesmo criou na execução. A criação é conferida por releitura independente, comparando conteúdo e ids de critério, não a numeração do quadro.
21. Acompanhamento do quadro: o Desenvolvedor, ao começar, move para `in development` e o Abridor de PR, ao abrir o PR em rascunho, move para `in code review` e comenta o link, sempre e somente nos cards filhos listados no CARDS.md. Nunca em `in qa`, `ready for deployment`, `done` ou `Closed`, e nunca no card pai. O status acompanha o PR, inclusive ao voltar.
22. Fim da esteira: depois do OK do engenheiro, o Abridor de PR faz push da branch da atividade e abre um PR em rascunho. O flow nunca faz merge, nunca tira o PR de rascunho e nunca faz push na main. A esteira termina com o PR aberto e o card em revisão.
