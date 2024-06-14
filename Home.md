# Bem-vindo ao Wiki do Projeto

## Visão Geral

Este projeto utiliza um Raspberry Pi como microcomputador para interagir com Arduinos, gerenciar a base de dados da aplicação e realizar a comunicação entre o servidor da Cloud e os Arduinos. Este repositório três componentes principais:

1. **Raspberry Pi Communications (rpicommunications)**
2. **Database Initialization (database_init)**
3. **Requirements (requirements.txt)**

## Índice 

- [Servidor Raspberry Pi](#servidor-raspberry-pi)
- [Database Initialization](#database-initialization)
- [Requirements](#requirements)
- [Instalação e Execução](#instalação-e-execução)

## Servidor Raspberry Pi 

Este é o servidor que corre no Raspberry Pi. Presente no script `rpicommunications.py`. Ele é responsável por:

- Gerenciar a comunicação entre o Raspberry Pi e os Arduinos.
- Interagir com a base de dados.
- Facilitar a comunicação entre o servidor da Cloud e os Arduinos.

## Índice rpicommunications.py

- [Frameworks e Bibliotecas Utilizadas](#frameworks-e-bibliotecas-utilizadas)
  - [Frameworks](#frameworks)
  - [Bibliotecas](#bibliotecas)
- [Configuração do Servidor](#configuração-do-servidor)
- [Variáveis Globais](#variáveis-globais)
- [Endpoints](#endpoints)
  - [GET /get_bowls_list](#get-get_bowls_list)
  - [GET /get_arduino_count](#get-get_arduino_count)
  - [GET /get_daily_goal](#get-get_daily_goal)
  - [GET /get_food_amount](#get-get_food_amount)
  - [GET /get_last_feeding_time](#get-get_last_feeding_time)
  - [POST /set_daily_goal](#post-set_daily_goal)
  - [POST /set_feeding_time](#post-set_feeding_time)
  - [POST /add_bowl](#post-add_bowl)
  - [POST /control_motor](#post-control_motor)
  - [GET /control_motor](#get-control_motor)
  - [GET /get_bowl_weight](#get-get_bowl_weight)
- [Tarefas em Segundo Plano](#tarefas-em-segundo-plano)
  - [get_add_bowl](#get_add_bowl)
  - [send_bowls_list](#send_bowls_list)
  - [send_daily_goal](#send_daily_goal)
  - [send_ard_num](#send_ard_num)
  - [send_food_amount](#send_food_amount)
  - [send_feeding_time](#send_feeding_time)
  - [get_set_daily_goal](#get_set_daily_goal)
  - [get_set_feeding_time](#get_set_feeding_time)
  - [send_bowl_weight](#send_bowl_weight)
  - [reset_scale](#reset_scale)
  - [send_motor_info](#send_motor_info)
- [Manipulador de Conexão Arduino](#manipulador-de-conexão-arduino)

## Frameworks e Bibliotecas Utilizadas

### Frameworks
- **Flask**: Usado para criar a API REST do servidor.
- **Flask-RESTful**: Usado para a construção da API RESTful.

### Bibliotecas
- **requests**: Utilizada para fazer requisições HTTP ao servidor na Cloud.
- **sqlite3**: Usada para interação com o banco de dados SQLite.
- **threading**: Utilizada para gerenciar tarefas em segundo plano.
- **time**: Usada para manipulação de horários e intervalos de tempo.
- **socket**: Utilizada para criar e gerenciar conexões de socket com dispositivos Arduino.


## Configuração do Servidor

- **Host**: 0.0.0.0 (escuta em todas as interfaces de rede disponíveis)
- **Porta**: 5000

O servidor estabelece comunicação via socket para lidar com conexões com dispositivos Arduino.

## Variáveis Globais

- **urlserver**: URL do servidor na Cloud, usada para enviar e receber dados.
- **urlrpi**: URL do servidor Raspberry Pi local, usada para comunicação interna.
- **lastMotorState**: Armazena o estado mais recente do motor (ligado ou desligado).
- **lastWeightState**: Armazena o estado mais recente do peso da tigela.
- **sockets_dic**: Dicionário que armazena conexões de socket ativas com os dispositivos Arduino.

## Endpoints

### GET /get_bowls_list

**Descrição**: Recupera a lista de tigelas.

**Resposta**:
- `200 OK`: Objeto JSON contendo a lista de tigelas.

### GET /get_arduino_count

**Descrição**: Recupera a contagem de dispositivos Arduino conectados que ainda não foram atribuídos a um animal.

**Resposta**:
- `200 OK`: Objeto JSON contendo a contagem de dispositivos Arduino.

### GET /get_daily_goal

**Descrição**: Recupera a meta diária para uma tigela específica.

**Parâmetros**:
- `bowl_name`: O nome da tigela.

**Resposta**:
- `200 OK`: Objeto JSON contendo a meta diária da tigela especificada.

### GET /get_food_amount

**Descrição**: Recupera a quantidade de comida dispensada para uma tigela específica.

**Parâmetros**:
- `bowl_name`: O nome da tigela.

**Resposta**:
- `200 OK`: Objeto JSON contendo a quantidade de comida dispensada para a tigela especificada.

### GET /get_last_feeding_time

**Descrição**: Recupera o último horário de alimentação para uma tigela específica.

**Parâmetros**:
- `bowl_name`: O nome da tigela.

**Resposta**:
- `200 OK`: Objeto JSON contendo o último horário de alimentação da tigela especificada.

### POST /set_daily_goal

**Descrição**: Define a meta diária para uma tigela específica.

**Corpo da Solicitação**:
- `bowl_name`: O nome da tigela.
- `daily_goal`: A meta diária a ser definida.

**Resposta**:
- `200 OK`: Objeto JSON confirmando a atualização.

### POST /set_feeding_time

**Descrição**: Define o horário de alimentação para uma tigela específica.

**Corpo da Solicitação**:
- `bowl_name`: O nome da tigela.
- `feeding_time`: O horário de alimentação a ser definido.

**Resposta**:
- `200 OK`: Objeto JSON confirmando a atualização.

### POST /add_bowl

**Descrição**: Adiciona uma nova tigela ao sistema.

**Corpo da Solicitação**:
- `bowl_name`: O nome da tigela.
- `daily_goal`: A meta diária para a tigela.
- `user_id`: O ID do usuário.

**Resposta**:
- `200 OK`: Objeto JSON confirmando a adição.

### POST /control_motor

**Descrição**: Controla o estado do motor (ligado/desligado) para a alimentação.

**Corpo da Solicitação**:
- `message`: 'on' ou 'off' para controlar o motor.

**Resposta**:
- `200 OK`: Objeto JSON confirmando a alteração do estado do motor.

### GET /control_motor

**Descrição**: Recupera o estado atual do motor.

**Resposta**:
- `200 OK`: Objeto JSON contendo o estado do motor.

### GET /get_bowl_weight

**Descrição**: Recupera o peso de uma tigela específica.

**Parâmetros**:
- `bowl_name`: O nome da tigela.

**Resposta**:
- `200 OK`: Objeto JSON contendo o peso da tigela especificada.

## Tarefas em Segundo Plano

### get_add_bowl

**Descrição**: Faz requisições ao endpoint `/send_bowl` do servidor na Cloud para verificar se há uma nova tigelas a ser adicionada. Se houver, adiciona as tigelas ao banco de dados local.

  - **GET** `/send_bowl` do servidor na Cloud:
  - Recebe: `bowl_name`, `daily_goal`, `user_id`
  - Envia: `/add_bowl` no servidor local (Raspberry Pi) se a tigela não existir

### send_bowls_list

**Descrição**: Faz requisições ao endpoint `/send_bowls_list` do servidor na Cloud para verificar se há um pedido para enviar a lista de tigelas. Se houver, envia a lista de tigelas para o servidor na Cloud.

  - **GET** `/send_bowls_list` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar a lista)
  - Envia: `/get_bowls_list` no servidor local (Raspberry Pi) e, em seguida, envia a lista de tigelas para `/send_bowls_list` no servidor na Cloud


### send_daily_goal

**Descrição**: Faz requisições ao endpoint `/send_daily_goal` do servidor na Cloud para verificar se há um pedido para enviar a dose diária. Se houver, envia a meta dose para o servidor na Cloud.

  - **GET** `/send_daily_goal` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar a meta diária) e `bowl_name`
  - Envia: `/get_daily_goal` no servidor local (Raspberry Pi) com `bowl_name` e, em seguida, envia a meta diária para `/send_daily_goal` no servidor na Cloud

### send_ard_num

**Descrição**: Faz requisições ao endpoint `/send_arduinos_count` do servidor na Cloud para verificar se há um pedido para enviar a contagem de dispositivos Arduino conectados. Se houver, envia a contagem para o servidor na Cloud.

  - **GET** `/send_arduinos_count` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar o número de Arduinos)
  - Envia: `/get_arduino_count` no servidor local (Raspberry Pi) e, em seguida, envia o número de Arduinos para `/send_arduinos_count` no servidor na Cloud

### send_food_amount

**Descrição**: Faz requisições ao endpoint `/send_food_amount` do servidor na Cloud para verificar se há um pedido para enviar a quantidade de comida dispensada. Se houver, envia a quantidade de comida dispensada para o servidor na Cloud.

  - **GET** `/send_food_amount` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar a quantidade de comida) e `bowl_name`
  - Envia: `/get_food_amount` no servidor local (Raspberry Pi) com `bowl_name` e, em seguida, envia a quantidade de comida para `/send_food_amount` no servidor na Cloud

### send_feeding_time

**Descrição**: Faz requisições ao endpoint `/send_last_feeding_time` do servidor na Cloud para verificar se há um pedido para enviar o último horário de alimentação. Se houver, envia o horário para o servidor na Cloud.

  - **GET** `/send_last_feeding_time` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar o último horário de alimentação) e `bowl_name`
  - Envia: `/get_last_feeding_time` no servidor local (Raspberry Pi) com `bowl_name` e, em seguida, envia o último horário de alimentação para `/send_last_feeding_time` no servidor na Cloud

### get_set_daily_goal

**Descrição**: Faz requisições ao endpoint `/rpi_set_daily_goal` do servidor na Cloud para verificar se há um pedido para definir a dose diária. Se houver, define a dose diária no banco de dados local.

  - **GET** `/rpi_set_daily_goal` do servidor na Cloud:
  - Recebe: `message` (indicando se deve configurar a meta diária), `bowl_name`, `daily_goal`
  - Envia: `/set_daily_goal` no servidor local (Raspberry Pi) com `bowl_name` e `daily_goal` e, em seguida, confirma a ação para `/rpi_set_daily_goal` no servidor na Cloud

### get_set_feeding_time

**Descrição**: Faz requisições ao endpoint `/rpi_set_feeding_time` do servidor na Cloud para verificar se há um pedido para definir o horário de alimentação. Se houver, define o horário de alimentação no banco de dados local.

  - **GET** `/rpi_set_feeding_time` do servidor na Cloud:
  - Recebe: `message` (indicando se deve configurar o horário de alimentação), `bowl_name`, `feeding_time`
  - Envia: `/set_feeding_time` no servidor local (Raspberry Pi) com `bowl_name` e `feeding_time` e, em seguida, confirma a ação para `/rpi_set_feeding_time` no servidor na Cloud

### send_bowl_weight

**Descrição**: Faz requisições ao endpoint `/send_bowl_weight` do servidor na Cloud para verificar se há um pedido para enviar o peso da tigela. Se houver, envia o peso da tigela para o servidor na Cloud.

  - **GET** `/send_bowl_weight` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar o peso da tigela) e `bowl_name`
  - Envia: Calcula o peso atual da tigela subtraindo o peso base armazenado do peso recebido do Arduino e, em seguida, envia o peso calculado para `/send_bowl_weight` no servidor na Cloud

### reset_scale

**Descrição**: Faz requisições ao endpoint `/send_reset_bowl` do servidor na Cloud para verificar se há um pedido para redefinir a balança. Se houver, envia um pedido ao Arduino via socket com o comando reset_Scale e atualiza a base de dados o valor retornado pelo arduino.

  - **GET** `/send_reset_bowl` do servidor na Cloud:
  - Recebe: `message` (indicando se deve resetar a balança) e `bowl_name`
  - Envia: Envia um comando de resetar a balança para o Arduino e atualiza o peso da tigela no banco de dados local e, em seguida, confirma a ação para `/send_reset_bowl` no servidor na Cloud

### send_motor_info

**Descrição**: Faz requisições ao endpoint `/send_control_motor` do servidor na Cloud para verificar se há um pedido para controlar o motor. Se houver, envia o comando correspondente ao motor para o Arduino.

  - **GET** `/send_control_motor` do servidor na Cloud:
  - Recebe: `message` (indicando se deve enviar o comando do motor), `bowl_name`, `motor_state`
  - Envia: Envia o comando apropriado (`activate_motor` ou `deactivate_motor`) para o Arduino e, em seguida, confirma a ação para `/send_control_motor` no servidor na Cloud

## Manipulador de Conexão Arduino

**Descrição**: Lida com conexões de entrada de dispositivos Arduino, garantindo que eles sejam registrados e acompanhados no banco de dados local. Mantém um dicionário de conexões de socket ativas para comunicação com os Arduinos.


## Database Initialization

Este script (database_init.py) em Python utiliza o módulo `sqlite3` para criar e configurar uma nova base de dados SQLite chamada `database.db`. Ele define quatro tabelas principais: `Users`, `Bowls`, `UserBowls` e `arduinos_animal`, cada uma com suas respectivas colunas e restrições de chave estrangeira.

# Índice database_init.py

1. [Estrutura da Base de Dados](#estrutura-da-base-de-dados)
   - 2.1 [Tabela `Users`](#tabela-users)
   - 2.2 [Tabela `Bowls`](#tabela-bowls)
   - 2.3 [Tabela `UserBowls`](#tabela-userbowls)
   - 2.4 [Tabela `arduinos_animal`](#tabela-arduinos_animal)
2. [Funcionamento do Script](#funcionamento-do-script)
   - 3.1 [Conexão com a Base de Dados](#conexão-com-a-base-de-dados)
   - 3.2 [Drop de Tabelas Existentes](#drop-de-tabelas-existentes)
   - 3.3 [Criação das Tabelas](#criação-das-tabelas)
   - 3.4 [Commit e Fechamento da Conexão](#commit-e-fechamento-da-conexão)
3. [Uso Recomendado](#uso-recomendado)


### Estrutura da Base de Dados

1. **Tabela `Users`:**
   - **`user_id`**: Chave primária (Primary Key) do tipo VARCHAR(250), usada para identificar usuários.

2. **Tabela `Bowls`:**
   - **`animal_name`**: Chave primária do tipo VARCHAR(50), identifica as tigelas.
   - **`daily_dose`**: Armazena a dose diária em INTEGER.
   - **`bowl_weight`**: Peso da tigela em FLOAT.
   - **`food_dispensed`**: Quantidade de comida dispensada em INTEGER.
   - **`last_food`**: Último alimento fornecido em VARCHAR(250).

3. **Tabela `UserBowls`:**
   - **`user_id`**: Chave estrangeira (Foreign Key) referenciando `Users(user_id)`.
   - **`animal_name`**: Chave estrangeira referenciando `Bowls(animal_name)`.
   - Chave primária composta por (`user_id`, `animal_name`).

4. **Tabela `arduinos_animal`:**
   - **`arduino_id`**: Chave primária do tipo VARCHAR(250), identifica os Arduinos.
   - **`animal_name`**: Chave estrangeira referenciando `Bowls(animal_name)`.

### Funcionamento do Script

1. **Conexão com a Base de Dados:**
   - O script se conecta ao banco de dados SQLite `database.db` usando `sqlite3.connect()`.

2. **Drop de Tabelas Existentes:**
   - Antes de criar as novas tabelas, o script verifica se tabelas anteriores existem e, se sim, as descarta usando `DROP TABLE IF EXISTS`.

3. **Criação das Tabelas:**
   - São criadas as tabelas `Users`, `Bowls`, `UserBowls` e `arduinos_animal` com a estrutura definida usando `CREATE TABLE`.

4. **Commit e Fechamento da Conexão:**
   - Após definir todas as tabelas, as alterações são confirmadas com `conn.commit()` e a conexão é fechada usando `conn.close()`.

### Uso Recomendado

- **Execução:** Executar este script uma vez para inicializar a base de dados ou sempre que for preciso recriar as tabelas.

## Requirements

Este arquivo (requirements.txt) lista as bibliotecas Python necessárias para executar o sistema. O arquivo atual não está atualizado e pode ser necessário instalar outras bibliotecas além das listadas aqui.

- **python-socketio**: Biblioteca para comunicação via socket em Python.
- **flask**: Framework web para construção de APIs e aplicações web em Python.
- **flask-socketio**: Extensão do Flask para comunicação bidirecional em tempo real entre clientes e servidor através de WebSockets.

Para garantir que o sistema funcione corretamente, pode ser necessário instalar outras dependências além das listadas neste arquivo. Recomenda-se verificar e instalar quaisquer outras bibliotecas necessárias conforme especificações adicionais do sistema ou do ambiente de desenvolvimento.


## Instalação e Execução

Para instalar e executar o servidor no Raspberry Pi, siga os seguintes passos:

1. **Fazer o download do repositório:**
    Fazer o download do repositório, descomprimir o mesmo e entrar dentro da pasta onde se encontram os ficheiros.

2. **Instalar Dependências**:
    ```bash
    pip install -r requirements.txt
    pip install pysqlite3 
    pip install requests
    pip install Flask-RESTful
    ```

3. **Inicializar a Base de Dados**:
    ```bash
    python database_init.py
    ```

4. **Iniciar o Servidor**:
    ```bash
    python rpicommunications.py
    ```