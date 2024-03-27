## Cadastrar Time
| Nome da Tarefa        | Dados de Entrada              | Sequência de Atividades                                        | Dados de Saída                               |
|-----------------------|-------------------------------|----------------------------------------------------------------|----------------------------------------------|
| Informar dados do time e jogadores|   |  O time selecionar a opção de realizar cadastro e preencher um formulário referente à suas informações e dos seus jogadores  |   Dados do time e jogadores   |
| Analisar dados| Dados do time e jogadores | O sistema analisa os dados preenchidos pelo time | Resposta do sistema da verificação dos dados |
| Buscar dados dos jogadores e time |    | O sistema coleta os dados dos jogadores e do time      | Dados coletados dos jogadores e time    |
| Armazenar dados no banco de dados| Informações estatísticas e analíticas dos jogadores|  O sistema armazena os dados do time, como também, as informações estatísticas e analíticas dos jogadores |  |
| Finalizar cadastro | Notificação de cadastro com sucesso |  O time apenas seleciona a opção "Finalizar Cadastro" para voltar à pagina inicial |   |

## Colocar Jogador a Venda
| Nome da Tarefa        | Dados de Entrada              | Sequência de Atividades                                        | Dados de Saída                               |
|-----------------------|-------------------------------|----------------------------------------------------------------|----------------------------------------------|
| Selecionar jogador para venda | Lista de jogadores do time  |   O time ofertado seleciona um jogador e clica na opção "Colocar A Venda"  |   Jogador selecionado para venda    |
| Analisar dados | Jogador selecionado para venda  |   O sistema analisa as informações do jogador   |  |
| Requisitar informações da venda |    |   O sistema solicita as informações de venda desejada pelo time    |     |
| Informar dados da venda |   |       | O time ofertado preenche um formulário com as informações de venda do jogador  |
| Habilitar jogador para venda | Informações de venda do jogador |   O sistema coloca o jogador como a venda   | Dados alterados do jogador |

## Negociar jogador
| Nome da Tarefa        | Dados de Entrada              | Sequência de Atividades                                        | Dados de Saída                               |
|-----------------------|-------------------------------|----------------------------------------------------------------|----------------------------------------------| 
| Enviar proposta pelo jogador | Jogador selecionado para compra |  O time contratante seleciona um jogador para enviar uma proposta     |   Dados da proposta     |
| Verificar situação do jogador | Jogador selecionado para compra  | O sistema verifica as condições daquele jogador para venda  | Situação do jogador |
| Receber proposta |  Dados da proposta  |  O time ofertado recebe notificação da proposta recebida com as informações dela. E após análise, da uma resposta.  |  Resposta pela proposta   |
| Notificar recusa | Resposta da proposta |   O sistema notifica o time contratante que a proposta foi recusada    | Proposta recusada |
| Aceitar compra | Resposta da proposta |   O time ofertado aceita a proposta   | Proposta aceita |
| Notificar compra | Proposta aceita |  O sistema notifica o time contratante que a proposta foi aceita   | Aviso de proposta aceita |
| Alterar dados no sistema | Dados do jogador negociado |  O sistema altera as informações do jogador    | Informações do jogador alterada |
| Finalizar processo | Aviso de processo finalizado |  O time contratante apenas seleciona a opção "Finalizar Compra" para voltar à pagina inicial  |  |

## Analisar Jogador
| Nome da Tarefa        | Dados de Entrada              | Sequência de Atividades                                        | Dados de Saída                               |
|-----------------------|-------------------------------|----------------------------------------------------------------|----------------------------------------------| 
| Ver jogadores |  | O time contratante seleciona a opção "Ver jogadores" | Solicitação para ver jogadores |
| Mostrar jogadores | Solicitação para ver jogadores  |  O sistema mostra lista com todos os jogadores    | Lista de jogadores |
| Filtrar por característica de jogador |  Lista de jogadores  |  O time contratante nas opções de filtro, filtra jogadores por suas características    |  Solicitação para ver jogadores por filtro  |
| Mostrar jogadores por filtro | Solicitação para ver jogadores por filtro  |   O sistema mostra os jogadores de acordo com os filtros selecionados pelo time contratante    | Lista de jogadores por filtro |
| Selecionar jogador | Lista de jogadores por filtro |  O time contratante escolhe um jogador para ver informações detalhadas dele  | Jogador selecionado |
| Mostrar informações detalhadas | Jogador selecionado |  O sistema mostra o jogador com suas informações analíticas detalhadas    | Informações detalhadas do jogador |
| Concluir análise | Informações detalhadas do jogador |  O time analisa e conclui sua análise    |  |