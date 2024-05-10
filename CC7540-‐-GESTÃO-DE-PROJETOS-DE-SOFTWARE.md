# **Entrega 1 ‐ Fase de Iniciação de Projeto**

### **1 - Elaborar o Modelo Canvas do seu Projeto**
### **2 - Publicar as informações no seu repositório**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/c547e411-e3bf-4606-900a-a9959e49b8ed)

# **Entrega 2 - Gerenciamento de Configuração de Software**

### **1 - Itens de configuração de software (atributos para identificação dos ICS)**
### **2 - Critérios de Organizaçao do Repositório do Projeto**

O projeto será estruturado e organizado através do Repositório da Equipe no GitHub e será atualizado conforme as demandas.

### **3 - Processo de controle de alteraçoes**

O Processo de Controle de Alterações será realizado através do cumprimento das etapas descritas abaixo, para cada mudança necessária.

1. **Identificação da Mudança:** Toda mudança no projeto deve ser identificada e documentada. Isso será feito através deste repositório no GitHub.
1. **Avaliação da Mudança:** A mudança será avaliada para determinar seu impacto no projeto. Isso inclui considerar os requisitos, prazos, custos e recursos necessários para implementar a mudança.
1. **Aprovação da Mudança:** A mudança será pré-aprovada por um dos integrantes da equipe de desenvolvimento, mas a aprovação final será responsabilidade do Gerente do projeto, para garantir que apenas mudanças autorizadas sejam realizadas.
1. **Implementação da Mudança:** Após a aprovação, a mudança será implementada de acordo com os procedimentos e padrões estabelecidos pelo projeto.
1. **Teste da Mudança:** Após a implementação, a mudança será testada para garantir que não haja efeitos adversos no projeto.
1. **Registro da Mudança:** Todas as mudanças serão registradas de forma clara e precisa, incluindo informações como a natureza da mudança, data de implementação e responsáveis pela mudança.
1. **Comunicação da Mudança:** As mudanças implementadas serão comunicadas a todas as partes interessadas relevantes, como a equipe de desenvolvimento, gerência, usuários finais, etc.
1. **Revisão e Ajuste:** Periodicamente, o processo de controle de alterações deve ser revisado para garantir sua eficácia e fazer ajustes conforme necessário para melhorar o processo.

### **4 - Processo de versionamento**

No projeto, vamos usar o _Semantic Versioning_ com três números (por exemplo, 1.0.0) e o GitHub para controlar. Vamos desenvolver em _branches_, mantendo o principal (_master_ ou _main_) estável. Os commits terão descrições claras, e usaremos tags para marcar as versões estáveis. Vamos gerenciar as dependências, escrever notas de lançamento e automatizar a implantação. Além disso, o acesso ao repositório será controlado diretamente pelo Gerente do projeto (Lucas Rocha).

# **Entrega 3.1 - Plano de Projeto - Escopo**

### **1 - Descrever os requisitos do usuário usando o modelo de histórias**

* **H01:** Como clube de futebol de baixa receita, eu quero uma ferramenta que me ajude a identificar e contratar atletas de qualidade a um custo acessível, para que eu possa renovar meu elenco de forma eficiente.
* **H02:** Como treinador de futebol, eu quero uma ferramenta que me forneça informações detalhadas sobre os atletas disponíveis, incluindo estatísticas de desempenho, para que eu possa fazer escolhas assertivas ao montar o time.
* **H03:** Como atleta de campeonatos inferiores, eu quero uma plataforma que me ajude a encontrar oportunidades de contrato em clubes maiores, para que eu possa progredir em minha carreira no futebol.
* **H04:** Como equipe de scouting de um clube de futebol, eu quero uma ferramenta que me forneça análises detalhadas sobre os atletas potenciais, para que eu possa recomendar contratações que fortaleçam o time.

### **2 - Descrever os critérios de aceite das histórias**

* **H01:** A ferramenta deve permitir ao clube de futebol encontrar e contatar atletas com base em critérios como posição, idade, estatísticas de desempenho e valor de mercado.
* **H02:** A ferramenta deve apresentar informações detalhadas sobre os atletas, incluindo estatísticas de desempenho, histórico de lesões, perfil físico e preferências táticas.
* **H03:** A plataforma deve permitir que atletas de campeonatos inferiores sejam cadastrados.
* **H04:** A ferramenta deve gerar análises detalhadas sobre atletas potenciais, incluindo pontos fortes, áreas de melhoria, compatibilidade com o estilo de jogo da equipe e comparações com outros atletas.

### **3 - Definir o escopo inicial do projeto: backlog do produto: funcionalidades devidamente identificadas e priorizadas.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/794a5988-7845-454f-837b-9a660103d8bb)

### **4 - Colocar as informações no repositório do projeto e publicar o link.**

# **Entrega 3.2 - Plano de Projeto: Estimativas**

### **1 - Estime os PNAs, analisando para cada caso de uso: tipo de interação, regras de negócio, entidades e tipo de manipulação.**

**UC01 - Cadastrar Clube:**
* **Tipo de Interação:** Entrada de dados
* **Regras de Negócio:** Validação dos dados de cadastro 
* **Entidades:** Clube
* **Tipo de Manipulação:** Alta

**UC02 - Cadastrar Atleta:**
* **Tipo de Interação:** Entrada de dados
* **Regras de Negócio:** Validação dos dados de cadastro
* **Entidades:** Atleta
* **Tipo de Manipulação:** Alta

**UC03 - Buscar Atletas:**
* **Tipo de Interação:** Consulta
* **Regras de Negócio:** Critérios de busca e apresentação dos resultados
* **Entidades:** Atleta
* **Tipo de Manipulação:** Média

**UC04 - Visualizar Perfil de Atleta:**
* **Tipo de Interação:** Consulta
* **Regras de Negócio:** Apresentação do perfil detalhado do atleta
* **Entidades:** Atleta
* **Tipo de Manipulação:** Baixa

**UC05 - Visualizar Atualizações em Tempo Real:**
* **Tipo de Interação:** Consulta
* **Regras de Negócio:** Apresentação das atualizações em tempo real
* **Entidades:** Dados de atualizações
* **Tipo de Manipulação:** Baixa

**UC06 - Gerar Análises de Atletas:**
* **Tipo de Interação:** Processamento de dados
* **Regras de Negócio:** Geração de análises detalhadas
* **Entidades:** Atleta, análise
* **Tipo de Manipulação:** Alta

**UC07 - Avaliar Atletas:**
* **Tipo de Interação:** Entrada de dados
* **Regras de Negócio:** Avaliação do desempenho dos atletas
* **Entidades:** Atleta, avaliação
* **Tipo de Manipulação:** Alta

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/e99ae97c-bdec-48da-ac4e-c7d49ba186a8)

### **2 - Calcule o valor dos PUCs usando o valor do DA=23**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/c989df64-a34e-4371-b942-94692b849b0c)

### **3 - Calcule o esforço, prazo e custo do projeto levando em consideração: tamanho da equipe, valor hora de trabalho = 0,00, jornada de trabalho de 8 horas e uma estimativa de 20horas por PUC.**

* **Tamanho da equipe:** 2
* **Valor da Hora:** R$ 70,00
* **Jornada:** 8 horas
* **Produtividade:** 20 horas/PUC
* **Total PUC:** 31,94
* **Esforço:** 638,8 horas
* **Prazo:** 39,93 dias
* **Custo:** R$ 89.432,00

### **4 - Publique as estimativas na wiki do git e publique o link.**

# **Tarefa 3.3 - Plano de Projeto: identificar Riscos**

### **1 - Elaborar a lista de riscos do seu projeto considerando: 3 riscos de pessoas, 3 riscos de projeto e 3 riscos de tecnologia.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/698a6084-9807-40a7-87ba-7225eae402ae)

### **2 - Analisar os riscos usando os critérios de probabilidade e impacto; e gerar a lista de riscos prioprizados.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/079aef1c-f6c2-4660-9114-0d78e763086c)

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/bfea47e9-c0be-488d-9fb5-a18181381c60)

### **3 - Definir ações de mitigação e de contigência de acordo com a lista de riscos priorizados.**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/1589bab0-10ec-4b5e-908a-10c15a12b8c5)

### **4 - Monitorar os riscos: associar os riscos às fases de ciclo da orientação a serviços.**

**Fase 1 - Modelagem:**

* **Risco de falta de capacitação da equipe:** Pode impactar a qualidade e a precisão da modelagem, resultando em modelos inadequados ou incompletos.
* **Risco de conflitos de interesse entre os stakeholders:** Pode dificultar a definição de requisitos claros e consensuais para a modelagem.

**Fase 2 - Análise:**

* **Risco de escopo mal definido:** Pode levar a análises incompletas ou imprecisas, resultando em soluções que não atendem às necessidades reais.
* **Risco de falta de comunicação eficaz:** Pode resultar em mal-entendidos sobre os requisitos e objetivos da análise.

**Fase 3 - Design:**

* **Risco de orçamento insuficiente:** Pode limitar a capacidade de realizar um design abrangente e eficaz, levando a soluções subdimensionadas ou inadequadas.
* **Risco de indisponibilidade devido à obsolescência sistêmica:** Pode resultar em escolhas de design que dependem de tecnologias ou componentes que se tornarão obsoletos rapidamente.

**Fase 4 - Gerenciamento:**

* **Risco de rotatividade da equipe:** Pode afetar a continuidade e a qualidade do gerenciamento do projeto, especialmente se membros-chave da equipe saírem.
* **Risco de falhas na integração de sistemas:** Pode resultar em dificuldades na implantação e operação do sistema, caso as integrações não sejam bem-sucedidas.

### **5 - Publicar as informações na WIKI do seu projeto. **

# **Tarefa 3.4 - Plano de Projeto: Cronograma Orçamento e Quadro Kanban**

### **1 - Elaborar o Cronograma do Projeto, considerar 09/03 como a data de início do projeto. (Usar a ferramenta Project Libre ou MsProject da Microsoft)**
### **2 - Determinar o Orçamento do Projeto, levando en consideração os cálculos do PUC: Custo. (Apresentar junto com o cronograma)**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/68eda450-3912-41f6-a2fd-22078ece0d37)

### **3 - Elaborar o quadro Kanban com as tarefas para implementar a primeira sprint. (Usar o Trello ou ferramenta adequada para elaborar Quadro Kanban)**

> ![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/ec4e0216-20a1-408a-83d9-a974a73a052f)

### **4 - Publicar no Github**

# **Entrega 4 - Relatório de Monitoramento e Controle do Projeto**

### **1 - Elaborar o relatório de monitoramento e controle do seu projeto até a data de hoje: 04/05.**
### **2 - O relatório deverá levar em consideração a análise das variáveis discutidas em sala de aula.**
### **3 - Postar o relatório no moodle como documento word ou pdf.**

![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/330a5a1a-743c-438e-a554-bc2acba73a07)
![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/c8e73eb3-7932-447c-89bb-17fb2cb8c867)
![image](https://github.com/LucasMartinianoRocha/Soccer-Scout/assets/79175628/a447ba56-3b66-4b36-9551-fbb5d472d42a)

