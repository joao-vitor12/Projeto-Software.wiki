## 1. Identificação de operações candidatas a serviços a partir do modelo de processo To Be

### Negociar Jogador
 
Verificar situação do jogador 

Notificar recusa 

Notificar compra

Alterar dados no sistema 

### Analisar Jogador

Mostrar jogadores

Mostrar jogadores por filtro

Mostrar informações detalhadas

### Cadastrar time

Analisar dados

Buscar dados dos jogadores e times

Armazenar dados no banco de dados


### Colocar jogador a venda

Requisitar informações da venda

Habilitar jogador para venda

## 2. Identificação das operações candidatas a serviços a partir da análise dos fluxos dos casos de uso
### Cadastrar time

Obter informações do time

Verificar as informações 

Realizar cadastro do time

### Colocar jogador a venda

Solicitar informações do jogador

Colocar jogador a venda

### Analisar jogador

Mostrar lista de jogadores

Mostrar lista filtrada de jogadores

Mostrar informações estatísticas e analíticas do jogador selecionado

### Enviar proposta
### Fluxo Principal:

Verificar a situação do jogador

Enviar proposta para time 

Verificar resposta pela proposta

Alterar dados no sistema

### Fluxo Alternativo:

Verificar irregularidade na venda


Notificar que a proposta foi recusada

Solicitar nova proposta

### Receber proposta
### Fluxo Principal:
Notificar envio de proposta

Notificar que a proposta foi aceita 

Alterar dados no sistema


### Fluxo Alternativo:
Notificar que a proposta foi recusada

## 3. Análise das operações candidatas do modelo To Be, dos fluxos dos casos de uso e definição das operações candidatas a serviço do projeto.

Analisar dados

Buscar dados dos jogadores e times

Armazenar dados no banco de dados

Requisitar informações da venda

Habilitar jogador para venda

Mostrar jogadores

Mostrar jogadores por filtro

Mostrar informações detalhadas

Verificar situação do jogador 

Enviar proposta para time 

Notificar recusa 

Solicitar nova proposta

Notificar compra

Alterar dados no sistema 

Verificar irregularidade na venda

## 4. Aplique as técnicas de análise das operações candidatas a serviço e defina os serviços candidatos do projeto: Entidade, Tarefa, Utilitários

### Serviço - Entidade: Time
Buscar dados dos jogadores e times

Alterar dados no sistema 

Mostrar jogadores do time 

Mostrar jogadores por filtro do time

Mostrar informações detalhadas

### Serviço - Tarefa: Colocar jogador a venda
Requisitar informações da venda 

Habilitar jogador para venda 

### Serviço - Tarefa: Negociar Jogador
Verificar situação do jogador

Enviar proposta para time 

Solicitar nova proposta 

### Serviço - Tarefa: Analisar Jogador
Analisar dados

### Serviço - Utilitário: Notificar
Notificar recusa 

Notificar compra 


## 5. Realize uma análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados (terceiros)
### Análise de Gap:
| Serviço Candidato | Operação Candidata | Cenário de Reuso |
|---------------------|--------|----------|
| Time | Buscar dados dos jogadores e times | Implementar |
| Time | Alterar dados no sistema | Implementar |
| Time | Mostrar jogadores do time | Implementar |
| Time | Mostrar jogadores por filtro do time | Implementar |
| Time | Mostrar informações detalhadas | Implementar |
| Colocar jogador a venda | Requisitar informações da venda  | Implementar |
| Colocar jogador a venda | Habilitar jogador para venda   | Implementar |
| Negociar Jogador | Verificar situação do jogador  | Implementar |
| Negociar Jogador | Enviar proposta para time  | Implementar |
| Negociar Jogador | Solicitar nova proposta  | Implementar |
| Analisar Jogador | Analisar dados  | Implementar |
| Notificar | Notificar recusa  | Implementar |
| Notificar | Notificar compra  | Implementar |