## Esquemas de Mensagens dos serviços especificadas
| << Serviço Time >> |
| ---------------- |
| + Buscar dados dos jogadores e times |
| + Mostrar jogadores por filtro do time |
| + Mostrar informações detalhadas do jogador |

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
| + Buscar dados dos jogadores e times  => input: informacao time: String <= output: dados jogadores : list|

| << Serviço Time >> |
| ---------------- |
| + Mostrar jogadores por filtro do time  => input: filtro time : String <= output: dados jogadores : list|

| << Serviço Time >> |
| ---------------- |
|  + Mostrar informações detalhadas do jogador => input: escolha jogador : String <= output: informacao detalhada jogador : list|





| << Serviço Negociar Jogador >> |
| ---------------- |
| + Verificar situação do jogador => input: nome jogador: String <= output: situação do jogador: Bool|


| << Serviço Negociar Jogador >> |
| ---------------- |
|  + Enviar proposta para time => input: proposta: String <= output: resposta: String|


| << Serviço Negociar Jogador >> |
| ---------------- |
|   + Solicitar nova propostas => input: proposta: String <= output: resposta: String|


| << Serviço Colocar jogador a venda >> |
| ---------------- |
|   + Requisitar informações da venda => input: nome jogador: String <= output: informaçao venda: String|

| << Serviço Colocar jogador a venda >> |
| ---------------- |
|   + Habilitar jogador para venda => input: informaçao venda: String <= output: jogador a venda: Bool|



|<< Serviço Analisar Jogador >> |
| ---------------- |
| + Analisar dados dos jogadores => input:  nome jogadores String <= output: dados analiticos dos jogadores: String|



| << Mensagem Dados Notificacao >> |
| ---------------- |
| + Notificar aceitação ou recusa => input: resposta : String <= output: notificação: Bool|




### Políticas e SLA's das Operações dos Serviços
### Serviço Time
* Implementar algoritmo otimizado que garante fluidez do sistema 
* Integração com o API da FIFA
* O serviço deve estar disponível 24h/7 dias da semana
### Serviço Negociar Jogador
* Desenvolvimento de software com tempo de 2 segundos para envio e recebimento de proposta
* Não ocorre a perda de dados ao longo do envio e resposta da proposta
* O sistema deve garantir o envio de proposta 24/7
### Serviço Colocar jogador a venda
* Sistema sempre disponível para colocar jogador a venda
* Os dados da venda são protegidos e criptografados
### Serviço Analisar Jogador
* Disponibilidade de 24h por dia para visualização dos dados dos jogadores
* Os dados sensíveis dos jogadores não são mostrados para visualização
* Tempo de 1 segundo para mostrar dados dos jogadores de acordo com os filtros selecionados
### Serviço Notificar
* Envio de até 10 segundos das notificações de proposta aceita ou recusada


### Diagrama UML
![image](https://github.com/joao-vitor12/Projeto-Software/assets/159142470/5ade4b9b-af08-432c-a46a-73c8469898a2)

***

![image](https://github.com/joao-vitor12/Projeto-Software/assets/159142470/0c385b6c-143c-44cd-8fa0-a143b145d577)

***

![image](https://github.com/joao-vitor12/Projeto-Software/assets/159142470/efaa70ab-b68e-44e8-aba5-17594e7a6e64)

***

![image](https://github.com/joao-vitor12/Projeto-Software/assets/159142470/62367407-32a6-4e10-8ee0-1b63d69dfdd4)

***

![image](https://github.com/joao-vitor12/Projeto-Software/assets/159142470/a0cfd806-b4d5-47d4-8a44-b0233fd15bfd)




