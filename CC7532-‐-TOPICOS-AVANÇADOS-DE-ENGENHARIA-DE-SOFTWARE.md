
***
## **Entrega 1 - Definição de Projeto**

**Nome:** Soccer Scout

**Descrição:** O projeto Soccer Scout busca otimizar o recrutamento de atletas por meio de análises estatísticas. Com base em dados, ele auxilia times e técnicos a encontrar jogadores que atendam às necessidades específicas de cada posição, oferecendo uma abordagem eficiente e precisa na seleção de talentos. A utilização de dados estatísticos e de desempenho possibilita decisões mais estratégicas e embasadas, resultando em equipes mais competitivas.

**Justificativa:** O projeto Soccer Scout é fundamental para modernizar e aprimorar o recrutamento de atletas no futebol. Ele oferece uma abordagem mais inclusiva e criteriosa na identificação de talentos, permitindo que jogadores menos conhecidos em ligas menos renomadas sejam descobertos com base em suas estatísticas e estilo de jogo, e não apenas em sua visibilidade na mídia. Isso beneficia os times, especialmente os com orçamentos mais limitados, pois podem contratar jogadores talentosos a preços mais acessíveis. Além disso, a solução oferece oportunidades únicas para jogadores menos conhecidos, que terão a chance de provar seu valor em times maiores e mais reconhecidos. Assim, o Soccer Scout torna o processo de recrutamento mais justo, inclusivo e vantajoso para todos os envolvidos, contribuindo para o crescimento e a competitividade do esporte.

## **Entrega 2 - Engenharia de Software Orientada a Serviço - Fase de Modelagem**

**1 - Analise o negócio do seu produto e elabore o modelo de processo AS IS.**

![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/1c0cd5b6-1deb-4374-893b-b5f9008bb540)

**2 - Defina as melhorias (mudanças do processo de negócio AS IS) e elabore o modelo de processo TO BE.**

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

![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/562753e1-e462-431d-8ac8-b634f5af088e)

**3 - Descreva cada uma das tarefas do modelo de processo TO BE, identificando: nome da tarefa, dados de entrada, sequência de atividades, dados de saída.**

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

**4 - A partir do modelo de processo To Be elabore o diagrama de casos de uso.**

![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/0de2a218-9aa0-4d6d-95df-faa68b02bfa2)

![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/0fb7d182-e317-4983-bde0-1505b39634c4)


**5 - Especifique os casos de uso, mantendo a consistência entre a sequência das atividades do modelo TO BE e a descrição dos fluxos dos casos de uso.**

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
1. O funcionário do time de futebol digita no campo de busca as características que deseja em um atleta e clica no botão de pesquisar.
* **Fluxo Alternativo:** 
1. O funcionário do time de futebol pode pesquisar com filtros pré-definidos pelo sistema, caso não tenha características específicas em mente.
* **Pós-condição:**
1. O sistema apresenta os jogadores que possuem as características pesquisadas.




**UC-15 Obter dados**
* **Atores:** 
1. Time de Futebol
1. Jogador de Futebol
* **Pré-Condição:** 
1. O jogador de futebol está ativo em competições ou partidas onde seus dados estatísticos podem ser registrados. 
1. O sistema Soccer Scout possui acesso às fontes de dados relevantes, como registros de jogos, estatísticas de desempenho e outros dados pertinentes.
* **Fluxo Principal:** 
1. O sistema Soccer Scout inicia o processo de obtenção de dados estatísticos de um jogador de futebol. 
1. O sistema Soccer Scout acessa as fontes de dados disponíveis, que podem incluir registros de partidas, estatísticas de desempenho, análises de movimento, entre outros. 
1. O sistema Soccer Scout coleta e compila os dados relevantes do jogador, incluindo estatísticas de gols, assistências, passes completos, interceptações, quilometragem percorrida, entre outros indicadores de desempenho. 
* **Fluxo Alternativo:** 
1. Se o jogador de futebol não estiver ativo em competições ou não houver dados estatísticos disponíveis, o sistema Soccer Scout notifica o usuário (time de futebol) sobre a falta de informações e sugere aguardar até que novos dados estejam disponíveis.
* **Pós-condição:** 
1. O sistema Soccer Scout gera com sucesso um banco de dados completo completo e detalhado com dados do jogador de futebol, pronto para ser utilizado pelo time de futebol no processo de geração de perfil dos jogadores para recrutamento e tomada de decisões estratégicas.

**UC-16 Gerar perfil dos jogadores**
* **Atores:** 
1. Time de Futebol
1. Jogador de Futebol
* **Pré-Condição:**
1. O sistema Soccer Scout possui acesso aos dados estatísticos relevantes de cada jogador de futebol.
* **Fluxo Principal:**
1. O sistema Soccer Scout inicia o processo de geração de perfil dos jogadores de futebol.
1. O sistema Soccer Scout seleciona o jogador para o qual deseja gerar o perfil, com base nos dados estatísticos disponíveis.
1. Utilizando os algoritmos de IA generativa, o sistema Soccer Scout analisa os dados estatísticos do jogador, incluindo suas performances em jogos, estatísticas de desempenho e outras métricas relevantes.
1. O sistema Soccer Scout interpreta os dados e identifica padrões de desempenho, pontos fortes, fraquezas e características individuais do jogador.
1. Com base na análise dos dados, o sistema Soccer Scout gera um perfil detalhado do jogador, destacando suas habilidades técnicas, táticas e físicas, bem como seu estilo de jogo específico e possíveis áreas de desenvolvimento.
1. O perfil gerado é disponibilizado para o time de futebol, que pode acessá-lo para avaliar o jogador e tomar decisões relacionadas a recrutamento, escalação de equipe e estratégias de jogo.
* **Fluxo Alternativo:**
1. Se ocorrer algum erro durante a geração do perfil devido a dados inconsistentes ou incompletos, o sistema Soccer Scout notifica o time de futebol e solicita revisão ou atualização dos dados antes de continuar com o processo.
* **Pós-condição:**
1. O sistema Soccer Scout conclui com sucesso a geração do perfil do jogador de futebol, fornecendo ao time de futebol informações detalhadas e úteis para avaliação e tomada de decisões estratégicas.

**UC-17 Pesquisar características necessárias**
* **Atores:**
1. Time de Futebol
1. Jogador de Futebol
* **Pré-Condição:**
1. O sistema Soccer Scout possui os dados estatísticos de todos os jogadores disponíveis.
1. O perfil de cada jogador já foi gerado pelo sistema Soccer Scout.
* **Fluxo Principal:**
1. O time de futebol acessa o sistema Soccer Scout e inicia o processo de pesquisa por características necessárias em um jogador.
1. O time de futebol especifica as características desejadas em um jogador, como posição em campo, habilidades técnicas, estilo de jogo, idade, histórico de lesões, entre outros critérios relevantes.
1. O sistema Soccer Scout utiliza algoritmos de busca e filtragem para encontrar jogadores que correspondam às características especificadas pelo time de futebol.
1. Com base nos critérios de pesquisa fornecidos, o sistema Soccer Scout lista os jogadores que atendem aos requisitos do time de futebol.
1. O time de futebol revisa a lista de jogadores e examina os perfis detalhados gerados pelo sistema Soccer Scout para cada jogador.
1. Com base nas informações fornecidas nos perfis, o time de futebol avalia os jogadores e identifica aqueles que melhor se encaixam nas necessidades e estratégias da equipe.
1. O time de futebol seleciona o jogador mais adequado com base na pesquisa realizada no sistema Soccer Scout.
* **Fluxo Alternativo:**
1. Se a pesquisa inicial não retornar resultados satisfatórios, o time de futebol pode ajustar os critérios de busca e realizar uma nova pesquisa no sistema Soccer Scout.
* **Pós-condição:**
1. O time de futebol conclui a pesquisa por características necessárias em um jogador utilizando o sistema Soccer Scout, selecionando um jogador que atenda aos requisitos específicos da equipe para recrutamento, escalação de equipe ou outras finalidades estratégicas.

**6 - Especifique os requisitos não funcionais do seu produto de software.**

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

**1 - Identifique as operações candidatas a serviços a partir do modelo de processo To Be**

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



**2 - Identifique as operações candidatas a serviços a partir da análise dos fluxos dos casos de uso**

**3 - Análise as operações candidatas do modelo tobe e; dos fluxos dos casos de uso e defina as operações candidatas a serviço do projeto.**

**4 - Aplique as técnicas de análise das operações candidatas a serviço e defina os serviços candidatos do projeto: Entidade, Tarefa, Utilitários**

**5 - Realize uma análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados (terceiros)**