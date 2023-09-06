# Teste da Classe ContaServiceTest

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