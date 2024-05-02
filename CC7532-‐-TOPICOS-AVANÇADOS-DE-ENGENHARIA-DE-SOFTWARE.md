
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
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-16 Gerar perfil dos jogadores**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-17 Pesquisar características necessárias**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-18 Definir wishlist**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-19 Prospectar atletas**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-20 Oferecer proposta**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-21 Oferecer contraproposta**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição:

**UC-22 Contratar**
* Atores:
* Pré-Condição:
* Fluxo Principal:
* Fluxo Alternativo:
* Pós-condição: