## Esquemas de Mensagens dos serviços especificadas
| << Serviço Time >> |
| ---------------- |
| + Buscar dados dos jogadores e times |
| + Alterar dados no sistema |
| + Mostrar jogadores do time |
| + Mostrar jogadores por filtro do time |
| + Mostrar informações detalhadas |

| << Serviço Negociar Jogador >> |
| ---------------- |
| + Verificar situação do jogador |
| + Enviar proposta para time |
| + Solicitar nova proposta |

| << Serviço Colocar jogador a venda >> |
| ---------------- |
| + Requisitar informações da venda |
| + Habilitar jogador para venda |

| << Serviço Analisar Jogador >> |
| ---------------- |
| + Analisar dados |

| << Serviço Notificar >> |
| ---------------- |
| + Notificar recusa |
| + Notificar compra |

### Esquema de mensagens

| << Mensagem Dados Time >>  |  |
| ----------------------- |-------|
| - nome |  string |
| - numero jogadores |  int |
| - dados jogadores |  list |

| << Mensagem Dados Proposta >>  |  |
| ----------------------- |-------|
| - valor da proposta |  float |
| - contrato da proposta |  string |

| << Mensagem Dados Venda >>  |  |
| ----------------------- |-------|
| - valor multa da venda |  float |
| - informacao da venda |  string |

| << Mensagem Dados Notificacao >>  |  |
| ----------------------- |-------|
| - resposta da proposta | boolean |

### Interfaces dos Serviços

| << Serviço Time >> |
| ---------------- |
| + Buscar dados dos jogadores e times 
=> input: nome: String
<= output: Dados jogadores : list|
| + Alterar dados no sistema |
| + Mostrar jogadores do time |
| + Mostrar jogadores por filtro do time |
| + Mostrar informações detalhadas |

| << Serviço Negociar Jogador >> |
| ---------------- |
| + Verificar situação do jogador |
| + Enviar proposta para time |
| + Solicitar nova proposta |

| << Serviço Colocar jogador a venda >> |
| ---------------- |
| + Requisitar informações da venda |
| + Habilitar jogador para venda |

| << Serviço Analisar Jogador >> |
| ---------------- |
| + Analisar dados |

| << Serviço Notificar >> |
| ---------------- |
| + Notificar recusa |
| + Notificar compra |
