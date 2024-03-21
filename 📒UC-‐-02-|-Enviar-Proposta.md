|   | UC - 02 |
| ------------- | ------------- |
| Ator:  | Time Contratante |
| Caso de Uso:  | Enviar Proposta |
| Descrição: | O Time envia uma proposta para um time. |
| Pré-Condições: | O jogador deve estar registrado no app. |
| Pós-Condições: | A proposta será enviada. |

## Fluxo Principal
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - O time contratante requisita enviar proposta para o jogador de um time ofertado.  | 2 - O sistema verifica se time ofertado esta com o jogador a venda|
|3-O time contratante envia as informações da proposta  | 4 - O sistema envia a proposta e notifica se proposta foi aceita|
|5- O time contratante é notificado da proposta aceita  | 6 - O sistema registra o acordo|



## Fluxo Alternativo
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - O time requisita enviar proposta para o jogador de um time.. | 2 - O sistema verifica se time esta jogador esta a venda|
|3-O time não envia a proposta.      | 4 - O sistema requisita que o time que o time envie uma outra proposta e volta para o passo 1 |


## Fluxo Alternativo
| Locatário | Sistema |
| ------------- | ------------- |
| 3 - O time contratante envia informações da proposta.  | 4-O sistema notifica que a proposta foi recusada e solicita uma novo proposta|
|4- O time contratante volta ao passo 3.      | |


