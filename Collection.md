# Documentação da Coleção "banco"

**Objetivo da Coleção**: Esta coleção contém uma série de solicitações de API relacionadas a operações bancárias, como buscar contas, criar contas, realizar depósitos, saques, atualizar informações da conta e consultar saldos.

## Informações Gerais

- **Nome da Coleção**: banco
- **Identificador Único da Coleção**: 8be7e460-4b4e-46e0-897a-5a749bd24c12
- **Esquema da Coleção**: [Link para o Esquema JSON da Coleção](https://schema.getpostman.com/json/collection/v2.1.0/collection.json)
- **Exportador ID**: 27731489

## Solicitações

### 1. Conta

#### a. Buscar todas as contas

- **Método**: GET
- **Endpoint**: http://localhost:8080/contas
- **Descrição**: Esta solicitação busca todas as contas no sistema.
- **Resposta**:
  - **Código de Status**: 200 (OK)
  - **Corpo da Resposta**: Lista de contas em formato JSON.

#### b. Buscar conta por ID

- **Método**: GET
- **Endpoint**: http://localhost:8080/contas/{id}
- **Descrição**: Esta solicitação busca uma conta específica pelo ID.
- **Parâmetros**:
  - `{id}`: O ID da conta que deseja buscar.
- **Resposta**:
  - **Código de Status**: 200 (OK)
  - **Corpo da Resposta**: Informações da conta em formato JSON.

#### c. Criar conta

- **Método**: POST
- **Endpoint**: http://localhost:8080/contas
- **Descrição**: Esta solicitação cria uma nova conta.
- **Corpo da Solicitação**: Informações da conta em formato JSON.
- **Resposta**:
  - **Código de Status**: 201 (Created)
  - **Corpo da Resposta**: Informações da conta criada em formato JSON.

#### d. Atualizar conta por ID

- **Método**: PUT
- **Endpoint**: http://localhost:8080/contas/{id}
- **Descrição**: Esta solicitação atualiza uma conta existente pelo ID.
- **Parâmetros**:
  - `{id}`: O ID da conta que deseja atualizar.
- **Corpo da Solicitação**: Informações da conta atualizada em formato JSON.
- **Resposta**:
  - **Código de Status**: 201 (Created)
  - **Corpo da Resposta**: Informações da conta atualizada em formato JSON.

#### e. Deletar conta por ID

- **Método**: DELETE
- **Endpoint**: http://localhost:8080/contas/{id}
- **Descrição**: Esta solicitação deleta uma conta existente pelo ID.
- **Parâmetros**:
  - `{id}`: O ID da conta que deseja deletar.
- **Resposta**:
  - **Código de Status**: 200 (OK)

### 2. Operações

#### a. Depósito

- **Método**: GET
- **Endpoint**: http://localhost:8080/contas/operacoes/{id}?opcao=deposito&valor={valor}
- **Descrição**: Esta solicitação realiza um depósito em uma conta específica.
- **Parâmetros**:
  - `{id}`: O ID da conta em que deseja realizar o depósito.
  - `opcao`: "deposito" (indicando a operação de depósito).
  - `valor`: O valor a ser depositado.
- **Resposta**: Não especificada.

#### b. Saque

- **Método**: GET
- **Endpoint**: http://localhost:8080/contas/operacoes/{id}?opcao=saque&valor={valor}
- **Descrição**: Esta solicitação realiza um saque em uma conta específica.
- **Parâmetros**:
  - `{id}`: O ID da conta em que deseja realizar o saque.
  - `opcao`: "saque" (indicando a operação de saque).
  - `valor`: O valor a ser sacado.
- **Resposta**: Não especificada.

#### c. Consultar saldo

- **Método**: GET
- **Endpoint**: http://localhost:8080/contas/operacoes/{id}?opcao=consulta&valor=0
- **Descrição**: Esta solicitação consulta o saldo de uma conta específica.
- **Parâmetros**:
  - `{id}`: O ID da conta que deseja consultar.
  - `opcao`: "consulta" (indicando a operação de consulta).
  - `valor`: 0 (valor fixo para consulta de saldo).
- **Resposta**: Não especificada.

Esta documentação fornece informações detalhadas sobre cada solicitação na coleção "banco", incluindo métodos, endpoints, descrições, parâmetros e respostas esperadas. Certifique-se de substituir os valores dos parâmetros, como `{id}` e `{valor}`, pelos valores reais que deseja usar ao fazer as solicitações.