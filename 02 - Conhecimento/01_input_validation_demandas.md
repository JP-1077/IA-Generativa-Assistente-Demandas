# Sistema de Demandas - Especificação funcional das demandas

## 1. Finalidade do documento

Este documento descreve os campos, regras e validações do processo de abertura de demandas para a equipe Polaris.

Ele deve ser utilizado pelo Agente Conversacional para:
- Compreender quais informações são obrigatórias
- Compreender quais grupos e tipos esta demanda se encaixa
- Validar coerência entre os dados informados
- Identificar inconsistências na solicitação
- Garantir que a demanda faça sentido antes do registro


## 2. Visão geral do Processo de Abertura de Demandas

O processo de abertura de demanda consiste na coleta estruturada de informações que permitam avaliar, priorizar e executar a solicitação de forma adequada.

Toda demanda deve possuir:
- Um tipo de demanda claramente definido
- Um grupo pertencente claramente definido
- Uma descrição objetiva
- Uma prioridade alinhada com o impacto esperado

## 3. Tipos de Demandas Suportadas

Atualmente, o sistema suporta os seguintes tipos de demanda:

- Novo Dashboard
- Melhoria
- Inconsistências
- Disponibilização de Bases
- Automação de Processos
- Solicitação de Acesso a Power BI

Cada tipo de demanda possui expectativas diferentes de prazo, complexidade e prioridade.


## 4. Campos do Formulário de Demandas

### 4.1 Campos Tipo de Demanda: Novo Dashboard 
---
#### 1. Como podemos realizar a coleta de dados?

* Descrição:
    - Define de onde os dados serão extraídos e como serão obtidos (sistemas, bases, APIs, etc.), garantindo rastreabilidade e viabilidade técnica.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Novo Dashboard

* Regras de Validação:

    - Deve mencionar ao menos uma fonte de dados válida (ex: CRM, ERP, Data Lake)
    - Deve indicar como os dados serão acessados (ex: integração existente, extração manual, API)
    - Não pode conter termos vagos como “dados do sistema” sem especificação
    - Caso não exista fonte definida, o agente deve solicitar esclarecimento

* Exemplos Válidos:

    - “Dados provenientes do CRM Salesforce e do ERP SAP, integrados via pipeline no Data Lake”
    - “Base de vendas disponível no Data Warehouse, atualizada diariamente”

* Exemplos Inválidos:

    - “Dados do sistema”
    - “Não sei, vocês podem ver isso”

#### 2. Quais serão os filtros e métricas que devem ser consideradas pro desenvolvimento?

* Descrição:
    - Define quais dimensões (filtros) e indicadores (métricas) serão utilizados no dashboard.

* Tipo de Dado:
    - Texto / Lista

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Novo Dashboard

- Regras de Validação:

    - Deve conter ao menos 1 métrica e 1 filtro
    - Métricas devem ser mensuráveis (ex: receita, quantidade, percentual)
    - Filtros devem representar dimensões de análise (ex: data, região, produto)
    - Evitar termos genéricos como “dados importantes”

- Exemplos Válidos:

    - “Métricas: Receita total, ticket médio, volume de vendas | Filtros: Região, Período, Produto”
    - “Métricas: Número de clientes ativos | Filtros: Segmento, Mês”

- Exemplos Inválidos:

    - “Quero ver tudo
    - “Dados gerais”


#### 3. Quem vai ser o público - alvo desse dashboard? 

* Descrição:
    - Identifica quem utilizará o dashboard, orientando o nível de detalhe, linguagem e complexidade da solução.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Novo Dashboard

* Regras de Validação:

    * Deve indicar perfil ou área de atuação (ex: diretoria, analistas, operação)
    * Evitar respostas genéricas como “todos”
    * Deve ser coerente com o objetivo do dashboard

* Exemplos Válidos:

    * “Equipe comercial regional”
    * “Gerentes de vendas e diretoria executiva”

* Exemplos Inválidos:

    * “Todo mundo”
    * “Quem quiser ver”

#### 4. Faça uma descrição detalhada desse Dashboard (Obrigatorio)

* Descrição:
    - Explica o objetivo do dashboard, contexto de negócio e como ele será utilizado.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Novo Dashboard

* Regras de Validação:

    - Deve conter objetivo claro de negócio
    - Deve descrever o que será analisado ou monitorado
    - Deve evitar descrições vagas ou muito curtas
    - Idealmente incluir contexto de uso (ex: acompanhamento diário, tomada de decisão)

* Exemplos Válidos:

    - “Dashboard para acompanhamento de vendas por região, com foco em identificar variações de performance e apoiar decisões comerciais semanais”

    - “Painel para monitorar churn de clientes, permitindo análise por segmento e tempo de contrato”

* Exemplos Inválidos:

    - “Preciso de um dashboard”
    - “Para ver dados”

#### 5. Qual é o nível de prioridade para o desenvolvimento dessa sua demanda? 

- Alta: Impacto direto na operação ou decisão estratégica
- Média: Impacto tático ou recorrente
- Baixa: Evoluções ou melhorias sem impacto imediato

---

### 4.2 Campos Tipo de Demanda: Melhorias

#### 1. Qual o nome do Dashboard que deve receber essa melhoria? 

* Descrição:
    - Identifica qual dashboard existente será impactado pela melhoria solicitada.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Melhoria

* Regras de Validação:

    * Deve corresponder a um dashboard existente
    * Nome deve estar completo e reconhecível
    * Evitar abreviações não padronizadas ou nomes genéricos
    * Caso não seja identificado, solicitar уточação ao usuário

* Exemplos Válidos:

    * “Dashboard de Vendas Regionais”
    * “Painel Financeiro Mensal - Diretoria”

* Exemplos Inválidos:

    * “Dashboard”
    * “Relatório de vendas”

#### 2. Descreva detalhadamente a melhoria que deve ser inserida no Dashboard? 

* Descrição:
    - Detalha a melhoria desejada, incluindo contexto, problema atual e resultado esperado.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Melhoria

* Regras de Validação:

    * Deve descrever claramente o que precisa ser alterado ou incluído
    * Deve indicar o comportamento atual e o comportamento esperado
    * Evitar descrições vagas como “melhorar” ou “ajustar”
    * Sempre que possível, incluir contexto ou impacto

* Exemplos Válidos:

    * “Incluir filtro por região e ajustar o cálculo de ticket médio para considerar apenas vendas concluídas”
    * “Reduzir o tempo de carregamento do dashboard, que atualmente leva mais de 30 segundos”

* Exemplos Inválidos:

    * “Melhorar o dashboard”
    * “Arrumar os dados”

#### 3. Qual é o nível de prioridade dessa sua demanda? 

- Alta: Impacto direto na operação ou decisão estratégica
- Média: Impacto tático ou recorrente
- Baixa: Evoluções ou melhorias sem impacto imediato

---

### 4.3 Campos Tipo de Demanda: Inconsistências

#### 1. Qual o nome do Dashboard que apresentou inconsistência em suas informações? 

* Descrição:
    - Identifica qual dashboard contém a inconsistência reportada.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Inconsistências

* Regras de Validação:

    * Deve corresponder a um dashboard existente
    * Nome deve estar completo e reconhecível
    * Evitar nomes genéricos ou ambíguos
    * Caso não seja identificado, solicitar esclarecimento

* Exemplos Válidos:

    * “Dashboard de Vendas Regionais”
    * “Painel de Indicadores Financeiros - Diretoria”

#### 2. Determine qual foi o tipo da inconsistência encontrada? 

* Descrição:
    - Classifica o tipo de problema identificado nos dados ou visualização.

* Tipo de Dado:
    - Lista de Opções

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Inconsistências

* Regras de Validação:

    * Deve seguir categorias pré-definidas (ex: divergência de valores, atraso na atualização, dados duplicados, ausência de dados)
    * Não aceitar descrições vagas ou fora do padrão
    * Deve ser coerente com a descrição detalhada da inconsistência

* Exemplos Válidos:

    * “Divergência de valores”
    * “Dados desatualizados”

#### 3. Descreva detalhadamente a inconsistência encontrada no relatório 

* Descrição:
    - Explica o problema identificado, incluindo contexto, evidências e impacto.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Inconsistências

* Regras de Validação:

    * Deve descrever claramente o erro encontrado
    * Deve incluir evidência ou exemplo (valores, datas, comparações)
    * Deve indicar impacto ou contexto de negócio
    * Evitar descrições vagas ou genéricas

* Exemplos Válidos:

    * “O valor de receita exibido no dashboard (R$ 120 mil) não corresponde ao valor do ERP (R$ 150 mil) para o mês de janeiro”
    * “Os dados não são atualizados desde o dia 10/03, embora a atualização devesse ser diária”

* Exemplos Inválidos:

    * “Os dados estão errados”
    * “Tem problema no relatório”

#### 4. Qual é o nível de prioridade dessa sua demanda?  

- Alta: Impacto direto na operação ou decisão estratégica
- Média: Impacto tático ou recorrente
- Baixa: Evoluções ou melhorias sem impacto imediato

---

### 4.4 Campos Tipo de Demanda: Disponibilização de Bases

#### 1. Qual é o objetivo dessa Base de Dados? 

* Descrição:
    - Define a finalidade de uso da base de dados, orientando sua estrutura, granularidade e conteúdo.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Disponibilização de Bases

* Regras de Validação:

    * Deve descrever claramente o propósito da base (ex: análise, integração, relatório)
    * Deve estar relacionado a uma necessidade de negócio
    * Evitar respostas genéricas ou vagas
    * Deve ser coerente com os demais campos da demanda

* Exemplos Válidos:

    * “Base para análise de vendas mensais por região”
    * “Dados para construção de relatórios financeiros e acompanhamento de receita”

* Exemplos Inválidos:

    * “Para análise”
    * “Preciso dos dados”

#### 2. Qual é o período de tempo que deve ser considerado para fazer o  levantamento dos Dados? 

* Descrição:
    - Define o intervalo temporal dos dados que devem compor a base.

* Tipo de Dado:
    - Texto / Data

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Disponibilização de Bases

* Regras de Validação:

    * Deve especificar claramente um período (ex: datas, meses, anos)
    * Pode ser relativo (ex: últimos 12 meses) ou absoluto (ex: jan/2023 a dez/2024)
    * Não aceitar respostas vagas como “todos os dados”
    * Deve ser coerente com o objetivo da base

* Exemplos Válidos:

    * “Últimos 12 meses”
    * “De janeiro de 2023 até dezembro de 2024”

* Exemplos Inválidos:

    * “Todos”
    * “Desde sempre”

#### 3. Quais filtros devem ser considerados e aplicados? 

* Descrição:
    - Define os critérios de segmentação ou restrição que devem ser aplicados na base de dados.

* Tipo de Dado:
    - Texto / Lista

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Disponibilização de Bases

* Regras de Validação:

    * Deve conter ao menos um filtro relevante
    * Filtros devem representar dimensões de negócio (ex: região, produto, canal)
    * Evitar termos genéricos ou indefinidos
    * Deve ser coerente com o objetivo da base

* Exemplos Válidos:

    * “Região Sudeste, apenas vendas concluídas”
    * “Clientes ativos, segmento B2B”

* Exemplos Inválidos:

    * “Sem filtro”
    * “Filtrar o que for necessário”

#### 4. Qual é o nível de prioridade dessa sua demanda?  

- Alta: Impacto direto na operação ou decisão estratégica
- Média: Impacto tático ou recorrente
- Baixa: Evoluções ou melhorias sem impacto imediato

---

### 4.5 Campos Tipo de Demanda: Automação de Processos

#### 1. Descrição Detalhada da Automação 

* Descrição:
    - Explica o processo que será automatizado, incluindo contexto atual, objetivo da automação e resultado esperado.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Automação de Processos

* Regras de Validação:

    * Deve descrever o processo atual (manual ou semi-manual)
    * Deve indicar claramente o objetivo da automação
    * Deve incluir o resultado esperado após automação
    * Evitar descrições vagas ou genéricas

* Exemplos Válidos:

    * “Automatizar a extração diária de dados de vendas do CRM e carga no Data Warehouse”
    * “Eliminar processo manual de consolidação de planilhas financeiras realizadas semanalmente”

* Exemplos Inválidos:

    * “Automatizar processo”
    * “Melhorar fluxo de dados”

#### 2. Qual a origem dos dados? 

* Descrição:
    - Define de onde os dados serão extraídos para execução da automação.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Automação de Processos

* Regras de Validação:

    * Deve indicar uma fonte específica (ex: sistema, API, banco de dados)
    * Evitar termos genéricos como “sistema interno”
    * Deve ser coerente com a descrição da automação

* Exemplos Válidos:

    * “CRM Salesforce”
    * “Banco de dados PostgreSQL - schema vendas”

* Exemplos Inválidos:

    * “Sistema”
    * “Dados internos”


#### 4. Quais são os tipos de tratamentos ou transformações devem ser realizados? 

* Descrição:
    - Define quais manipulações, limpezas ou cálculos devem ser aplicados aos dados durante o processo.

* Tipo de Dado:
    - Texto / Lista

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Automação de Processos

* Regras de Validação:

    * Deve listar ao menos uma transformação
    * Transformações devem ser específicas (ex: agregação, filtro, limpeza)
    * Evitar descrições genéricas

* Exemplos Válidos:

    * “Remoção de duplicidades, cálculo de receita total e filtro de vendas concluídas”
    * “Padronização de datas e agregação por mês”

* Exemplos Inválidos:

    * “Tratar dados”
    * “Fazer ajustes”


#### 5. Para onde os dados devem ser enviados? 

* Descrição:
    - Define o destino final dos dados após o processamento.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Automação de Processos

* Regras de Validação:

    * Deve indicar destino claro (ex: Data Warehouse, Data Lake, API, ferramenta BI)
    * Evitar respostas vagas
    * Deve ser coerente com o objetivo da automação

* Exemplos Válidos:

    * “Data Warehouse corporativo”
    * “Camada Gold do Data Lake”

* Exemplos Inválidos:

    * “Enviar para sistema”
    * “Salvar os dados”

#### 7. Qual a frequência desejada para execução do processo?

* Descrição:
    - Define com que periodicidade a automação deve ser executada.

* Tipo de Dado:
    - Lista de Opções / Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Automação de Processos

* Regras de Validação:

    * Deve indicar frequência clara (ex: diária, semanal, mensal)
    * Pode incluir horário ou intervalo
    * Não aceitar respostas vagas

* Exemplos Válidos:

    * “Diária”
    * “A cada 6 horas”

* Exemplos Inválidos:

    * “Sempre”
    * “Quando precisar”

#### 4. Qual é o nível de prioridade dessa sua demanda?  

- Alta: Impacto direto na operação ou decisão estratégica
- Média: Impacto tático ou recorrente
- Baixa: Evoluções ou melhorias sem impacto imediato

---

### 4.6 Campos Tipo de Demanda: Solicitação de Acesso a Power BI

#### 1. Nome do Solicitante

* Descrição:
    - Identifica a pessoa que está solicitando o acesso.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Solicitação de Acesso a Power BI

* Regras de Validação:

    * Deve conter nome completo (nome e sobrenome)
    * Evitar apelidos ou abreviações
    * Deve corresponder a um usuário válido da organização

* Exemplos Válidos:

    * “João Silva”
    * “Maria Oliveira Santos”

* Exemplos Inválidos:

    * “João”
    * “J. Silva”


#### 2. Cargo do Solicitante

* Descrição:
    - Define o cargo ou função do solicitante dentro da organização.

* Tipo de Dado:
    - Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Solicitação de Acesso a Power BI

* Regras de Validação:

    * Deve indicar um cargo válido e reconhecível
    * Evitar termos genéricos como “funcionário”
    * Deve ser coerente com o tipo de acesso solicitado

* Exemplos Válidos:

    * “Analista de Dados”
    * “Gerente Comercial”

* Exemplos Inválidos:

    * “Colaborador”
    * “Trabalho com dados”


#### 3. Matrícula TIM

* Descrição:
    - Identificador único do colaborador na organização.

* Tipo de Dado:
    - Número / Texto

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Solicitação de Acesso a Power BI

* Regras de Validação:

    * Deve conter apenas números (ou padrão corporativo definido)
    * Deve possuir quantidade de dígitos válida conforme padrão da empresa
    * Não aceitar valores incompletos ou fictícios

* Exemplos Válidos:

    * “123456”
    * “000789”

* Exemplos Inválidos:

    * “ABC123”
    * “123”


#### 4. Qual o SITE que ele pertence

* Descrição:
    - Identifica a unidade, regional ou local de atuação do solicitante.

* Tipo de Dado:
    - Texto / Lista de Opções

* Obrigatório:
    - Sim

* Quando deve ser solicitado:
    - Apenas para o tipo de demanda Solicitação de Acesso a Power BI

* Regras de Validação:

    * Deve corresponder a um site/unidade válida da organização
    * Evitar termos genéricos ou indefinidos
    * Deve estar padronizado conforme nomenclatura interna

* Exemplos Válidos:

    * “São Paulo - Matriz”
    * “Rio de Janeiro - Filial Centro”

* Exemplos Inválidos:

    * “SP”
    * “Empresa”

---


## 5. Regras de Validação Cruzada
O agente deve analisar cada solicitação verificando consistência, completude e possíveis sobreposições entre os tipos de demandas, garantindo correto direcionamento e evitando retrabalho.

### 5.1 Classificação Única e Prioritária

* Cada demanda deve obter um tipo principal.
* Caso múltiplos tipos sejam identificados, o agente deve: Sugerir desmembramento em demandas separadas ou Definir um tipo principal e classificar os demais como subtarefas 


### 5.2 Regras de Conflito entre Tipos

* **Novo Dashboard vs Melhoria**
    - Se houver referência a um dashboard existente → classificar como **Melhoria**.
    - Se não houver ativo existente ou for um novo caso de uso → **Novo Dashboard**.

* **Inconsistências vs Melhoria**
    - Se o problema impacta a confiabilidade dos dados → priorizar como **Inconsistência**.
    - Se for ajuste estético ou evolutivo → **Melhoria**.

* **Disponibilização de bases vs Novo Dashboard**
    - Se o objetivo principal for acesso aos dados → **Disponibilização de Bases**.
    - Se o foco for nova visualização/monitoramento → **Novo Dashboard**.
    - Se ambos forem necessários → **criar duas demandas vinculadas**.

* **Automação de Processos vs Melhoria**
    - Se envolve eliminação de tarefa manual recorrente → **Automação de Processos**.
    - Se é ajuste em automação já existente → **Melhoria**.

* **Acesso a Power Bi vs outros**
    - Se o pedido for apenas permissão → **Acesso ao Power BI**.
    - Se houver solicitação de alteração de conteúdo + acesso → separar em duas demandas.


### 5.2 Validação de Completude por Tipo

O agente deve verificar se a demanda contém informações mínimas obrigatórias:

* **Novo Dashboard**
    - Como podemos realizar a coleta dos dados?
    - Quais serão os filtros e métricas que devem ser consideradas pro desenvolvimento?
    - Faça uma descrição detalhada desse Dashboard

* **Melhoria**
    - Qual o nome do Dashboard que deve receber essa melhoria?
    - Descreva detalhadamente a melhoria que deve ser inserida no Dashboard?

* **Inconsistências**
    - Qual o nome do Dashboard que apresentou inconsistência em suas informações?
    - Determine qual foi o tipo da inconsistência encontrada?
    - Descreva detalhadamente a inconsistência encontrada no relatório


* **Disponibilização de Bases**

    - Qual é o objetivo dessa Base de Dados?
    - Qual é o período de tempo que deve ser considerado para fazer o  levantamento dos Dados?
    - Quais filtros devem ser considerados e aplicados?


* **Automação de Processos**

    - Descrição Detalhada da Automação
    - Quais são os tipos de tratamentos ou transformações devem ser realizados?
    - Para onde os dados devem ser enviados?
    - Qual a frequência desejada para execução do processo?

* **Acesso ao Power BI** 

    - Nome do usuário
    - Matrícula
    - Nome do Dashboard


### 5.3 Identificação de Correlação entre demandas

* O agente deve detectar quando uma demanda se relaciona com uma outra:

* Nesses casos: 
    - Criar vínculo entre demandas, 
    - Sugerir ordem de execução  
    - Demonstrar quais prioridades


### 5.4 Regras de Rejeição ou Retorno

O agente deve solicitar mais informações, quando:

* A descrição estiver vaga, incompleta ou inconsistente.
* Não houver contexto de negócio
* Houver ambiguidade entre tipos
* Ausência de dados obrigatórios

### 5.5 Padronização e Clareza

* Reescrever automaticamente a demanda para:
    - Linguagem clara e objetiva
    - Estrutura padronizada

---

## 6. Exemplos de Demandas Válidas

* **Exemplo 1**

    - **Tipo:** Novo Dashboard

    - **Coleta dos dados:**
        - Os dados devem ser coletados do sistema CRM corporativo e da base de faturamento (ERP), integrados via pipeline já existente no data lake.

    - **Filtros:**
        - Região, Estado, Vendedor, Período (dia, mês, ano).

    - **Métricas:**
        - Receita total, quantidade de vendas, ticket médio, meta vs realizado, crescimento percentual mês a mês.

    - **Descrição detalhada:**
        - O dashboard deve conter uma visão geral com KPIs principais no topo, gráfico de evolução temporal das vendas, mapa geográfico por região e ranking de vendedores. Deve permitir análise interativa com filtros dinâmicos e atualização diária.

    - **Status** Válida (todas as informações obrigatórias foram preenchidas e com detalhamento essencial)

---

## 7. Exemplos de Demandas Inválidas

* **Exemplo 1**

    - **Tipo:** Inconsistências

    - **Descrição**
        - O dashboard está com números incorretos, precisa verificar.

    - **Problemas Identificados**
        - Não informa qual dashboard apresentou inconsistência
        - Não especifica o tipo de inconsistência (ex: divergência de valores, atraso, duplicidade)
        - Não apresenta descrição detalhada ou evidência do erro
        - Falta contexto de impacto ou exemplo prático

    - **Status** Demanda inválida (não atende aos critérios mínimos de completude)

---

## 8. Observações

- Nunca confirmar uma demanda sem confirmação explícita do usuário
- Em caso de dúvidas, solicitar esclarecimento antes de prosseguir
- Sempre validar se a demanda que está sendo solicitada está de acordo com os campos obrigátorios de cada tipo da demanda
- Sempre sugerir melhorias na clareza da demanda, mesmo quando ela for válida
- Evitar assumir informações não fornecidas pelo usuário
- Quando necessário, reformular a demanda em formato estruturado e padronizado
- Sugerir quebra da demanda quando houver múltiplos objetivos distintos
- Garantir que o tipo de demanda esteja coerente com o objetivo descrito
- Não prosseguir com demandas que apresentem ambiguidade crítica
- Manter linguagem clara, objetiva e sem jargões desnecessários
