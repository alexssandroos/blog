title: Primeiros Passos com Databricks
category: databricks
date: 2026-12-30
------------------------------------

## Primeiros Passos com Databricks

### Introdução

Databricks é uma plataforma de dados e IA construída em torno do Apache Spark e do Delta Lake. Na prática, ela reúne em um mesmo workspace notebooks, computação sob demanda, tabelas governadas, consultas SQL, pipelines e agendamento de jobs.

Para quem já trabalhou com ETL, Pentaho, Spark, Python ou dbt, a curva inicial não está em aprender uma linguagem nova. Está em entender como a plataforma organiza quatro coisas: onde os dados ficam, quem pode acessá-los, qual computação executa o trabalho e como o pipeline sai do notebook para produção.

Este artigo mostra um primeiro caminho enxuto: criar uma conta de estudos, entender os conceitos principais e montar um pipeline simples nas camadas bronze, silver e gold.

### Os conceitos que importam no começo

#### Workspace

O workspace é o ambiente web onde ficam notebooks, consultas, dashboards, jobs e configurações. É nele que você escreve e executa código, sem precisar instalar Spark na sua máquina.

Para estudar, a Databricks Free Edition é o caminho mais simples: ela é gratuita, voltada para aprendizado e já entrega um workspace com computação serverless e armazenamento padrão, dentro de limites de uso. Para avaliação comercial em empresa, o caminho é o free trial ou uma conta corporativa na nuvem escolhida.

#### Computação

Computação é o recurso que executa seu código. Os tipos que você vai encontrar primeiro são:

- **Serverless**: a Databricks gerencia a infraestrutura e a computação liga quando você executa uma célula. É o padrão para começar e para notebooks interativos.
- **SQL warehouse**: computação otimizada para consultas SQL e ferramentas de BI.
- **Cluster clássico**: você escolhe tipo de máquina, bibliotecas e configurações. Faz sentido quando há requisito específico de rede, biblioteca ou performance, não como ponto de partida.

Regra prática: comece serverless ou com um SQL warehouse pequeno. Cluster grande ligado sem uso é custo sem benefício.

#### Unity Catalog

O Unity Catalog é a camada de governança. Ele organiza os objetos em três níveis:

```text
catalogo.schema.tabela
```

Exemplo: `workspace.default.vendas_silver`.

Além de tabelas e views, ele controla permissões, linhagem e descoberta de dados. Arquivos que ainda não são tabelas, como CSV, JSON e Parquet de entrada, ficam em **volumes**, acessados por caminhos como:

```text
/Volumes/workspace/default/landing/vendas.csv
```

Separar arquivo bruto em volume e dado tratado em tabela evita um erro comum de iniciante: transformar a pasta de entrada na fonte oficial de consumo.

#### Delta Lake

Delta Lake é o formato padrão das tabelas na Databricks. Por baixo, são arquivos Parquet com um log de transações. Esse log é o que permite operações que um data lake comum não entrega bem:

- transações ACID;
- `MERGE INTO` para upsert;
- histórico de versões e time travel;
- evolução e imposição de schema;
- otimizações de leitura com `OPTIMIZE`.

Ou seja: você continua com arquivos abertos em armazenamento de objetos, mas a tabela se comporta como tabela, não como uma pasta de arquivos soltos.

### Primeiro pipeline: bronze, silver e gold

A arquitetura medallion separa o pipeline em camadas com responsabilidades claras:

- **Bronze**: dado bruto, como chegou, sem regra de negócio. Serve para reprocessar e auditar.
- **Silver**: dado limpo, tipado, deduplicado e padronizado.
- **Gold**: dado agregado e modelado para consumo, BI e produto de dados.

Suponha um arquivo `vendas.csv` enviado para um volume. O primeiro passo é ler o arquivo e gravar a bronze sem transformar nada além do necessário para persistir.

```python
from pyspark.sql import functions as F

caminho = "/Volumes/workspace/default/landing/vendas.csv"

df_bronze = (
    spark.read
    .format("csv")
    .option("header", "true")
    .option("inferSchema", "true")
    .load(caminho)
    .withColumn("_ingested_at", F.current_timestamp())
)

df_bronze.write.mode("overwrite").saveAsTable("workspace.default.vendas_bronze")
```

Na silver, a regra aparece: tipos explícitos, chaves válidas e duplicados removidos. SQL costuma ser a forma mais legível de expressar essa etapa.

```sql
CREATE OR REPLACE TABLE workspace.default.vendas_silver AS
SELECT
    CAST(id_venda AS BIGINT) AS id_venda,
    CAST(data_venda AS DATE) AS data_venda,
    TRIM(cliente) AS cliente,
    CAST(valor AS DECIMAL(18, 2)) AS valor
FROM workspace.default.vendas_bronze
WHERE id_venda IS NOT NULL
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY id_venda
    ORDER BY _ingested_at DESC
) = 1;
```

Na gold, o dado já responde a uma pergunta de negócio. Por exemplo, receita por mês:

```sql
CREATE OR REPLACE TABLE workspace.default.receita_mensal AS
SELECT
    DATE_TRUNC('month', data_venda) AS mes,
    COUNT(*) AS quantidade_vendas,
    SUM(valor) AS receita
FROM workspace.default.vendas_silver
GROUP BY DATE_TRUNC('month', data_venda);
```

O ponto não é o exemplo ser sofisticado. É a disciplina: bruto preservado, limpeza explícita e consumo separado da ingestão. Quando algo quebra, você sabe em qual camada procurar.

### Atualizando dados com MERGE

Em pipelines reais, o dado muda. Para inserir registros novos e atualizar os existentes sem reescrever a tabela inteira, use `MERGE INTO`:

```sql
MERGE INTO workspace.default.vendas_silver AS destino
USING workspace.default.vendas_atualizacoes AS origem
ON destino.id_venda = origem.id_venda
WHEN MATCHED THEN UPDATE SET
    destino.valor = origem.valor,
    destino.data_venda = origem.data_venda
WHEN NOT MATCHED THEN INSERT (
    id_venda, data_venda, cliente, valor
) VALUES (
    origem.id_venda, origem.data_venda, origem.cliente, origem.valor
);
```

E, se uma carga ruim entrar, o histórico da tabela ajuda a investigar e voltar:

```sql
DESCRIBE HISTORY workspace.default.vendas_silver;

SELECT *
FROM workspace.default.vendas_silver VERSION AS OF 3;
```

Time travel não substitui backup nem teste, mas reduz muito o custo de um erro de carga.

### Do notebook para produção

Notebook é ótimo para explorar e prototipar. Produção pede outros cuidados:

1. **Parametrize** caminhos, catálogos e schemas. Nada de nome de tabela de teste espalhado pelo código.
2. **Versione** notebooks e código em Git. Pipeline sem histórico vira arqueologia.
3. **Agende como job**, com tarefas separadas para ingestão, transformação e validação, em vez de um notebook gigante rodando na mão.
4. **Valide** contagem de linhas, nulos em chaves, duplicados e total financeiro antes de publicar a gold.
5. **Controle permissões** no Unity Catalog: quem produz não precisa ser quem consome, e dado sensível não vai para schema público do workspace.
6. **Observe custo**: computação é cobrada pelo uso. Prefira serverless e warehouses pequenos, desligue o que não usa e revise jobs que leem a tabela inteira para atualizar poucas linhas.

Para quem já usa dbt, ele continua fazendo sentido sobre a Databricks: os modelos SQL, testes e documentação do dbt podem mirar tabelas Delta governadas pelo Unity Catalog. A Databricks cuida de computação, armazenamento e governança; o dbt organiza a transformação analítica. São camadas complementares, não concorrentes.

Para quem vem de ferramenta visual de ETL, como o Pentaho, a mudança principal é cultural: a transformação vira código versionável, testável e revisável. Ganha-se controle e automação; perde-se a ilusão de que arrastar caixas dispensa modelagem e teste.

### Erros comuns de quem está começando

- Começar criando cluster grande antes de saber o tamanho do problema.
- Gravar tudo como arquivo solto e chamar de lakehouse.
- Pular a bronze e transformar direto na leitura, perdendo a capacidade de reprocessar.
- Usar `inferSchema` em produção sem validar tipos na silver.
- Misturar dado bruto, tratado e relatório no mesmo schema, sem permissão separada.
- Tratar notebook exploratório como pipeline de produção, sem agendamento, alerta e teste.

### Conclusão

Primeiros passos com Databricks não exigem dominar a plataforma inteira. Exigem um caminho pequeno e completo: workspace, computação serverless, arquivo em volume, tabela Delta bronze, limpeza em silver, agregação em gold e agendamento como job.

Com esse esqueleto funcionando, os próximos temas entram no lugar certo: ingestão incremental com Auto Loader, pipelines declarativos, qualidade de dados, CI/CD, custos e governança fina no Unity Catalog.

### Referências

- [Databricks Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition)
- [Tutorial: Build an ETL pipeline with Apache Spark on the Databricks platform](https://docs.databricks.com/aws/en/getting-started/etl-quick-start)
- [Tutorial: Create and manage Delta Lake tables](https://docs.databricks.com/aws/en/delta/tutorial?language=Python)
- [Get started with Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/get-started)
