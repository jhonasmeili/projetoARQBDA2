# INSTRUÇOES DE CONFIGURAÇAO
### 1. Configuração inicial

1. Como Usuário Admin/System, executar o arquivo CREATE USERS.sql
2. Como Usuário TSEAdmin, Executar os aquivos em ordem: 1. CREATE TABLES.sql, 2. CREATE TRIGGERS PROCEEDURES AND FUNCTIONS.sql, 3. CREATE VIEWS.sql, 4. USER GRANTS.sql

### 2. Carregamento dos dados gerais

Executar o carregamento dos scripts em Dados sql na seguinte ordem:

1. DADOS REGIAO.sql
2. DADOS UF.sql
3. DADOS MUNICIPIO.sql
4. DADOS ZONA.sql

5. DADOS CARGO.sql
6. DADOS PARTIDO.sql
7. DADOS CANDIDATO.sql

### 3. Carregamento dos dados de voto

Os dados da planilha voto podem ser carregados de duas formas

1. A partir dos arquivos DADOS VOTO 1.sql e DADOS VOTO 2.sql
2. Importação direta via csv, pelo arquivo PLANILHA DADOS VOTO.csv na pasta Dados csv

ATENÇÃO: É recomendado utilizar-se do segundo método, já que os scripts .sql podem levar mais de 40 minutos para carregar a massa de dados
