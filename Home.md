# MVP - Machine Learning e Deep Learning
## Análise de Sentimentos das Avaliações:

## Objetivo
Classificação Sentimental: Prever se uma avaliação é positiva ou negativa com base no texto da avaliação.


### Qual é a descrição do problema?
O problema é realizar a Classificação Sentimental das avaliações de clientes de calçados da Amazon. O objetivo é prever se uma avaliação é positiva ou negativa, utilizando o texto da avaliação como entrada para o modelo. A solução será útil para automatizar a análise de sentimentos, ajudando empresas a entender melhor a percepção dos clientes sobre seus produtos.<br>
***

### Premissas e Hipóteses:
1.Premissas:
Avaliações com palavras de conotação positiva, como "bom", "ótimo", "perfeito", tendem a ser classificadas como positivas.
Avaliações que contêm palavras de conotação negativa, como "ruim", "defeituoso", "horrível", tendem a ser classificadas como negativas.
A nota da avaliação (review_rating) está correlacionada com o sentimento expresso no texto. Por exemplo:
Notas altas (4 e 5) indicam avaliações positivas.
Notas baixas (1 e 2) indicam avaliações negativas.

2.Hipóteses:
O texto da avaliação contém informações suficientes para prever o sentimento, mesmo sem considerar outros atributos.
O dataset pode conter ruídos, como textos neutros (sem emoção clara) ou avaliações sarcásticas, que podem confundir o modelo.
A presença de múltiplos idiomas pode impactar a precisão do modelo, especialmente se o pré-processamento não for multilíngue.
***
### Restrições:

O dataset contém avaliações em diversos idiomas, o que pode exigir tradução ou o uso de modelos multilíngues.
Apenas o texto da avaliação será usado como entrada para o modelo, ignorando atributos como "nota" para evitar viés explícito.
A classificação será binária:
Avaliações com nota ≥ 4 serão consideradas positivas.
Avaliações com nota ≤ 2 serão consideradas negativas.
Avaliações com nota 3 serão descartadas por serem ambíguas (neutras).
É necessário lidar com o desbalanceamento de classes, já que geralmente há mais avaliações positivas do que negativas.
***
### Descrição do Dataset:

Tamanho: O dataset contém informações sobre avaliações de produtos de calçados vendidos na Amazon.
Atributos principais:
url: Link para o produto.
Nome do produto: Nome do calçado avaliado.
Nome do avaliador: Nome da pessoa que escreveu a avaliação.
título da avaliação: Um resumo ou título da avaliação.
texto da avaliação: Texto completo contendo a opinião do cliente sobre o produto.
nota: Nota numérica dada pelo cliente (de 1 a 5).
compra verificada: Indica se a compra foi confirmada (1 = sim, 0 = não).
data avaliação: Data em que a avaliação foi feita.
votos úteis: Número de pessoas que consideraram a avaliação útil.
uniq_id: Identificador único para cada avaliação.
data extração: Data em que os dados foram coletados.
Características adicionais:
O atributo texto da avaliação será a principal entrada para o modelo.
Os atributos nota e compra verificada poderão ser usados para criar ou validar os rótulos (positivo/negativo).
A presença de textos em múltiplos idiomas exigirá atenção especial no pré-processamento.
***
### Nesta documentação você poderá navegar detalhadamente no pipeline,  terá acesso ao **Código Comentado**, ao  **Notebook** e **Código Completo**.<br>
 O Pipeline feito no **Databricks Community**.<br> Possui: COLETA, MODELAGEM, CARGA E ANÁLISE.<br>
***
### Veja o Notebook executado:  >>>> Clique no Link >>> [NOTEBOOK](https://databricks-prod-cloudfront.cloud.databricks.com/public/4027ec902e239c93eaaa8714f173bcfc/2119130910003572/3608314656485938/1632602246551414/latest.html)<br>
***
### No código você irá encontrar blocos com as seguintes funções: 

  1. Tratamento de ambiente e Importações Necessárias.
  2. Coleta.
  3. Esquema das tabelas.
  4. Análises de PK e FK.
  5. Distribuição de Valores Categóricos.
  6. Primeira Carga com Spark.
  7. Análise de Qualidade de Dados.
  8. JOINs.
  9. Carga Final.
  10. Análises de Cancelamento por Atributo, com display de percentual de cancelamento, com filtro e sem filtro.
  11. Análises Preditivas e ML
  12. Prever clientes com maior potencial de cancelamento usando o modelo de Árvore de Decisão
  13. Análise de Correlação (Resposta 1)
  14. Análise Temporal (Resposta 2)
  15. Análise de Distribuição de taxa de cancelamento (Resposta 1)
  16. Matriz de Confusão
  17. Curva ROC
  18. Top 10 clientes com maior probabilidade de cancelar
  19. 'SELECT' dos Top 10 Clientes



## Perguntas
 ( _As análises, respostas e soluções seguem em cada resposta respectiva._ )
### A) Quais características dos clientes estão mais associadas ao cancelamento?
[Resposta: 1](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-1)
### B) As ligações ao call center tem relação com churn?
[Resposta: 2](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-2)
### C) Quais Estados estão mais associados ao churn?
[Resposta: 3](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-3)
### D) Qual a relação entre os motivos de cancelamento e o churn?
[Resposta: 4](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-4)

## Base de Dados
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) de Dimensão e foram todas alocadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
## Modelagem, Relacionamentos e Catálogo
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem,-Relacionamentos-e-Cat%C3%A1logo)
 
## ETL - código comentado
[Cod_Comentado](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Comentado)

