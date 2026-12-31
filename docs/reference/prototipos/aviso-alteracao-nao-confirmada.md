# Protótipo: aviso de alteração não confirmada

> **Finalidade**: referência visual do item 1.13 do [roadmap](../../roadmap-v3.md) · **Criado**: 2026-12-31
> Não é spec nem plano: não aprova comportamento. As telas estão em [`aviso-alteracao-nao-confirmada.html`](aviso-alteracao-nao-confirmada.html) (abra no navegador; HTML estático, sem script).

## Contexto

Em 31/12/2026 a Josy não conseguiu excluir a recorrência de alguns alunos. Pela leitura do código, quando um salvamento anterior não recebe confirmação do servidor (internet instável, timeout), o app guarda uma pendência no aparelho e, enquanto ela existir, cancela qualquer exclusão nova e abre o bloco "Alteração não confirmada" (`assets/js/app-shell/contexto-dados.js`, `iniciarOperacao`; `assets/js/modal-acao-slot.js`, `apresentarRecuperacaoSlot`). O dono avaliou que o caso foi uma intermitência; a melhoria é deixar a informação mais clara.

Falha do Google Agenda não bloqueia a exclusão: o `DELETE` grava no MongoDB e enfileira o evento (Outbox); o envio ao Google acontece no `flush-gcal`. Ressalva observada no código: um `flush-gcal` com resposta fora de 200/404 marca a operação como falha e pode deixar uma pendência mesmo com o Mongo já salvo.

## Telas

1. **Hoje**: o bloco atual ("Sua alteração está guardada neste aparelho. Ela pode já ter sido salva. Verifique no servidor.", botões "Verificar no servidor" e "Usar dados do servidor"). Não diz qual alteração travou, que a exclusão não aconteceu nem qual botão escolher.
2. **Proposta, alteração travada**: faixa discreta no topo ("1 alteração esperando o servidor") e, ao tentar excluir, uma folha que diz que a exclusão ainda não foi feita, mostra a alteração parada (o quê, quando, em qual aparelho) e oferece "Enviar de novo" (principal) ou "Descartar e usar o que está no servidor", com uma linha explicando o efeito de cada um.
3. **Proposta, Google Agenda falhou**: a exclusão vale no app; aparece um aviso curto ("Série excluída. A Google Agenda atualiza sozinha quando a conexão voltar.") e um ponto laranja no topo até o Google alcançar.

## Pontos em aberto

- Texto final e se a faixa do topo aparece sempre ou só ao tentar uma ação.
- Tirar o `flush-gcal` da operação rastreada, para que falha do Google não vire pendência.
- Mostrar a alteração parada exige guardar uma descrição legível na pendência (hoje há `tipo`, `alvos` e `intencao`).
