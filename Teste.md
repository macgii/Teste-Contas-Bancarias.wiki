# Cobertura de código - JaCoCo
![JaCoCo](https://github.com/macgii/assets/blob/main/jacoco.png)

## Resumo

O JaCoCo (Java Code Coverage) é uma ferramenta de código aberto que foi utilizada no projeto para medir a cobertura do código. <br/>A cobertura de código é uma métrica que indica quais partes do código-fonte foram executadas durante testes automatizados. <br/>A ferramenta garante a qualidade do software, identificando áreas não testadas e ajudando a melhorar a confiabilidade do código.

# Testes Unitarios - JUnit5

Este é um conjunto de testes para verificar o comportamento do controlador de Conta.

## Configuração de Teste

Os testes são executados com a anotação `@SpringBootTest` e o ambiente web é configurado como `WebEnvironment.RANDOM_PORT`. Além disso, são utilizadas as classes `TestRestTemplate` e `ContaRepository`.

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@DisplayName("Teste da classe ContaControllerTest")
class ContaControllerTest {

    @Autowired
    private TestRestTemplate testRestTemplate;
    
    @Autowired
    private ContaRepository contaRepository;
    
    // ...
}
```

Antes de cada teste, o método `deletarBanco()` é executado para garantir que o banco de dados esteja limpo.

```java
@BeforeEach
void deletarBanco(){
    contaRepository.deleteAll();
}
```

## Teste de Listagem de Contas (getAll)

O teste `getAll` verifica se o endpoint `/contas` retorna um Status Code OK (200) ao buscar todas as contas.

```java
@Test
@DisplayName("Método que busca todas as contas - getAll()")
void getAll() {
    // ...
}
```

## Teste de Busca de Conta por ID (getById)

O teste `getById` cria uma nova conta usando POST e, em seguida, verifica se é possível recuperá-la pelo ID. Ele compara os atributos da conta para garantir a consistência.

```java
@Test
@DisplayName("Método que busca conta por Id - getById()")
void getById() {
    // ...
}
```

## Teste de Criação de Conta (criarConta)

O teste `criarConta` verifica se é possível criar uma nova conta via POST e se o Status Code é 201 (CREATED).

```java
@Test
@DisplayName("Método criar para conta - criarConta()")
void criarConta() {
    // ...
}
```

## Teste de Atualização de Conta por ID (atualizarConta)

O teste `atualizarConta` cria uma nova conta usando POST e, em seguida, atualiza seus atributos. Ele verifica se o Status Code é 201 (CREATED) após a atualização.

```java
@Test
@DisplayName("Método que atualiza conta por Id - atualizarConta()")
void atualizarConta() {
    // ...
}
```

## Teste de Exclusão de Conta por ID (deletar)

O teste `deletar` cria uma nova conta usando POST e, em seguida, exclui a conta por seu ID. Ele verifica se o Status Code é 200 (OK) após a exclusão.

```java
@Test
@DisplayName("Método que exclui conta por Id - deletar()")
void deletar() {
    // ...
}
```

## Teste da Classe ContaServiceTest

Este é um conjunto de testes unitários para a classe `ContaService`.

## Configuração de Teste

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@DisplayName("Teste da classe ContaServiceTest")
class ContaServiceTest {
```

- `@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)` configura o ambiente de teste com um servidor web em uma porta aleatória.
- `@DisplayName` define um nome descritivo para a classe de teste.

## Injeção de Dependências

```java
@Autowired
private TestRestTemplate testRestTemplate;

@Autowired
ContaService contaService;
```

- `TestRestTemplate` é uma instância para fazer chamadas HTTP em testes.
- `ContaService` é a classe de serviço a ser testada, que é injetada para fins de teste.

## Teste: consultarSaldo()

```java
@Test
@DisplayName("Método que consulta saldo - consultarSaldo()")
void consultarSaldo() {
    // Cria uma instância da classe Conta com valores específicos
    Conta conta = new Conta(1L, "Ana Catarina", 12394508407L, 87667328, 1800);
    // Chama o método para consultar o saldo da conta
    float saldo = contaService.consultarSaldo(conta);
    // Compara o saldo retornado com o saldo esperado
    assertEquals(saldo, conta.getSaldo(), "O saldo da conta deve ser igual");
}
```

- Este teste verifica o método `consultarSaldo()` da classe `ContaService`.

## Teste: depositar()

```java
@Test
@DisplayName("Método que adiciona saldo - depositar()")
void depositar() {
    // Cria uma instância da classe Conta com valores específicos
    Conta conta = new Conta(1L, "Ana Catarina", 12394508407L, 87667328, 1800);
    // Chama o método para depositar 1000 unidades na conta
    contaService.depositar(1000, conta);
    // Compara o saldo atualizado com o saldo esperado após o depósito
    assertEquals(2800, conta.getSaldo(), "O saldo da conta deve ser igual após o depósito");
}
```

- Este teste verifica o método `depositar()` da classe `ContaService`.

## Teste: sacar()

```java
@Test
@DisplayName("Método que subtrai saldo - sacar()")
void sacar() {
    // Cria uma instância da classe Conta com valores específicos
    Conta conta = new Conta(1L, "Ana Catarina", 12394508407L, 87667328, 1800);
    // Chama o método para sacar 200 unidades da conta
    contaService.sacar(200, conta);
    // Compara o saldo atualizado com o saldo esperado após o saque
    assertEquals(1600, conta.getSaldo(), "O saldo da conta deve ser igual após o saque");
}
```

- Este teste verifica o método `sacar()` da classe `ContaService`.

## Teste: servicos()

```java
@Test
@DisplayName("Método que escolhe serviço - servicos()")
void sevicos() {
    // Cria uma entidade HTTP com uma instância de Conta para criar uma conta via HTTP POST
    HttpEntity<Conta> requisicao = new HttpEntity<Conta>(new Conta(null, "Catarina", 12394508409L, 87667322, 2800));
    ResponseEntity<Conta> resposta = testRestTemplate.exchange("/contas", HttpMethod.POST, requisicao, Conta.class);
    // Verifica se a resposta HTTP é um status de criação
    assertEquals(HttpStatus.CREATED, resposta.getStatusCode(), "O Status Code da conta criada deve ser igual");
    Long id = resposta.getBody().getId();

    // Realiza chamadas aos métodos de serviço via ContaService e verifica os Status Codes
    ResponseEntity<Conta> consulta = contaService.servicos("consulta", 0, id);
    assertEquals(HttpStatus.OK, consulta.getStatusCode(), "O Status Code da consulta deve ser igual");

    ResponseEntity<Conta> deposito = contaService.servicos("deposito", 100, id);
    assertEquals(HttpStatus.OK, deposito.getStatusCode(), "O Status Code do depósito deve ser igual");

    ResponseEntity<Conta> saque = contaService.servicos("saque", 50, id);
    assertEquals(HttpStatus.OK, saque.getStatusCode(), "O Status Code do saque deve ser igual");

    ResponseEntity<Conta> consulta2 = contaService.servicos("deposito", 0, 0L);
    assertEquals(HttpStatus.NOT_FOUND, consulta2.getStatusCode(), "O Status Code do erro deve ser igual");
}
```

- Este teste verifica o método `servicos()` da classe `ContaService` para diferentes tipos de serviços e verifica os códigos de status HTTP.


# Teste de integração - Collection Banco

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
