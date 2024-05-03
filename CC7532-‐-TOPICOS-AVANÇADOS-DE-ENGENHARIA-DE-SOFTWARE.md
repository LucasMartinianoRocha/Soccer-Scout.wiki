
***
## Entrega 1 - Definição de Projeto

**Nome:** Soccer Scout

**Descrição:** O projeto Soccer Scout busca otimizar o recrutamento de atletas por meio de análises estatísticas. Com base em dados, ele auxilia times e técnicos a encontrar jogadores que atendam às necessidades específicas de cada posição, oferecendo uma abordagem eficiente e precisa na seleção de talentos. A utilização de dados estatísticos e de desempenho possibilita decisões mais estratégicas e embasadas, resultando em equipes mais competitivas.

**Justificativa:** O projeto Soccer Scout é fundamental para modernizar e aprimorar o recrutamento de atletas no futebol. Ele oferece uma abordagem mais inclusiva e criteriosa na identificação de talentos, permitindo que jogadores menos conhecidos em ligas menos renomadas sejam descobertos com base em suas estatísticas e estilo de jogo, e não apenas em sua visibilidade na mídia. Isso beneficia os times, especialmente os com orçamentos mais limitados, pois podem contratar jogadores talentosos a preços mais acessíveis. Além disso, a solução oferece oportunidades únicas para jogadores menos conhecidos, que terão a chance de provar seu valor em times maiores e mais reconhecidos. Assim, o Soccer Scout torna o processo de recrutamento mais justo, inclusivo e vantajoso para todos os envolvidos, contribuindo para o crescimento e a competitividade do esporte.

## Entrega 2 - Engenharia de Software Orientada a Serviço - Fase de Modelagem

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

**5 - Especifique os casos de uso, mantendo a consistência entre a sequência das atividades do modelo tobe e a descrição dos fluxos dos casos de uso.**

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
1. O sistema Soccer Scout utiliza algoritmos de IA generativa para analisar e interpretar os dados coletados, identificando padrões de desempenho, pontos fortes e áreas de melhoria do jogador. 
1. Com base na análise dos dados, o sistema Soccer Scout monta um perfil detalhado do jogador, destacando suas habilidades técnicas, táticas e físicas, bem como seu estilo de jogo e características individuais.
* **Fluxo Alternativo:** 
1. Se o jogador de futebol não estiver ativo em competições ou não houver dados estatísticos disponíveis, o sistema Soccer Scout notifica o usuário (time de futebol) sobre a falta de informações e sugere aguardar até que novos dados estejam disponíveis.
* **Pós-condição:** 
1. O sistema Soccer Scout gera com sucesso um perfil completo e detalhado do jogador de futebol, baseado em análises estatísticas e dados de desempenho, pronto para ser utilizado pelo time de futebol no processo de recrutamento e tomada de decisões estratégicas.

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
