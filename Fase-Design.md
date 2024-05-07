## Esquemas de Mensagens dos serviços especificadas
| << Serviço Time >> |
| ---------------- |
| + Buscar dados dos jogadores e times |
| + Alterar dados no sistema dos jogares |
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
| + Analisar dados dos jogadores |

| << Serviço Notificar >> |
| ---------------- |
| + Notificar aceitação ou recusa |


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

| << Mensagem Analise Jogador >>  |  |
| ----------------------- |-------|
| - nome time | String |
| - dados estatisticos|  List|

| << Mensagem Dados Notificacao >>  | | 
| ----------------------- |-------|
| - resposta da proposta | boolean |




### Interfaces dos Serviços

| << Serviço Time >> |
| ---------------- |
| + Buscar dados dos jogadores e times  => input: nome: String <= output: Dados jogadores : list|

| << Serviço Time >> |
| ---------------- |
| + Alterar dados no sistema dos jogadores => input: nome jogador: String <= output: Dados jogadores : list|

| << Serviço Time >> |
| ---------------- |
| + Mostrar jogadores por filtro do time  => input: nome time : String <= output: Dados jogadores : list|

| << Serviço Time >> |
| ---------------- |
|  + Notificar aceitação ou recusa => input: nome jogador : String <= output: Dados jogadores : list|





| << Serviço Negociar Jogador >> |
| ---------------- |
| + Verificar situação do jogador => input: nome jogador: String <= output: situação: Bool|


| << Serviço Negociar Jogador >> |
| ---------------- |
|  + Enviar proposta para time => input: nome jogador: String <= output: Proposta: String|


| << Serviço Negociar Jogador >> |
| ---------------- |
|   + Solicitar nova propostas => input: nome jogador: String <= output: Proposta: String|


| << Serviço Colocar jogador a venda >> |
| ---------------- |
|   + Requisitar informações da venda => input: multa: Float <= output: Contrado: String|

| << Serviço Colocar jogador a venda >> |
| ---------------- |
|   + Habilitar jogador para venda => input: Contrato: String <= output: Status: Bool|

|<< Serviço Analisar Jogador >> |
| ---------------- |
| + Analisar dados dos jogadores | => input:  nome time : String <= output: dados analiticos: String|


| << Mensagem Dados Notificacao >> |
| ---------------- |
| + Analisar dados dos jogadores | => input:Resposta : String <= output: Notificação: Bool|




### Políticas e SLA's das Operações dos Serviços
### Serviço Time
* Navegação rápida entre as páginas
* Integração com o API da FIFA
* O serviço deve ser disponível o dia todo
### Serviço Negociar Jogador
* Alta resposta para envio e recebimento da proposta
* Não ocorre a perda de dados ao longo do envio e resposta da proposta
* Acesso restrito apenas as entidades envolvidas na negociação
* Pode ocorrer o envio de proposta em qualquer momento do dia
### Serviço Colocar jogador a venda
* Sistema sempre disponível para colocar jogador a venda
* Alta velocidade na mudança do status do jogador, ou seja, passará a ser um jogador a venda
* Os dados da venda colocado pelo time não sofrem influências externas, pois são protegidos e criptografados
### Serviço Analisar Jogador
* O tempo todo de disponibilidade para visualização dos dados dos jogadores
* Os dados sensíveis dos jogadores não são mostrados para visualização
* Resposta rápida para a amostragem de dados dos jogadores de acordo com os filtros selecionados
### Serviço Notificar
* Envio instantâneo das notificações de proposta aceita ou recusada
* Confirmação do time de notificação recebida
* O sistema responde rápido para o envio das notificações após a resposta de um time por uma proposta


