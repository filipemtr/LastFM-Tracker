<div align="center">

# 🎵 LastFM-Tracker

### Da API musical à inteligência analítica.

**Pipeline de Engenharia de Dados para coleta, processamento e análise de rankings musicais globais e por país, utilizando Apache Airflow, Databricks, PySpark, AWS S3, Athena e Apache Superset.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Airflow](https://img.shields.io/badge/Apache_Airflow-2.11-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://airflow.apache.org/)
[![PySpark](https://img.shields.io/badge/PySpark-Processing-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/docs/latest/api/python/)
[![Databricks](https://img.shields.io/badge/Databricks-Data_Platform-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![AWS](https://img.shields.io/badge/AWS-S3_%7C_Athena-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Superset](https://img.shields.io/badge/Apache_Superset-BI-20A486?style=for-the-badge&logo=apachesuperset&logoColor=white)](https://superset.apache.org/)

[Sobre o projeto](#-sobre-o-projeto) · [Funcionalidades](#-funcionalidades) · [Demonstração](#-demonstração-visual) · [Arquitetura](#-arquitetura) · [Execução](#-executando-localmente) · [Dados](#-dados-coletados) · [Segurança](#-segurança-e-considerações)

</div>

---

## 💡 Sobre o projeto

O **LastFM-Tracker** é um projeto de Engenharia de Dados que transforma informações públicas da [API do Last.fm](https://www.last.fm/api) em conjuntos de dados estruturados para análise musical.

A etapa de ingestão coleta rankings globais de artistas, faixas e tags musicais, além de rankings de artistas e músicas por país. Os resultados são organizados em DataFrames Pandas, exportados em arquivos Parquet e enviados para a camada Bronze de um bucket Amazon S3.

O projeto utiliza **Apache Airflow** para agendar e disparar um Job existente no Databricks. A arquitetura analítica planejada utiliza **Databricks e PySpark** para o processamento das camadas Silver e Gold, **Amazon Athena** para consultas SQL e **Apache Superset** para visualização dos indicadores.

O desenvolvimento explora integração com APIs, orquestração de workflows, processamento de dados, armazenamento em nuvem, modelagem dimensional e Business Intelligence.

> [!NOTE]
> A coleta utiliza rankings públicos disponibilizados pelo Last.fm. Ela não acessa o histórico privado de audição de usuários individuais. A DAG versionada neste repositório está configurada com frequência diária (`@daily`).

## ✨ Funcionalidades

| Área | O que o projeto realiza |
|:--|:--|
| **Coleta global** | Obtém rankings globais de artistas, faixas e tags musicais por meio dos endpoints de charts do Last.fm. |
| **Coleta por país** | Obtém rankings de artistas e faixas para 10 países. |
| **Preparação dos dados** | Converte as respostas da API em DataFrames Pandas, adiciona identificadores e exporta arquivos Parquet. |
| **Armazenamento em nuvem** | Envia os arquivos Parquet para prefixos específicos da camada Bronze em um bucket Amazon S3. |
| **Orquestração** | Utiliza Apache Airflow para disparar diariamente um Job previamente configurado no Databricks. |
| **Processamento analítico** | A arquitetura integra Databricks e PySpark ao fluxo de transformação das camadas Silver e Gold. |
| **Modelagem dimensional** | A camada analítica Gold é organizada segundo o modelo estrela, com tabelas fato e dimensões. |
| **Consultas analíticas** | Utiliza Amazon Athena para consultar dados armazenados no S3. |
| **Business Intelligence** | Integra o Athena ao Apache Superset para exploração dos dados em dashboards. |
| **Infraestrutura local** | Disponibiliza Docker Compose para executar Airflow e PostgreSQL localmente. |

## 🖼️ Demonstração visual

### 01 · Processamento no Databricks

Ambiente Databricks utilizado no fluxo de processamento dos dados.

<div align="center">
  <img src="public/databricks.jpeg" alt="Ambiente Databricks utilizado no processamento do pipeline" width="100%" />
</div>

### 02 · Modelo dimensional no Athena

Representação do modelo analítico organizado em tabelas fato e dimensões para consultas.

<div align="center">
  <img src="public/starschema_athena.jpeg" alt="Modelo estrela das tabelas analíticas consultadas pelo Athena" width="100%" />
</div>

### 03 · Dashboard no Apache Superset

Camada de visualização utilizada para explorar indicadores e rankings musicais.

<div align="center">
  <img src="public/apachesuperset.jpeg" alt="Dashboard de análise musical no Apache Superset" width="100%" />
</div>

---

## 🧱 Arquitetura

O projeto separa coleta, orquestração, processamento, armazenamento e análise em componentes distintos.

```mermaid
flowchart TB
    API[Last.fm Public API]

    subgraph ORCH["Orquestração"]
        AF[Apache Airflow]
        JOB[Databricks Job]
        AF -->|Dispara diariamente| JOB
    end

    subgraph INGEST["Coleta e ingestão"]
        PY[Python + Requests]
        PD[Pandas DataFrames]
        PQ[Arquivos Parquet]
        PY --> PD --> PQ
    end

    subgraph LAKE["Amazon S3 · Data Lake"]
        BR[(Bronze · Dados ingeridos)]
        SI[(Silver · Dados tratados)]
        GO[(Gold · Dados analíticos)]
        BR --> SI --> GO
    end

    DB[Databricks + PySpark]
    CAT[AWS Glue Data Catalog]
    ATH[Amazon Athena]
    SUP[Apache Superset]

    API --> PY
    JOB -.->|Execução configurada no workspace| PY
    PQ --> BR
    BR --> DB
    DB --> SI
    DB --> GO
    GO --> CAT --> ATH --> SUP
```

> **Limite do versionamento:** o repositório contém a DAG, os módulos Python de extração, arquivos de configuração de exemplo e a imagem Docker customizada do Superset. A definição do Job e seus comandos no Databricks, os notebooks de transformação, o catálogo Glue, as tabelas do Athena e a configuração dos dashboards não estão integralmente versionados aqui. O diagrama representa a arquitetura do projeto; os componentes externos precisam ser configurados nos respectivos serviços.

### Fluxo de dados

1. **Agendamento:** a DAG `lastfm_pipeline` é executada diariamente pelo Apache Airflow.
2. **Disparo do Job:** o operador `DatabricksRunNowOperator` inicia o Job identificado pela variável `JOB_ID`.
3. **Extração:** os módulos Python consultam os endpoints públicos do Last.fm para obter rankings globais e por país.
4. **Preparação:** os resultados são organizados em DataFrames Pandas, recebem uma coluna identificadora e são exportados em Parquet.
5. **Bronze:** os arquivos são enviados ao bucket `lastfm-tracker` no Amazon S3.
6. **Silver e Gold:** o ambiente Databricks/PySpark é utilizado para tratar os dados e prepará-los para análises e modelagem dimensional.
7. **Consulta e visualização:** o Glue Data Catalog disponibiliza metadados para o Athena, que pode ser conectado ao Superset.

A DAG versionada contém o disparo do Job do Databricks. A associação entre esse Job e o código de ingestão precisa estar configurada no workspace, pois essa definição externa não está representada nos arquivos versionados.

## 🧠 Arquitetura Medallion

| Camada | Responsabilidade | Resultado esperado |
|:--|:--|:--|
| **Bronze** | Receber e armazenar os dados ingeridos da API. | Arquivos Parquet organizados por conjunto de dados. |
| **Silver** | Limpar, padronizar e preparar os registros. | Dados tratados e consistentes. |
| **Gold** | Aplicar regras analíticas e modelagem dimensional. | Tabelas fato e dimensões prontas para consultas e BI. |

### Bronze · Ingestão

O código de ingestão envia cinco conjuntos de dados para os seguintes caminhos:

```text
s3://lastfm-tracker/bronze/data/
├── global_artists/
│   └── artists.parquet
├── global_genders/
│   └── genders.parquet
├── global_tracks/
│   └── tracks.parquet
└── country_data/
    ├── artists_charts/
    │   └── c_artists.parquet
    └── tracks_charts/
        └── c_tracks.parquet
```

O nome `global_genders` é mantido por compatibilidade com o código atual. A API consultada é `chart.gettoptags`; portanto, os registros representam **tags musicais**, e não uma classificação formal de gêneros.

### Silver · Tratamento

A camada Silver é destinada à limpeza e padronização dos dados recebidos, incluindo estruturas, tipos e valores para consumo analítico. A implementação das transformações dessa camada é configurada no ambiente Databricks e não está presente nos arquivos atualmente versionados no repositório.

### Gold · Modelagem analítica

A camada Gold organiza os dados para consultas e indicadores, utilizando modelagem dimensional (*Star Schema*), com separação entre fatos e dimensões. A imagem do modelo disponibilizada neste repositório apresenta a estrutura de referência utilizada para as consultas no Athena.

## 🌍 Dados coletados

A integração utiliza os seguintes endpoints da API pública do Last.fm:

| Endpoint | Informação coletada |
|:--|:--|
| `chart.gettopartists` | Artistas mais populares globalmente, com nome, ouvintes e reproduções. |
| `chart.gettoptags` | Tags musicais mais populares globalmente. |
| `chart.gettoptracks` | Faixas mais populares globalmente, com nome, reproduções e artista. |
| `geo.gettopartists` | Ranking de artistas por país. |
| `geo.gettoptracks` | Ranking de faixas por país. |

### Cobertura geográfica

A coleta por país está configurada para:

| País | País | País |
|:--|:--|:--|
| Brasil | Estados Unidos | Argentina |
| México | China | Japão |
| Reino Unido | Canadá | Índia |
| Austrália | | |

Para cada país, o código solicita até 50 artistas e 50 faixas por meio dos endpoints geográficos.

### Conjuntos de dados gerados

| Arquivo | Principais campos |
|:--|:--|
| `artists.parquet` | ID, nome do artista, ouvintes e reproduções. |
| `genders.parquet` | ID e tag musical. |
| `tracks.parquet` | ID, nome da faixa, reproduções e artista. |
| `c_artists.parquet` | ID, artista e país. |
| `c_tracks.parquet` | ID, faixa, artista e país. |

Os arquivos são gerados em formato **Parquet**, adequado ao armazenamento colunar e à integração com Spark e Athena.

## ⚙️ Stack tecnológica

| Camada | Tecnologias | Responsabilidade |
|:--|:--|:--|
| **Linguagem** | Python | Integração, preparação e automação dos dados. |
| **Coleta** | Requests, Last.fm API | Requisições HTTP aos endpoints públicos. |
| **Preparação** | Pandas, PyArrow, Parquet | Conversão das respostas em estruturas tabulares e arquivos colunares. |
| **Orquestração** | Apache Airflow 2.11 | Agendamento e disparo do Job Databricks. |
| **Processamento distribuído** | Databricks, PySpark | Transformação e organização dos dados nas camadas analíticas. |
| **Data Lake** | Amazon S3 | Armazenamento dos dados nas camadas Medallion. |
| **Catálogo e consultas** | AWS Glue Data Catalog, Amazon Athena | Metadados e consultas SQL sobre os dados no S3. |
| **Business Intelligence** | Apache Superset, PyAthena | Conexão com Athena e visualização dos indicadores. |
| **Infraestrutura local** | Docker, Docker Compose, PostgreSQL | Execução e persistência dos serviços do Airflow. |

### Decisões arquiteturais

- **Airflow como orquestrador:** centraliza o agendamento e o disparo do processamento.
- **Databricks e PySpark:** permitem transformações distribuídas e separam o processamento da coleta.
- **Amazon S3:** funciona como armazenamento central do Data Lake, organizado por camada e domínio.
- **Parquet:** oferece formato colunar compatível com o ecossistema Spark e Athena.
- **Athena:** permite consultar os conjuntos de dados no S3 utilizando SQL.
- **Superset:** oferece uma camada de exploração visual para os dados disponibilizados pelo Athena.

## 🚀 Executando localmente

### Pré-requisitos

- [Docker Engine](https://docs.docker.com/engine/) e [Docker Compose v2](https://docs.docker.com/compose/).
- Uma conta e uma chave de API do [Last.fm](https://www.last.fm/api/account/create).
- Credenciais AWS com permissões para gravar no bucket S3 utilizado pelo projeto.
- Workspace Databricks com um Job configurado.
- Uma conexão do Airflow para o Databricks.

### 1. Clone o repositório

```bash
git clone https://github.com/filipemtr/LastFM-Tracker.git
cd LastFM-Tracker
```

### 2. Prepare os arquivos de configuração

O repositório fornece arquivos de exemplo. Crie as cópias utilizadas localmente:

```bash
cp .example.env .env
cp .example.docker-compose.yaml docker-compose.yaml
```

No Windows PowerShell:

```powershell
Copy-Item .example.env .env
Copy-Item .example.docker-compose.yaml docker-compose.yaml
```

Edite o arquivo `.env` com suas credenciais e configurações:

```dotenv
CLIENT_KEY=sua_chave_lastfm

AIRFLOW__CORE__FERNET_KEY=sua_chave_fernet

AWS_ACCESS_KEY_ID=sua_access_key
AWS_SECRET_ACCESS_KEY=sua_secret_key

DATABRICKS_HOST=https://seu-workspace.cloud.databricks.com
DATABRICKS_TOKEN=seu_token_databricks

JOB_ID=seu_job_id
```

Gere uma chave Fernet para o Airflow:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

> **Atenção:** o arquivo `.example.env` atual contém um placeholder de `JOB_ID` com sintaxe incorreta. Ao criar seu `.env`, utilize o formato `JOB_ID=valor`. Não publique o arquivo `.env` no GitHub.

### 3. Configure a conexão do Databricks no Airflow

A DAG utiliza o identificador de conexão `databricks_default`.

Com o Airflow iniciado, acesse a interface web e configure uma conexão com:

| Campo | Valor |
|:--|:--|
| **Connection Id** | `databricks_default` |
| **Connection Type** | Databricks |
| **Host** | URL do workspace Databricks |
| **Password / Token** | Token de acesso do Databricks |

O Job precisa existir no workspace e seu identificador deve corresponder ao valor configurado em `JOB_ID`.

> As variáveis `DATABRICKS_HOST` e `DATABRICKS_TOKEN` no arquivo de ambiente não criam automaticamente a conexão do Airflow. A conexão `databricks_default` deve ser cadastrada ou provisionada separadamente.

### 4. Inicie a infraestrutura

```bash
docker compose config
docker compose up --build -d
docker compose ps
```

O ambiente de desenvolvimento utiliza:

- PostgreSQL 17 como banco de metadados do Airflow.
- Apache Airflow 2.11 com LocalExecutor.
- Webserver, Scheduler e Triggerer em serviços separados.
- Um serviço de inicialização para migrar o banco e criar o usuário administrativo.

### 5. Acesse o Airflow

| Serviço | Endereço |
|:--|:--|
| **Airflow Webserver** | http://localhost:8080 |
| **PostgreSQL** | localhost:5432 |

O arquivo de exemplo cria um usuário administrativo local com credenciais `admin` / `admin`. Altere essas credenciais antes de expor o serviço fora do ambiente local.

### 6. Verifique a DAG

Na interface do Airflow:

1. Localize a DAG `lastfm_pipeline`.
2. Verifique se ela está habilitada.
3. Confira se a conexão `databricks_default` está configurada.
4. Confirme se o `JOB_ID` corresponde ao Job existente no workspace.
5. Execute manualmente a DAG para validar a integração.

A DAG utiliza o agendamento `@daily` e está configurada com `catchup=False`.

## ☁️ AWS e integração com Databricks

### Amazon S3

O código de ingestão utiliza o bucket:

```text
s3://lastfm-tracker/
```

Os arquivos são enviados para os seguintes prefixos:

```text
bronze/data/global_artists/
bronze/data/global_genders/
bronze/data/global_tracks/
bronze/data/country_data/artists_charts/
bronze/data/country_data/tracks_charts/
```

A região utilizada explicitamente no cliente Boto3 é `us-east-1`. O bucket precisa existir previamente e a identidade AWS utilizada pelo processo deve possuir permissões compatíveis com a gravação dos objetos.

### Databricks

O Airflow utiliza `DatabricksRunNowOperator` para iniciar um Job existente no workspace. O Job é identificado pela variável `JOB_ID` e utiliza a conexão `databricks_default`.

O ambiente Databricks é responsável pelo processamento configurado no workspace. As credenciais e permissões necessárias para acessar os dados no S3 devem ser disponibilizadas de forma segura ao ambiente de execução.

### Athena e Superset

O Amazon Athena consulta os dados armazenados no S3 por meio das tabelas registradas no catálogo de dados.

O Superset utiliza o driver PyAthena, instalado pela imagem definida em `superset/Dockerfile`, para estabelecer a conexão com o Athena.

A configuração de catálogo, workgroup, localização de resultados do Athena, permissões IAM e conexão do Superset é feita nos respectivos serviços da AWS e do Superset. Esses recursos não são provisionados pelo Docker Compose disponibilizado na raiz do repositório. O arquivo de Compose de exemplo inicia Airflow e PostgreSQL; ele não configura um serviço Superset.

## 🗂️ Estrutura do repositório

```text
LastFM-Tracker/
│
├── dags/
│   └── pipeline.py                 # DAG que dispara o Job Databricks
│
├── src/
│   ├── 01_etl.py                   # Preparação dos DataFrames e envio ao S3
│   ├── get_charts.py               # Extração dos rankings globais
│   └── get_country_info.py         # Extração dos rankings por país
│
├── public/
│   ├── databricks.jpeg             # Demonstração do Databricks
│   ├── starschema_athena.jpeg      # Modelo dimensional no Athena
│   └── apachesuperset.jpeg         # Dashboard Superset
│
├── superset/
│   └── Dockerfile                  # Imagem do Superset com PyAthena
│
├── .example.env                   # Modelo de variáveis de ambiente
├── .example.docker-compose.yaml   # Infraestrutura local do Airflow
├── Dockerfile                      # Imagem customizada do Airflow
├── requirements.txt               # Dependências Python
└── README.MD
```

## 🧪 Qualidade, limitações e próximos passos

O repositório contém a implementação dos módulos de extração, envio dos arquivos para a Bronze e orquestração do Job Databricks. Alguns componentes analíticos permanecem configurados fora do controle de versão.

### Limitações conhecidas da implementação atual

- **Histórico na Bronze:** os uploads utilizam chaves fixas no S3. Uma nova execução sobrescreve os objetos anteriores; portanto, a ingestão atual não mantém snapshots históricos automaticamente.
- **Criação de diretórios locais:** o script grava em subdiretórios de `data/raw`, mas não cria essas pastas automaticamente. Elas precisam existir no ambiente de execução.
- **Resiliência das chamadas HTTP:** os módulos de extração ainda precisam de timeout, validação de status HTTP, tratamento de respostas inválidas e política explícita de retry.
- **Configuração externa:** o Job Databricks, os notebooks de transformação e os recursos AWS não estão todos versionados neste repositório.
- **Agendamento e retries:** a DAG atual declara frequência diária e `catchup=False`, mas não define explicitamente uma política de retries no código versionado.
- **Credenciais:** o projeto depende de variáveis de ambiente e permissões AWS/Databricks que precisam ser configuradas adequadamente em cada ambiente.
- **Execução do Superset:** o repositório possui um Dockerfile customizado para o Superset, mas o Compose de exemplo não inclui o serviço nem sua configuração de conexão.

### Próximas evoluções

- Versionar os notebooks e as transformações PySpark utilizadas nas camadas Silver e Gold.
- Implementar partições por data de coleta para preservar histórico e evitar sobrescritas.
- Adicionar validações de schema, qualidade e integridade dos dados.
- Implementar logs estruturados, métricas e alertas de falha.
- Adicionar timeouts, retries e tratamento de rate limits nas chamadas à API.
- Automatizar a configuração do catálogo Glue e das tabelas analíticas.
- Incluir no repositório a configuração reproduzível do Superset e sua conexão com o Athena.
- Expandir os indicadores e dimensões disponíveis no dashboard.

## 🔐 Segurança e considerações

- Não armazene chaves da API Last.fm, tokens Databricks ou credenciais AWS diretamente no código.
- Não versione arquivos `.env` ou arquivos que contenham segredos.
- Utilize políticas IAM com privilégio mínimo para limitar o acesso ao bucket S3.
- Armazene tokens e credenciais de produção em mecanismos próprios de gerenciamento de segredos.
- Altere as credenciais administrativas padrão do Airflow antes de expor o ambiente.
- Utilize HTTPS nas integrações externas e revise o uso de endpoints HTTP no código de coleta.
- Restrinja o acesso às interfaces do Airflow, Databricks, Athena e Superset.

> [!WARNING]
> O repositório é um projeto de estudo e portfólio, não uma distribuição pronta para produção. A existência de uma arquitetura em nuvem ou de um pipeline automatizado não substitui monitoramento, testes, gestão de segredos, políticas de acesso e validação operacional.

## 📚 Referências

- [Last.fm API](https://www.last.fm/api)
- [Apache Airflow](https://airflow.apache.org/docs/)
- [Databricks Documentation](https://docs.databricks.com/)
- [Apache Spark / PySpark](https://spark.apache.org/docs/latest/api/python/)
- [Amazon S3](https://docs.aws.amazon.com/s3/)
- [Amazon Athena](https://docs.aws.amazon.com/athena/)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/)
- [Apache Superset](https://superset.apache.org/docs/)

---

<div align="center">

**LastFM-Tracker** · Transformando rankings musicais em dados prontos para análise. 🎧

Desenvolvido por [Filipe Monteiro](https://github.com/filipemtr) como projeto de estudo e portfólio em Engenharia de Dados.

</div>
