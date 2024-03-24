|   | UC - 04 |
| ------------- | ------------- |
| Ator:  | Time Contratante |
| Caso de Uso:  | Enviar Proposta |
| Descrição: | O time contratante envia uma proposta por um jogador para outro time. |
| Pré-Condições: | O jogador deve ser registrado no time ofertado. |
| Pós-Condições: | A proposta será enviada. |

## Fluxo Principal
| Time Ofertante| Sistema |
| ------------- | ------------- |
| 1 - O time contratante requisita enviar proposta para o jogador de um time ofertado.  | 2 - O sistema verifica a situação do jogador. |
|3 - O time contratante envia as informações da proposta  | 4 - O sistema envia a proposta para o outro time e notifica se proposta foi aceita. |
|5- O time contratante é notificado da proposta aceita.  | 6 - O sistema altera os dados no sistema. |



## Fluxo Alternativo
| Time Ofertante | Sistema |
| ------------- | ------------- |
| 1 - O time contratante requisita enviar proposta para o jogador de um time ofertado. | 2 - O sistema verifica que o jogador está com situação irregular para venda.| 
| 3 - O time contratante retorna para o passo 1. | |

## Fluxo Alternativo
| Time Ofertante | Sistema |
| ------------- | ------------- |
| 3 - O time contratante envia as informações da proposta.  | 4 - O sistema notifica que a proposta foi recusada e solicita uma novo proposta|
|5 - O time contratante volta ao passo 3.| 


