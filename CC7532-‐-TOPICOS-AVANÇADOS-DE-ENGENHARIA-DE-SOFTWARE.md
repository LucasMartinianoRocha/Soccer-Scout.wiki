
***
## **Entrega 1 - Definição de Projeto**

**Nome:** Soccer Scout

**Descrição:** O projeto Soccer Scout busca otimizar o recrutamento de atletas por meio de análises estatísticas. Com base em dados, ele auxilia times e técnicos a encontrar jogadores que atendam às necessidades específicas de cada posição, oferecendo uma abordagem eficiente e precisa na seleção de talentos. A utilização de dados estatísticos e de desempenho possibilita decisões mais estratégicas e embasadas, resultando em equipes mais competitivas.

**Justificativa:** O projeto Soccer Scout é fundamental para modernizar e aprimorar o recrutamento de atletas no futebol. Ele oferece uma abordagem mais inclusiva e criteriosa na identificação de talentos, permitindo que jogadores menos conhecidos em ligas menos renomadas sejam descobertos com base em suas estatísticas e estilo de jogo, e não apenas em sua visibilidade na mídia. Isso beneficia os times, especialmente os com orçamentos mais limitados, pois podem contratar jogadores talentosos a preços mais acessíveis. Além disso, a solução oferece oportunidades únicas para jogadores menos conhecidos, que terão a chance de provar seu valor em times maiores e mais reconhecidos. Assim, o Soccer Scout torna o processo de recrutamento mais justo, inclusivo e vantajoso para todos os envolvidos, contribuindo para o crescimento e a competitividade do esporte.

## **Entrega 2 - Engenharia de Software Orientada a Serviço - Fase de Modelagem**

### **1 - Analise o negócio do seu produto e elabore o modelo de processo AS IS.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/fa8c7702-07c2-49d2-ba8b-68b66ef8cd05)

### **2 - Defina as melhorias (mudanças do processo de negócio AS IS) e elabore o modelo de processo TO BE.**

* Eficiência na identificação de talentos;
* Precisão na seleção de jogadores;
* Decisões mais estratégicas e embasadas;
* Equipes mais competitivas;
* Automatização da coleta de dados;
* Análise preditiva de desempenho;
* Integração de plataformas e ferramentas;
* Padronização de relatórios e avaliações;
* Treinamento em análise de dados para olheiros e técnicos;
* Aprimoramento contínuo dos algoritmos e modelos de análise.

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/4223a770-d2d0-4eeb-998b-3a841db443b8)

### **3 - Descreva cada uma das tarefas do modelo de processo TO BE, identificando: nome da tarefa, dados de entrada, sequência de atividades, dados de saída.**

**Obter Dados**
* **Dados de entrada:** Dados pessoais, características físicas e estatística dos jogos realizados pelo atleta;
* **Sequência de atividades:** Buscar, extrair e armazenar os dados de cada atleta;
* **Dados de saída:** Datalake com informações de cada atleta.

**Gerar perfil dos jogadores**
* **Dados de entrada:** Datalake de informações públicas do atleta;
* **Sequência de atividades:** A partir dos dados do atleta irá montar o perfil jurídico, físico e estatístico dos atletas;
* **Dados de saída:** Perfil completo de cada atleta.

**Pesquisar características necessárias**
* **Dados de entrada:** Características físicas e habilidades necessárias;
* **Sequência de atividades:** Irá buscar os perfis que mais se enquadrem nas características fornecidas;
* **Dados de saída:** Lista de atletas recomendados dado a necessidade.

### **4 - A partir do modelo de processo To Be elabore o diagrama de casos de uso.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/0fb7d182-e317-4983-bde0-1505b39634c4)


### **5 - Especifique os casos de uso, mantendo a consistência entre a sequência das atividades do modelo TO BE e a descrição dos fluxos dos casos de uso.**

**UC-01 Realizar login**
* **Atores:** 
1. Time de Futebol
* **Pré-Condição:** 
1. O login deve ser realizado por um funcionário do time de futebol.
* **Fluxo Principal:** 
1. O funcionário do time de futebol acessa o sistema e digita o seu login e senha e acessa a página inicial do sistema.
* **Fluxo Alternativo:** 
1. Se o funcionário do time de futebol não estiver cadastrado deve realizar o cadastro.
* **Pós-condição:**
1. O sistema funcionário acessa a página inicial do sistema Soccer Scout.

**UC-02 Procurar atleta com suas palavras**
* **Atores:** 
1. Time de Futebol
* **Pré-Condição:** 
1. Deve estar logado no sistema.
* **Fluxo Principal:** 
1. O funcionário do time de futebol digita no campo de busca as características que deseja em um atleta e clica no botão de pesquisar.
* **Fluxo Alternativo:** 
1. O funcionário do time de futebol pode pesquisar com filtros pré-definidos pelo sistema, caso não tenha características específicas em mente.
* **Pós-condição:**
1. O sistema apresenta os jogadores que possuem as características pesquisadas.

**UC-03 Escolher atleta**
* **Atores:** 
1. Time de Futebol
* **Pré-Condição:** 
1. Deve ter realizado a pesquisa das características do atleta.
* **Fluxo Principal:** 
1. O funcionário do time de futebol clica em um dos jogadores que apareceram como resultado da busca para visualizar os detalhese os dados deste jogador.
* **Fluxo Alternativo:** 
1. O funcionário do time de futebol pode passar o mouse em cima da foto ou nome dos atletas que aparecerem como resultado da busca para visualização prévia de alguns dados.
* **Pós-condição:**
1. O sistema apresenta a lista de jogadores com as características fornecidas pelo funcionário do time de futebol.

**UC-04 Analisar informações**
* **Atores:** 
1. Time de Futebol
* **Pré-Condição:** 
1. Deve ter escolhido um jogador que apareceu a partir da pesquisa das características do atleta.
* **Fluxo Principal:** 
1. O funcionário do time já na página de um atleta específico vai analisar os dados que o sistema apresenta sobre o atleta para entender se faz sentido com as necessidades do time de futebol.
* **Fluxo Alternativo:** 
1. O funcionário do time de futebol pode voltar para tela inicial e realizar uma nova pesquisa de característsiasdo jogador.
* **Pós-condição:**
1. O sistema apresenta as características físicas, estatísticas, habilidades e dados do jogador.

### **6 - Especifique os requisitos não funcionais do seu produto de software.**

**Desempenho:**
O sistema deve ser capaz de lidar com grandes volumes de dados de forma eficiente, garantindo tempos de resposta rápidos durante a pesquisa e geração de perfis dos jogadores.

**Confiabilidade:**
O sistema deve ser confiável e disponível, minimizando o tempo de inatividade e garantindo a integridade dos dados mesmo em situações de alta demanda.

**Segurança:**
O acesso aos dados dos jogadores e perfis gerados deve ser protegido por medidas de segurança robustas, garantindo a confidencialidade e integridade das informações.

**Escalabilidade:**
O sistema deve ser capaz de escalar horizontalmente para lidar com um aumento no número de usuários e no volume de dados sem comprometer o desempenho.

**Usabilidade:**
A interface do usuário do sistema deve ser intuitiva e de fácil utilização, permitindo que os usuários do time de futebol realizem pesquisas e visualizem os perfis dos jogadores de forma eficiente, mesmo sem experiência técnica avançada.

**Adaptabilidade:**
O sistema deve ser adaptável a diferentes contextos e requisitos dos times de futebol, permitindo a personalização de critérios de pesquisa e perfis de jogadores conforme as necessidades específicas de cada equipe.

**Compatibilidade:**
O sistema deve ser compatível com uma variedade de dispositivos e plataformas, incluindo computadores, tablets e smartphones, garantindo uma experiência consistente em diferentes ambientes de uso.

**Manutenibilidade:**
O código-fonte e a arquitetura do sistema devem ser bem documentados e modularizados, facilitando a manutenção e atualização do software ao longo do tempo.

**Legalidade e Ética:**
O sistema deve estar em conformidade com as leis e regulamentações de proteção de dados, garantindo o uso ético e legal das informações dos jogadores e dos dados estatísticos.

**Performance de IA:**
Os algoritmos de IA utilizados para análise e geração de perfis dos jogadores devem ser eficientes e precisos, garantindo resultados de alta qualidade e relevância para os times de futebol.

**Gestão de Acessos:**
O sistema deve possuir um sistema robusto de gestão de acessos, permitindo que os times de futebol determinem diferentes níveis de permissão para os usuários, garantindo que apenas indivíduos autorizados possam acessar dados sensíveis e realizar ações específicas dentro do sistema. Isso inclui a capacidade de gerenciar perfis de usuário, definir papéis e responsabilidades, e controlar o acesso aos diferentes recursos e funcionalidades do sistema.

## **Entrega 3 - Engenharia de Software Orientada a Serviço - Fase de Análise**

### **1 - Identifique as operações candidatas a serviços a partir do modelo de processo TO BE**

1. **Cadastro de Jogadores:** Permitir que os clubes cadastrem novos jogadores no sistema, inserindo detalhes como nome, idade, posição em campo, etc.
1. **Atualização de Perfil:** Possibilitar a atualização dos detalhes físicos do jogador, detalhes sobre o time em que ele está, salário, data de término do contrato atual, etc.
1. **Registro de Estatísticas:** Permitir o registro das estatísticas dos jogos em que o jogador participou, como gols marcados, assistências, cartões amarelos/vermelhos recebidos, etc.
1. **Análise de Desempenho:** Gerar relatórios ou gráficos com base nas estatísticas dos jogadores, destacando suas principais qualidades e defeitos, comparando seu desempenho em diferentes jogos ou períodos de tempo.
1. **Gestão de Contratos:** Manter um registro dos contratos dos jogadores, incluindo a data de término do contrato atual e a possibilidade de atualização desses dados.
1. **Busca e Visualização de Jogadores:** Permitir a busca e visualização dos perfis dos jogadores com base em diferentes critérios, como nome, posição, time, etc.
1. ****Notificações e Alertas:**** Enviar notificações sobre eventos importantes relacionados aos jogadores, como o término do contrato, mudança de time, etc.
1. **Integração com Outros Sistemas:** Possibilitar a integração com sistemas de gestão de times ou ligas, para obter informações atualizadas sobre os jogadores e os times em que estão.
1. **Suporte ao Cliente:** Oferecer suporte técnico aos usuários do software, ajudando a resolver problemas e responder a dúvidas sobre o funcionamento do sistema.
1. **Segurança e Privacidade:** Garantir a segurança e privacidade dos dados dos jogadores, implementando medidas de proteção contra acesso não autorizado e vazamento de informações confidenciais.

### **2 - Identifique as operações candidatas a serviços a partir da análise dos fluxos dos casos de uso**
1. Autenticação de usuário.
1. Busca de jogadores com base em características.
1. Visualização detalhada de informações de um jogador.
1. Análise de dados de um jogador específico.

### **3 - Análise as operações candidatas do modelo TO BE e; dos fluxos dos casos de uso e defina as operações candidatas a serviço do projeto.**
1. **Autenticação de Usuário:** Serviço responsável por autenticar os usuários que acessam o sistema, permitindo apenas o acesso de usuários autorizados.
1. **Cadastro de Jogadores:** Serviço que permite aos clubes cadastrar novos jogadores no sistema, inserindo detalhes como nome, idade, posição em campo, etc.
1. **Atualização de Perfil:** Serviço que possibilita a atualização dos detalhes físicos do jogador, detalhes sobre o time em que ele está, salário, data de término do contrato atual, etc.
1. **Registro de Estatísticas:** Serviço que permite o registro das estatísticas dos jogos em que o jogador participou, como gols marcados, assistências, cartões amarelos/vermelhos recebidos, etc.
1. **Análise de Desempenho:** Serviço responsável por gerar relatórios ou gráficos com base nas estatísticas dos jogadores, destacando suas principais qualidades e defeitos, comparando seu desempenho em diferentes jogos ou períodos de tempo.
1. **Gestão de Contratos:** Serviço que mantém um registro dos contratos dos jogadores, incluindo a data de término do contrato atual e a possibilidade de atualização desses dados.
1. **Busca e Visualização de Jogadores:** Serviço que permite a busca e visualização dos perfis dos jogadores com base em diferentes critérios, como nome, posição, time, etc.
1. **Notificações e Alertas:** Serviço responsável por enviar notificações sobre eventos importantes relacionados aos jogadores, como o término do contrato, mudança de time, etc.
1. **Integração com Outros Sistemas:** Serviço que possibilita a integração com sistemas de gestão de times ou ligas, para obter informações atualizadas sobre os jogadores e os times em que estão.
1. **Suporte ao Cliente:** Serviço que oferece suporte técnico aos usuários do software, ajudando a resolver problemas e responder a dúvidas sobre o funcionamento do sistema.
1. **Segurança e Privacidade:** Serviço responsável por garantir a segurança e privacidade dos dados dos jogadores, implementando medidas de proteção contra acesso não autorizado e vazamento de informações confidenciais

### **4 - Aplique as técnicas de análise das operações candidatas a serviço e defina os serviços candidatos do projeto: Entidade, Tarefa, Utilitários**

**Autenticação de Usuário:**
* Entidade: Usuário
* Tarefa: Autenticar usuário
* Utilitários: Verificar credenciais, gerar token de autenticação

**Cadastro de Jogadores:**
* Entidade: Jogador
* Tarefa: Cadastrar jogador
* Utilitários: Validar dados do jogador, inserir jogador no sistema

**Atualização de Perfil:**
* Entidade: Jogador
* Tarefa: Atualizar perfil do jogador
* Utilitários: Validar dados atualizados, atualizar informações no sistema

**Registro de Estatísticas:**
* Entidade: Jogador, Estatísticas
* Tarefa: Registrar estatísticas de jogo
* Utilitários: Validar dados estatísticos, inserir estatísticas no sistema

**Análise de Desempenho:**
* Entidade: Jogador, Estatísticas
* Tarefa: Gerar relatório de desempenho
* Utilitários: Analisar estatísticas, criar relatório

**Gestão de Contratos:**
* Entidade: Jogador, Contrato
* Tarefa: Gerenciar contrato do jogador
* Utilitários: Validar dados do contrato, atualizar informações no sistema

**Busca e Visualização de Jogadores:**
* Entidade: Jogador
* Tarefa: Buscar jogador, Visualizar perfil do jogador
* Utilitários: Filtrar jogadores, apresentar perfil do jogador

**Notificações e Alertas:**
* Entidade: Usuário
* Tarefa: Enviar notificações e alertas
* Utilitários: Enviar mensagens, gerar alertas

**Integração com Outros Sistemas:**
* Entidade: Sistema externo
* Tarefa: Integrar com sistema externo
* Utilitários: Estabelecer conexão, trocar informações

**Suporte ao Cliente**:
* Entidade: Usuário
* Tarefa: Prestar suporte técnico
* Utilitários: Responder dúvidas, solucionar problemas

**Segurança e Privacidade:**
* Entidade: Dados do jogador
* Tarefa: Garantir segurança e privacidade
* Utilitários: Implementar medidas de segurança, proteger dados

### **5 - Realize uma análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados (terceiros)**

**01 - Autenticação de Usuário:**
* **Desenvolvimento próprio:** Pode ser desenvolvido internamente, pois é uma parte essencial do sistema e precisa se integrar bem com as demais funcionalidades.

**02 - Cadastro de Jogadores:**
* **Desenvolvimento próprio:** É recomendado o desenvolvimento interno, pois o cadastro de jogadores é uma funcionalidade específica do sistema.

**03 - Atualização de Perfil:**
* **Desenvolvimento próprio:** Recomendado desenvolvimento interno, pois a atualização de perfil precisa se integrar bem com as demais funcionalidades do sistema.

**04 - Registro de Estatísticas:**
* **Reuso de terceiros:** Pode-se considerar o uso de bibliotecas de gráficos, como o Chart.js, para facilitar a apresentação das estatísticas.

**05 - Análise de Desempenho:**
* **Desenvolvimento próprio:** Recomendado desenvolvimento interno, pois a análise de desempenho precisa ser personalizada de acordo com as necessidades do sistema.

**06 - Gestão de Contratos:**
* **Reuso de terceiros:** Pode-se considerar o uso de serviços de gestão de documentos, como o DocuSign, para auxiliar na assinatura e gerenciamento de contratos, desde que haja integração adequada com o sistema.

**07 - Busca e Visualização de Jogadores:**
* **Reuso de terceiros:** Pode-se considerar o uso de bibliotecas de busca, como o Algolia, para facilitar a implementação da busca de jogadores.

**08 - Notificações e Alertas:**
* **Reuso de terceiros:** Pode-se considerar o uso de serviços de notificações push, como o Firebase Cloud Messaging, para enviar notificações para os usuários.

**09 - Integração com Outros Sistemas:**
* **Desenvolvimento próprio:** Pode ser desenvolvido internamente, dependendo da complexidade das integrações necessárias.

**10 - Suporte ao Cliente:**
* **Reuso de terceiros:** Pode-se considerar o uso de plataformas de suporte ao cliente, como o Zendesk, para facilitar o atendimento aos usuários.

**11 - Segurança e Privacidade:**
* **Reuso de terceiros:** Pode-se considerar o uso de serviços de segurança, como o AWS Shield, para proteção contra ataques DDoS, e serviços de criptografia, como o AWS KMS, para garantir a segurança dos dados.

## Entrega 4 - Engenharia de Software Orientada a Serviço - Fase Design

### **1 - Especificar os Esquemas de Mensagens dos serviços**

**01 - Autenticação de Usuário:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/7814ae0c-cdbc-440e-ab10-3ef3a84ba08e)

**02 - Cadastro de Jogadores:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/412d2fa3-fc48-4b59-8351-0e4a389bae5e)

**03 - Atualização de Perfil:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/72fbdc9c-8a8c-4c6c-b02a-2bc3c292c3b2)

**04 - Registro de Estatísticas:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/42969511-e056-482d-8d6f-bfa0cacce3f7)

**05 - Análise de Desempenho:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/7e74d7c7-9ae3-46fa-beb4-671530db9c26)

**06 - Gestão de Contratos:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/92982fc4-9af7-42d6-ba22-3d3bfd3398ac)

**07 - Busca e Visualização de Jogadores:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/f699b978-6c14-4c99-b828-a77b6630c206)

**08 - Notificações e Alertas:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e9216d7d-0f85-46bd-a29d-af45f5ceba43)

**09 - Integração com Outros Sistemas:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/f94d6836-4099-4db2-9bb9-653f15d027a2)

**10 - Suporte ao Cliente:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/c91d1d08-0a79-4585-aa26-f4e8b9606948)

**11 - Segurança e Privacidade:**
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/68441203-90a6-4a3a-9f16-84893f85c397)

### **2 - Especificar as Interfaces dos Serviços**

01 - Autenticação de Usuário:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/055fba93-e825-4871-8862-f8a8af91d3b9)

02 - Cadastro de Jogadores:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/86219837-e4cd-4532-9694-fd85c654e559)

03 - Atualização de Perfil:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e1d9d05d-5b3a-4eae-9361-3b0f7d9267b4)

04 - Registro de Estatísticas:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/bd27fed0-fff1-45ca-884e-d15f51e4d9b5)

05 - Análise de Desempenho:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/dbad5727-5775-46c0-a98a-1af6cf802c9e)

06 - Gestão de Contratos:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/f884e014-45c2-49eb-9c03-7dd60b867792)

07 - Busca e Visualização de Jogadores:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e9275372-af2c-4d5a-b15f-04e98a043846)

08 - Notificações e Alertas:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e93ccf95-3603-42de-9eca-3db34ca998af)

09 - Integração com Outros Sistemas:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/55172f0a-841b-488b-957d-4c5ea0b9d327)

10 - Suporte ao Cliente:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/bef7067c-d320-4527-8572-164afd76e8c3)

11 - Segurança e Privacidade:
> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e320fefd-1b4c-4bd1-8157-014f21e6d101)

### **3 - Especificar as Políticas e SLA's das Operações dos Serviços**

**01 - Autenticação de Usuário:**
* **Política:** A autenticação é realizada através de um processo seguro, utilizando criptografia para proteger as credenciais de login.
* **SLA:** O serviço de autenticação deve estar disponível 24 horas por dia, 7 dias por semana, com um tempo de resposta máximo de 1 segundo.

**02 - Cadastro de Jogadores:**
* **Política:** Os dados inseridos no cadastro de jogadores devem ser verificados quanto à validade e consistência.
* **SLA:** O serviço de cadastro de jogadores deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**03 - Atualização de Perfil:**
* **Política:** As atualizações no perfil dos jogadores devem ser refletidas de forma imediata no sistema.
* **SLA:** O serviço de atualização de perfil deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**04 - Registro de Estatísticas:**
* **Política:** As estatísticas dos jogos devem ser registradas de forma precisa e consistente.
* **SLA:** O serviço de registro de estatísticas deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**05 - Análise de Desempenho:**
* **Política:** A análise de desempenho deve considerar diversos aspectos do jogo e do jogador para gerar insights úteis.
* **SLA:** O serviço de análise de desempenho deve estar disponível todos os dias (24x7), com um tempo de resposta médio de 10 segundos e deve consumir no máximo 90% dos recursos da CPU.

**06 - Gestão de Contratos:**
* **Política:** A gestão de contratos deve manter um histórico detalhado dos contratos dos jogadores.
* **SLA:** O serviço de gestão de contratos deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**07 - Busca e Visualização de Jogadores:**
* **Política:** A busca deve ser flexível e permitir a visualização detalhada dos perfis dos jogadores.
* **SLA:** O serviço de busca e visualização de jogadores deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**08 - Notificações e Alertas:**
* **Política:** As notificações devem ser relevantes e oportunas para os eventos relacionados aos jogadores.
* **SLA:** O serviço de notificações e alertas deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 segundos.

**09 - Integração com Outros Sistemas:**
* **Política:** A integração deve ser robusta e compatível com os sistemas existentes de gestão de times ou ligas.
* **SLA:** O serviço de integração com outros sistemas deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 10 segundos.

**10 - Suporte ao Cliente:**
* **Política:** O suporte deve ser ágil e eficiente na resolução de problemas e dúvidas dos usuários.
* **SLA:** O serviço de suporte ao cliente deve estar disponível durante o horário comercial, com um tempo de resposta máximo de 5 minutos para problemas críticos e 1 hora para dúvidas gerais.

**11 - Segurança e Privacidade:**
* **Política:** A segurança e privacidade dos dados dos jogadores devem ser prioridade, com medidas de proteção contra acesso não autorizado.
* **SLA:** O serviço de segurança e privacidade deve estar disponível 24 horas por dia, 7 dias por semana, com um tempo de resposta máximo de 1 segundo para identificação e resolução de possíveis vulnerabilidades.

### **4 - Elaborar os diagramas UML (Classe) dos serviços**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e89301e6-b3b3-4143-a2fa-4c69b2c89256)

## **Entrega 5 - Engenharia de Software Orientado a Serviço - Fase de Gerenciamento**

### **1 - Escolha um dos serviços do seu projeto.**

**Serviço:** Análise de Desempenho

### **2 - Defina 3 métricas para garantir o funcionamento do seu serviço**

**Métrica 01** 
* **Nome:** Percentual de tempo disponível no dia
* **Frequência:** Diário
* **V1:**Tempo de Atividade Diário
* **V2:**Tempo Total Diário 
* **Fórmula:** ((V1/V2)*100)

**Métrica 02** 
* **Nome:** Tempo médio de resposta
* **Frequência:** Diário
* **V1:** Somatória do tempo de resposta registrado para cada solicitação processada pelo sistema no dia
* **V2:** Número total de solicitações processadas no sistema no dia
* **Fórmula:** V1/V2

**Métrica 03** 
* **Nome:** Porcentagem de uso da CPU
* **Frequência:** Diário
* **V1:** Tempo de CPU usado pelo serviço no dia
* **V2:** Tempo total disponível da CPU no dia
* **Fórmula:** ((V1/V2)*100)


### **3 - Para cada métrica definida especifique um tipo de alerta para a equipe de DEVOPS.**

**Percentual de tempo disponível no dia:** Percentual de tempo disponível do dia abaixo de 99,99%.

**Tempo médio de resposta:** Tempo médio de resposta diário acima 10 segundos.

**Porcentagem de uso da CPU:** Consumo dos recursos da CPU acima de 90% no dia.

### **4 - Para cada métrica e levando em cosiderações os alertas definidos especifique uma possível incidência.**

**Percentual de tempo disponível no dia:** Durante uma atualização de sistema não planejada, ocorre uma interrupção nos serviços, resultando em uma queda na disponibilidade do sistema para 98,55%, abaixo do limiar crítico de 99,99%.

**Tempo médio de resposta:** Durante um pico de tráfego inesperado, o sistema começa a experimentar lentidão e atrasos nas respostas às solicitações. Isso faz com que o tempo médio de resposta aumente gradualmente ao longo do dia, ultrapassando o limiar crítico de 10 segundos.

**Porcentagem de uso da CPU:** Um novo recurso é implantado no sistema sem otimização adequada, resultando em um aumento significativo na utilização da CPU. Isso faz com que a porcentagem de uso da CPU atinja 95%, ultrapassando o limiar crítico de 90%.

### **5 - Para cada incidente especificado determine possíveis ações corretivas.**

**Percentual de tempo disponível no dia:** Ao identificar o problema, a equipe de DevOps deve analisar junto a equipe de gestão de mudanças qual for a causa raiz que causou a indisponibilidade e identificar em qual parte do processo houve falha, após isso deverá implantar uma solução para evitar que o mesmo cenário se repita no futuro.

**Tempo médio de resposta:** Como ação de contingência, a equipe de soluções deverá otimizar os recursos de infraestrutura, adicionando servidores para suportar um cenário de alto tráfego de utilização do sistema, após isso, a equipe de gestão de problemas, deverá estudar a causa raiz que causou o pico de tráfego, e implementar um processo que adicione automaticamente mais servidores em cenários semelhantes no futuro.

**Porcentagem de uso da CPU:** O time de Gestão de Incidentes deverá realizar o rollback do recurso implantado e após isso, o time de Gestão de Problemas deve analisar junto ao time de planejamento e posteriormente com o time de homologação, para entender por qual motivo o novo recurso implantado não continha os níveis necessários de otimização e após isso, deverá realizar um workshop para aculturar os times de planejamento e homologação, a testarem cenários como estes nas próximas implementações. Além disso, deve ser implantado um processo continuo de revisão de cenários de teste/homologação.

### **6 - Defina 4 métricas de negócio que ajudem a identificar o sucesso do projeto orientado a serviço**

**Taxa de Adoção de Serviços:** Mede a proporção de usuários ou clientes que estão utilizando ativamente os serviços oferecidos pelo projeto. Uma alta taxa de adoção indica que os serviços são valorizados e considerados úteis pelos usuários.

**Satisfação do Usuário:** Avalia o nível de satisfação dos usuários com os serviços fornecidos pelo projeto. Pode ser medido por meio de pesquisas de satisfação, feedback direto dos usuários ou análise de comentários e avaliações.

**Taxa de Retenção de Clientes:** Indica a proporção de clientes que continuam utilizando os serviços ao longo do tempo. Uma alta taxa de retenção sugere que os serviços são eficazes e atendem às necessidades dos clientes de forma consistente.

**ROI (Retorno sobre Investimento):** Calcula o retorno financeiro gerado pelo projeto em relação ao investimento inicial. O ROI é uma métrica crítica para avaliar a eficácia e a viabilidade financeira do projeto orientado a serviço.