## Elaborar a lista de riscos do seu projeto considerando: 3 riscos de pessoas, 3 riscos de projeto e 3 riscos de tecnologia.
### Riscos de Pessoas
* A FIFA não disponibilizar os dados dos times - risco de mercado.
* Algum membro da equipe não comparecer nos dias de desenvolvimento do projeto - risco de equipe
* Os times não estarem dispostos a realizarem negociações no aplicativo - risco de cliente 

### Riscos de Projeto
* Alta lentidão no processo de extrair e armazenar os dados dos times - risco de processo
* O aplicativo não apresenta boa fluidez no controle do tempo de reposta de uma página para outra - risco de requisito
* O sistema ser invadido por algum malware, e assim, vazando dados sensíveis dos times e contratos - risco de requisito

### Riscos de Tecnologia
* O framework utilizado não ser compatível ao API da FIFA - risco de software
* O servidor MySQL não apresentar capacidade no armazenamento dos dados dos times - risco de software
* A equipe apresentar dificuldades para o desenvolvimento com as ferramentas necessárias, como, React para o desenvolvimento do aplicativo e manipulação de dados no MySQL - experiência com tecnologia

## Analisar os riscos usando os critérios de probabilidade e impacto; e gerar a lista de riscos priorizados.
* A FIFA não disponibilizar os dados dos times. Probabilidade: alta e Impacto: alto - Alta importância
* Algum membro da equipe não comparecer nos dias de desenvolvimento do projeto. Probabilidade: média e Impacto: alto - Alta importância
* Os times não estarem dispostos a realizarem negociações no aplicativo. Probabilidade: baixa e Impacto: alto - Média importância
* Alta lentidão no processo de extrair e armazenar os dados dos times. Probabilidade: média e Impacto: alto - Alta importância
* O aplicativo não apresenta boa fluidez no controle do tempo de reposta de uma página para outra. Probabilidade: baixa e Impacto: alto - Média importância
* O sistema ser invadido por algum malware, e assim, vazando dados sensíveis dos times e contratos. Probabilidade: baixa e Impacto: alto - Média importância
* O framework utilizado não ser compatível ao API da FIFA - risco de software. Probabilidade: baixa e Impacto: alto - Média importância
* O servidor MySQL não apresentar capacidade no armazenamento dos dados dos times. Probabilidade: baixa e Impacto: alto - Média importância
* A equipe apresentar dificuldades para o desenvolvimento com as ferramentas necessárias, como, React para o desenvolvimento do aplicativo e manipulação de dados no MySQL. Probabilidade: alta e Impacto: alto - Alta importância

## Definir ações de mitigação e de contingência de acordo com a lista de riscos priorizados.
| Risco | Plano de Mitigação | Plano de Contingência |
|---------------------|--------|---------------|
|  A FIFA não disponibilizar os dados dos times | Realizar conversas e reuniões com a FIFA para se chegar um acordo sobre a utilização dos seus dados | Extrair os dados de outras fonte de dados referentes a times |
|  Algum membro da equipe não comparecer nos dias de desenvolvimento do projeto | Deixar o membro da equipe sempre ciente da importância de sua presença ao longo do desenvolvimento | Demitir esse membro da equipe e substituir, se necessário por um profissional que atenda aos requisitos |
| Os times não estarem dispostos a realizarem negociações no aplicativo | Deixar os times sempre a par do funcionamento e importância da utilização do aplicativo para realizar negociações |  |
| Alta lentidão no processo de extrair e armazenar os dados dos times | Realizar testes de acordo com uma certa quantidade de processamento de dados estipulada  | Mudar para uma ferramenta que atenda a velocidade necessária |
| O aplicativo não apresenta boa fluidez no controle do tempo de reposta de uma página para outra | Alterar o código-fonte do sistema de forma que seja pertinente para melhora de fluidez  | |
| O sistema ser invadido por algum malware, e assim, vazando dados sensíveis dos times e contratos | Adicionar protocolos de segurança para impedir a invasão de malwares  | |
| O framework utilizado não ser compatível ao API da FIFA | Escolher um framework que atenda a compatibilidade  | |
| O servidor MySQL não apresentar capacidade no armazenamento dos dados dos times | Realizar uma limpeza dos dados que não forem utilizados  | |
| A equipe apresentar dificuldades para o desenvolvimento com as ferramentas necessárias, como, React para o desenvolvimento do aplicativo e manipulação de dados no MySQL | Oferecer cursos de treinamento acerca das ferramentas utilizadas  | Adicionar à equipe, uma pessoa com excelente experiência e conhecimento técnico |

## Monitorar os riscos: associar os riscos às fases de ciclo da orientação a serviços
| Descrição do Risco | Probabilidade | Impacto | Plano de Ação | Status |  Fase | 
|---------------------|--------|---------------|----------|--------------|--------------|
| A FIFA não disponibilizar os dados dos times | Alta | Alto | Mitigação: Realizar conversar e reuniões com a FIFA para se chegar um acordo sobre a utilização dos seus dados. Contingência: Extrair os dados de outras fonte de dados referentes a times   | A Realizar | Modelagem | 
| Algum membro da equipe não comparecer nos dias de desenvolvimento do projeto | Média| Alto | Mitigação: Deixar o membro da equipe sempre ciente da importância de sua presença ao longo do desenvolvimento. Contingência: Demitir esse membro da equipe e substituir, se necessário por um profissional que atenda aos requisitos  | A Realizar | Modelagem/Desenvolvimento | 
| Os times não estarem dispostos a realizarem negociações no aplicativo| Baixa| Alto | Mitigação: Deixar os times sempre a par do funcionamento e importância da utilização do aplicativo para realizar negociações.   | A Realizar | Modelagem | 
| Alta lentidão no processo de extrair e armazenar os dados dos times| Média| Alto | Mitigação: Realizar testes de acordo com uma certa quantidade de processamento de dados estipulada. Contingencia: Mudar para uma ferramenta que atenda a velocidade necessária.   | A Realizar | Modelagem |
| O aplicativo não apresenta boa fluidez no controle do tempo de reposta de uma página para outra | Baixa | Alto | Mitigação: Alterar o código-fonte do sistema de forma que seja pertinente para melhora de fluidez.   | A Realizar | Desenvolvimento |
| O sistema ser invadido por algum malware, e assim, vazando dados sensíveis dos times e contratos| Baixa| Alto | Mitigação: Adicionar protocolos de segurança para impedir a invasão de malwares.    | A Realizar | Desenvolvimento | 
| O framework utilizado não ser compatível ao API da FIFA| Baixa| Alto | Mitigação: Escolher um framework que atenda a compatibilidade.    | A Realizar | Desenvolvimento | 
|O servidor MySQL não apresentar capacidade no armazenamento dos dados dos times| Baixa| Alto | Mitigação: Realizar uma limpeza dos dados que não forem utilizados   | A Realizar | Desenvolvimento | 
|A equipe apresentar dificuldades para o desenvolvimento com as ferramentas necessárias, como, React para o desenvolvimento do aplicativo e manipulação de dados no MySQL| Alta| Alto | Mitigação: Oferecer cursos de treinamento acerca das ferramentas utilizadas.  Contingência: Adicionar à equipe, uma pessoa com excelente experiência e conhecimento técnico  | A Realizar | Desenvolvimento | 






 
