Análise Exploratória de Dados – SRAG 2020 (R)

-> Visão Geral do Projeto

Este projeto apresenta uma análise exploratória completa dos dados de Síndrome Respiratória Aguda Grave (SRAG) – ano 2020, utilizando a linguagem R e bibliotecas amplamente adotadas no mercado de Ciência de Dados.

O objetivo é demonstrar minha capacidade de:

Limpar e preparar dados reais e complexos

Realizar análises estatísticas descritivas

Criar visualizações informativas e interativas

Comunicar resultados de forma clara e profissional

Projeto desenvolvido com foco em portfólio profissional, voltado a recrutadores e líderes técnicos da área de Dados.



-> Dataset

Fonte: Base pública de registros de SRAG – 2020

Registros: +106 mil observações

Variáveis: Demográficas, temporais e regionais

Formato: CSV (separador ;)

Durante o processo, foi realizada uma redução estratégica de colunas, mantendo apenas as variáveis relevantes para a análise.



-> Tecnologias Utilizadas

Linguagem: R

Manipulação de dados: dplyr

Estatística: rstatix, nortest

Visualização: ggplot2, plotly, graphics

Análise de frequências: sampling, TeachingSampling

-> Etapas da Análise



- Preparação e Limpeza dos Dados

- Remoção de colunas irrelevantes

- Renomeação de variáveis para melhor legibilidade

- Conversão de datas para o formato Date

- Tratamento de valores ausentes (NA) e categorização explícita de valores ignorados

- Análise Exploratória

- Distribuição de casos por sexo, raça e zona geográfica

- Análise temporal dos casos ao longo do ano

- Estatísticas descritivas da variável idade

- Detecção e Tratamento de Outliers

- Identificação de outliers via boxplot

- Criação de dataset ajustado para análises estatísticas mais robustas

  

-> Visualizações Criadas

* Gráficos de barras (simples, empilhados e agrupados)

* Boxplots (base R, ggplot2 e Plotly)

* Histogramas com curva de densidade

* QQ-Plot e testes de normalidade (Shapiro-Wilk e Anderson-Darling)

* Gráficos de dispersão e bolhas (multivariados)

* Gráficos de pizza (estáticos e interativos)

* Polígono de frequência e Ogiva (frequência acumulada)

  

-> Análises Estatísticas

Cálculo de:

Média, mediana e moda

Frequências absolutas, relativas e percentuais

Distribuição por classes de idade

Verificação da não normalidade da variável idade



-> Principais Insights

A maior concentração de casos ocorre em faixas etárias adultas e idosas

Diferenças relevantes de distribuição por sexo e raça

Predominância de registros em zonas urbanas

A variável idade apresenta assimetria, confirmada por testes estatísticos

Esses padrões reforçam a importância de análises demográficas em estudos epidemiológicos.



-> Perguntas que este Projeto Responde

Este projeto foi estruturado para responder perguntas reais que um analista de dados enfrentaria em um contexto epidemiológico:

Qual é a distribuição dos casos de SRAG por sexo?

Existem diferenças relevantes de idade entre sexos, raças e regiões?

Quais grupos demográficos concentram maior número de casos?

Como os casos evoluem ao longo do tempo (data de notificação)?

A variável idade segue uma distribuição normal?

Há presença de outliers relevantes que impactam as análises estatísticas?

Como a frequência de casos se distribui por classes de idade?

Essas perguntas orientam toda a análise exploratória e justificam as escolhas estatísticas e gráficas realizadas.



-> Diferenciais do Projeto

* Uso de dados reais e volumosos
* Aplicação de boas práticas em análise exploratória
* Combinação de visualizações estáticas e interativas
* Código comentado e organizado
* Foco em comunicação de resultados
