
# Agente IA Generativa: Assistente de Demandas | Polaris

## Visão Geral

O **Assistente de Demandas Polaris** é um agente de IA generativa desenvolvido para apoiar a abertura e a consulta de demandas da equipe Polaris de forma guiada, estruturada e padronizada.

O agente atua como um **assistente conversacional**, conduzindo o usuário ao preenchimento correto das informações necessárias para cada tipo de demanda, aplicando validações estruturais e heurísticas leves para garantir clareza, consistência e utilidade operacional antes do registro final.

---

## Objetivos do Projeto

- Facilitar a abertura de demandas de forma guiada e intuitiva
- Reduzir demandas incompletas, vagas ou mal classificadas
- Padronizar informações recebidas pela equipe Polaris
- Aumentar a qualidade do backlog sem aumentar a carga operacional
- Apoiar o usuário com exemplos e sugestões, sem assumir decisões por ele
- Permitir consulta simples e segura das demandas já registradas

---

## Escopo do Agente

### Dentro do escopo

- Abertura de demandas com coleta guiada por tipo
- Validação estrutural de campos obrigatórios
- Validação heurística leve em campos textuais críticos
- Sugestão de exemplos de resposta por meio de IA
- Confirmação explícita antes do registro da demanda
- Registro das demandas em SharePoint e Planner
- Consulta de demandas **criadas pelo próprio usuário**, via ID
- Marcação de demandas criadas com apoio de IA

### Fora do escopo

- Tomada automática de decisão de negócio
- Priorização automática de demandas
- Classificação técnica avançada ou inferência de requisitos não informados
- Substituição de validação humana em demandas complexas
- Acesso ou visualização de demandas de outros usuários

---

## Funcionalidades Principais

### 📌 Abertura de Demandas

- Seleção do tipo de demanda via menu
- Geração dinâmica de perguntas específicas por tipo
- Coleta estruturada de informações obrigatórias
- Validação do preenchimento em tempo real
- Identificação de descrições vagas ou incompletas
- Sugestão de exemplos e orientações de resposta
- Exibição de resumo final da demanda
- Opções de:
  - ✅ Confirmar demanda
  - 🔄 Ajustar informações
  - ❌ Cancelar solicitação

### 🔍 Consulta de Demandas

- Consulta por ID da demanda
- Retorno apenas das demandas criadas pelo usuário
- Exibição de informações principais, status e vínculo com Planner/SharePoint

### 🔗 Integrações

- SharePoint (armazenamento e histórico)
- Planner (gestão e execução das demandas)
- Power Automate (orquestração dos fluxos)
- Integração com agente de apoio para sugestão de exemplos de resposta

---

## Público-Alvo

- Colaboradores que necessitam abrir demandas para a equipe Polaris
- Áreas de negócio que interagem com BI, dados, automação e relatórios
- Usuários com diferentes níveis de maturidade técnica
- Equipe Polaris (como beneficiária da melhoria na qualidade do backlog)

---

## Princípios de Design do Agente

- **Orientar, não decidir**  
  O agente apoia o usuário, mas não assume escolhas de negócio.

- **Evitar overengineering**  
  Só existe complexidade quando ela gera valor claro.

- **Heurística como apoio, não barreira**  
  Validações semânticas servem para orientar e melhorar respostas, não para punir o usuário.

- **Confirmação explícita é obrigatória**  
  Nenhuma demanda é registrada sem validação final do usuário.

- **Não assumir informação ausente**  
  O agente nunca inventa ou infere dados não fornecidos.

- **Incremental e evolutivo**  
  O projeto é pensado para crescer com base no uso real, não em cenários hipotéticos.

- **Transparência**  
  Demandas criadas com apoio de IA são identificadas para acompanhamento e governança.

---

## Observações Finais

Este agente não substitui o papel humano de curadoria e priorização das demandas.
Seu papel é **aumentar a qualidade da entrada**, reduzir retrabalho e tornar o processo mais claro e eficiente para todos os envolvidos.
``
