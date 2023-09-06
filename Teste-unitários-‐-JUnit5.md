# Testes da Classe ContaControllerTest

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




