## Serviço tarefa para gerenciamento
* Analisar jogador

## 3 métricas para garantir o funcionamento serviço
1. Tempo médio para mostrar dados dos jogadores: tempo que a operação utiliza para mostrar as informações dos jogadores de acordo com a busca do usuário.

2. Porcentagem de dados consistentes com as informações do banco de dados: Porcentagem de dados dos jogadores que esta operação disponibiliza a partir do uso de banco de dados

3. Número de dados sigilosos dos jogadores mostrados para visualização: quantidade de dados sigilosos disponíveis para serem analisados pelos usuários

### Alerta para a equipe de DEVOPS de acordo com cada métrica
1. Enviar uma mensagem para a equipe de suporte caso o tempo de mostrar os dados ultrapasse 1 segundo em mais de uma ocasião em um intervalo de 10 minutos.

2. Notificar a equipe de DEV caso a porcentagem de dados inconsistentes disponíveis para análise seja no mínimo 2%. 

3. Notificar a equipe de desenvolvedores com mensagem de alerta caso o número de informações sigilosas mostradas para o usuário seja acima de 0.

### Especificação de possível incidência
1. Um congestionamento de usuários uma vez que o sistema terá um acúmulo de requisições por conta da demora do acesso as informações.

2. Problema na análise dos jogadores, já que o sistema apresenta informações inconsistentes.

3. Falta de confiabilidade do sistema pelo fato de mostrar dados sensíveis.

### Especificação de ações corretivas
1. Realizar uma otimização do sistema para evitar gargalos.

2. Reprocessamento dos dados e verificar a consistência dos dados.

3. Verificar se os dados sensíveis estão privados, e caso ocorra vazamento de dados sensíveis, realizar a ocultação ou remoção dessas informações.

## 4 métricas de negócio - identificação do sucesso do projeto orientado a serviço.
1. Quantidade de propostas enviadas por um time contratante ser em média 10 por mês 

2. Quantidade de jogadores postos a venda ser de no mínimo 50 por mês

3. Quantidade de times cadastrados no aplicativo ser acima de 60

4. Número de jogadores negociados maior que 5 por mês
 

