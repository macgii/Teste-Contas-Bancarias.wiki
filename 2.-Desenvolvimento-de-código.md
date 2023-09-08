# Classe Conta

A classe `Conta` representa uma entidade de conta bancária com atributos como id, titular, CPF, número da conta e saldo. É usada para persistir informações sobre contas bancárias em um banco de dados.

## Atributos

- **id** (Long): O identificador único da conta.

- **titular** (String): O nome do titular da conta.

- **cpf** (long): O número de CPF (Cadastro de Pessoas Físicas) do titular da conta.

- **numeroConta** (int): O número da conta bancária.

- **saldo** (float): O saldo atual da conta.

## Construtores

### Construtor Padrão

```java
public Conta() {
    // Construtor padrão vazio
}
```

### Construtor Parametrizado

```java
public Conta(@NotBlank @Size(min = 2) String titular, @Min(10000000000L) @Max(99999999999L) long cpf,
        @Min(10000000) @Max(99999999) int numeroConta, @Min(0) float saldo) {
    // Construtor parametrizado para criar uma nova instância da conta com atributos.
}
```

## Anotações JPA

- `@Entity`: Marca a classe como uma entidade JPA, permitindo sua persistência em um banco de dados.

- `@Table(name ="tb_contas")`: Especifica o nome da tabela no banco de dados associada a esta entidade.

- `@Id`: Indica que o campo `id` é a chave primária da entidade.

- `@GeneratedValue(strategy = GenerationType.IDENTITY)`: Define a estratégia de geração de valor para o campo `id` como identidade.

- `@Column(name = "cpf", unique = true)`: Define o nome da coluna no banco de dados para o campo `cpf` e especifica que deve ser único.

- `@NotBlank` e `@Size(min = 2)`: Validam as restrições de tamanho e não nulidade para o campo `titular`.

- `@Min(10000000000L)` e `@Max(99999999999L)`: Validam os limites mínimo e máximo para o campo `cpf`.

- `@Min(10000000)` e `@Max(99999999)`: Validam os limites mínimo e máximo para o campo `numeroConta`.

- `@Min(0)`: Valida que o saldo não pode ser negativo.


# Classe ContaDTO

A classe `ContaDTO` representa um objeto de Transferência de Dados (DTO) para informações de conta bancária. Ela é usada para encapsular dados relacionados a uma conta bancária, como ID, titular, CPF e número da conta.

## Campos

- `id` (Long): O ID único da conta bancária.
- `titular` (String): O nome do titular da conta bancária.
- `cpf` (long): O número do CPF do titular da conta bancária.
- `numeroConta` (int): O número da conta bancária.

## Métodos

Esta classe geralmente incluirá métodos getters e setters para acessar e modificar os campos privados (id, titular, cpf e numeroConta) de acordo com as necessidades do seu projeto. Além disso, você pode adicionar construtores, métodos auxiliares e validações de dados conforme necessário.

Exemplo de um método getter para o campo `id`:

```java
public Long getId() {
    return id;
}
```

## Exemplo de Uso

Aqui está um exemplo de como você pode criar e usar um objeto `ContaDTO`:

```java
ContaDTO conta = new ContaDTO();
conta.setId(1L);
conta.setTitular("João da Silva");
conta.setCpf(12345678901L);
conta.setNumeroConta(1001);
```


## ContaRepository

A interface `ContaRepository` é uma parte do sistema de persistência de dados que lida com operações relacionadas à entidade `Conta`. Esta interface estende a interface `JpaRepository` do Spring Data JPA, que fornece métodos predefinidos para operações de CRUD (Create, Read, Update, Delete) em objetos do tipo `Conta`.

### Métodos Herdados

- `save(S entity)`: Salva uma entidade `Conta` no banco de dados.
- `findById(ID id)`: Busca uma entidade `Conta` pelo seu ID.
- `findAll()`: Recupera todas as entidades `Conta` no banco de dados.
- `deleteById(ID id)`: Exclui uma entidade `Conta` pelo seu ID.

### Customizações

Nenhuma customização adicional é fornecida nesta interface, pois a funcionalidade básica já é tratada pelos métodos herdados da interface `JpaRepository`.

### Exemplo de Uso

```java
import org.springframework.data.jpa.repository.JpaRepository;

@Repository
public interface ContaRepository extends JpaRepository<Conta, Long> {
    // Nenhum método personalizado é necessário aqui, pois os métodos básicos são herdados.
}
```

Esta interface permite a interação com a entidade `Conta` usando métodos de persistência padrão, facilitando a busca, criação, atualização e exclusão de registros no banco de dados.


# Classe Controller
```java
@RestController
@RequestMapping("/contas")
@Tag(name = "Contas", description = "Operações relacionadas aos contas")
public class ContaController {
```

- `@RestController`: Esta anotação marca a classe como um controlador de API REST, indicando que os métodos desta classe lidarão com solicitações HTTP e retornarão respostas HTTP.

- `@RequestMapping("/contas")`: Define o mapeamento de URL para esta classe de controle. Todas as solicitações que começam com "/contas" serão manipuladas por esta classe.

- `@Tag(name = "Contas", description = "Operações relacionadas aos contas")`: Esta parece ser uma anotação personalizada usada para documentação da API. Ela descreve a tag e a descrição relacionada às operações nesta classe.

```java
	private static final Logger logger = LoggerFactory.getLogger(ContaController.class);

	@Autowired
	private ContaRepository contaRepository;

	@Autowired
	private ContaService contaService;
```

- `private static final Logger logger`: Declara um objeto de registro para registrar informações e eventos do aplicativo.

- `@Autowired`: Essa anotação é usada para injetar (inserir) instâncias de `ContaRepository` e `ContaService` automaticamente. Essas dependências são gerenciadas pelo Spring Framework.

```java
	@Operation(summary = "Obter contas", description = "Operação que lista todas as contas bancárias.")
	@ApiResponse(responseCode = "200", description = "Lista de contas encontrada.")
	@GetMapping
	public ResponseEntity<List<Conta>> getAll() {
```

- `@Operation` e `@ApiResponse`: Essas anotações são usadas para documentar a operação da API. O `@Operation` fornece um resumo e descrição da operação, enquanto `@ApiResponse` descreve as respostas possíveis.

- `@GetMapping`: Define um método GET que mapeia para a raiz ("/") da URL "/contas". Isso significa que esse método será chamado quando uma solicitação GET for feita para "/contas".

```java
	@Operation(summary = "Obter conta por ID", description = "Operação que busca conta bancária por ID.")
	@ApiResponses(value = { @ApiResponse(responseCode = "200", description = "Conta encontrada com sucesso."),
			@ApiResponse(responseCode = "404", description = "Conta não encontrada") })
	@GetMapping("/{id}")
	public ResponseEntity<Conta> getById(
```

- Este é um método GET que mapeia para "/contas/{id}". Ele permite obter informações sobre uma conta bancária com base no ID fornecido.

```java
	@Operation(summary = "Criar conta", description = "Operação que cria uma conta bancária.")
	@ApiResponse(responseCode = "201", description = "Conta criada com sucesso.")
	@PostMapping
	public ResponseEntity<Conta> criarConta(
```

- Este é um método POST que permite criar uma nova conta bancária.

```java
	@Operation(summary = "Atualizar conta por ID", description = "Operação que atualiza dados de uma conta bancária por ID.")
	@ApiResponse(responseCode = "201", description = "Conta atualizada com sucesso.")
	@PutMapping("/{id}")
	public ResponseEntity<Conta> atualizarConta(
```

- Este é um método PUT que permite atualizar os dados de uma conta bancária existente com base no ID fornecido.

```java
	@Operation(summary = "Deletar conta por ID", description = "Operação que deleta uma conta bancária por ID.")
	@ApiResponse(responseCode = "200", description = "Conta deletada com sucesso.")
	@DeleteMapping("/{id}")
	public void deletar(@Parameter(in = ParameterIn.PATH, description = "ID da conta") @PathVariable Long id) {
```

- Este é um método DELETE que permite excluir uma conta bancária com base no ID fornecido.

```java
	@GetMapping("operacoes/{id}")
	public ResponseEntity<Conta> operacao(@RequestParam("opcao") String opcao, @RequestParam("valor") float valor,
			@PathVariable Long id) {
```

- Este método GET parece ser usado para realizar operações específicas em uma conta bancária com base em uma opção e valor fornecidos.

Este código é típico de uma API RESTful que gerencia contas bancárias. Ele define operações para listar contas, obter contas por ID, criar contas, atualizar contas e excluir contas, além de permitir operações personalizadas nas contas. O código também inclui documentação das operações da API usando anotações como `@Operation` e `@ApiResponse`.

# ContaService

A classe `ContaService` é responsável por fornecer serviços relacionados a contas bancárias, como saque, depósito e consulta de saldo.

## Atributos

- `contaRepository`: Uma instância de `ContaRepository` usada para acessar dados de contas bancárias.
- `logger`: Um objeto de registro de logs para registrar informações e eventos.

```java
@Autowired
private ContaRepository contaRepository;
private static final Logger logger = LoggerFactory.getLogger(ContaService.class);
```

## Métodos

### `sacar(float valorSaque, Conta conta)`

Este método inicia uma operação de saque em uma conta bancária. Ele deduzirá o valor especificado do saldo da conta se houver saldo disponível suficiente. Caso contrário, a operação não terá efeito.

```java
public void sacar(float valorSaque, Conta conta) {
    logger.info("ContaService: Iniciando método sacar() - valorSaque = {}, conta = {}", valorSaque, conta);
    if (conta.getSaldo() > valorSaque) {
        conta.setSaldo(conta.getSaldo() - valorSaque);
    }
}
```

### `depositar(float valorDeposito, Conta conta)`

Este método permite realizar um depósito em uma conta bancária. Ele aumenta o saldo da conta em conformidade com o valor do depósito especificado.

```java
public void depositar(float valorDeposito, Conta conta) {
    logger.info("ContaService: Iniciando método depositar() - valorDeposito = {}, conta = {}", valorDeposito, conta);
    conta.setSaldo(conta.getSaldo() + valorDeposito);
}
```

### `consultarSaldo(Conta conta)`

Este método retorna o saldo atual de uma conta bancária.

```java
public float consultarSaldo(Conta conta) {
    logger.info("ContaService: Iniciando método consultarSaldo() - conta = {}", conta);
    return conta.getSaldo();
}
```

### `servicos(String opcao, float valor, Long id)`

Este método executa vários serviços com base na opção fornecida. Os serviços disponíveis incluem:
- `"consulta"`: Consulta o saldo da conta.
- `"deposito"`: Realiza um depósito na conta.
- `"saque"`: Inicia uma operação de saque na conta.

```java
public ResponseEntity<Conta> servicos(String opcao, float valor, Long id) {
    opcao = opcao.replaceAll("[\n\r]", "_");
    logger.info("ContaService: Iniciando método servicos() - opcao = {}, valor = {}, id = {}", opcao, valor, id);
    Optional<Conta> resposta = contaRepository.findById(id);

    if (resposta.isPresent()) {
        Conta conta = resposta.get();

        switch (opcao) {
            case "consulta":
                consultarSaldo(conta);
                break;
            case "deposito":
                depositar(valor, conta);
                contaRepository.save(conta);
                break;
            case "saque":
                sacar(valor, conta);
                contaRepository.save(conta);
                break;
            default:
                break;
        }
        return ResponseEntity.ok(conta);
    } else {
        return ResponseEntity.notFound().build();
    }
}
```

## Uso

1. Inicialize uma instância de `ContaService` com um `ContaRepository` injetado.
2. Chame os métodos `sacar`, `depositar` ou `consultarSaldo` para interagir com as contas bancárias.

## Exemplo

```java
// Inicialize o serviço e obtenha uma instância de ContaRepository injetada
ContaService contaService = new ContaService();

// Crie uma instância de Conta
Conta conta = new Conta();

// Realize um depósito de R$ 100,00 na conta
contaService.depositar(100.0f, conta);

// Consulte o saldo da conta
float saldo = contaService.consultarSaldo(conta);
```

## Anotações do Lombok

O [Lombok](https://projectlombok.org/) foi utilizado para ajudar a reduzir a verbosidade do código, automatizando a geração de métodos comuns, como getters, setters, construtores e outros. <br/>As seguintes anotações do Lombok foram usadas na classe `Conta` e seus propósitos:

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Conta {
    // Atributos da classe
}
```

### `@Data`

A anotação `@Data` é uma anotação abrangente que combina várias outras anotações do Lombok para simplificar a criação de classes Java com atributos. Ela automaticamente gera:

- Métodos `getter` para todos os atributos.
- Métodos `setter` para todos os atributos que não sejam `final`.
- Métodos `equals` e `hashCode` baseados em todos os atributos.
- Um método `toString` que imprime todos os atributos da classe.

### `@NoArgsConstructor`

A anotação `@NoArgsConstructor` gera um construtor padrão (sem argumentos) para a classe. Isso é útil quando você precisa criar instâncias da classe sem fornecer argumentos durante a inicialização.

### `@AllArgsConstructor`

A anotação `@AllArgsConstructor` gera um construtor que aceita todos os atributos da classe como argumentos. Isso simplifica a criação de instâncias da classe, permitindo que você inicialize todos os atributos de uma vez.

Com essas anotações, você não precisa escrever manualmente os getters, setters ou construtores, o Lombok faz isso automaticamente, tornando seu código mais limpo e legível.

# Spring Validation

O Spring Validation é uma técnica essencial para garantir a integridade e a validade dos dados em uma aplicação. Suas principais finalidades incluem:

1. **Validação de entrada de dados**: Garante que os dados fornecidos, como entradas de formulários da web ou solicitações de API, atendam aos critérios definidos.

2. **Integridade dos dados**: Certifica-se de que os dados armazenados ou processados estejam em conformidade com as regras de negócios, evitando inconsistências.

3. **Melhoria da experiência do usuário**: Fornece feedback imediato aos usuários sobre erros de validação, aprimorando sua experiência.

4. **Aumento da segurança**: Protege contra ataques, como injeção de SQL e XSS, ao validar a entrada de dados.

5. **Facilitação do desenvolvimento**: Fornecendo anotações e ferramentas que simplificam a implementação da validação em objetos de domínio e controladores.

O Spring Validation utiliza anotações, como `@NotNull`, `@NotEmpty`, `@Min`, `@Max` e `@Pattern`, e permite a criação de regras de validação personalizadas.

Em resumo, o Spring Validation é uma parte fundamental para garantir a qualidade dos dados, melhorar a segurança e a experiência do usuário.

## Neste exemplo, a classe `Conta` é definida com campos anotados usando as anotações de validação:
```
import javax.validation.constraints.*;
import javax.persistence.*;

@Entity
public class Conta {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank
    @Size(min = 2)
    private String titular;

    @Min(10000000000L)
    @Max(99999999999L)
    @Column(name = "cpf", unique = true)
    private long cpf;

    @Min(10000000)
    @Max(99999999)
    @Column(name = "numeroConta", unique = true)
    private int numeroConta;

    @Min(0)
    private float saldo;

    public Conta() {
    }

    public Conta(@NotBlank @Size(min = 2) String titular, @Min(10000000000L) @Max(99999999999L) long cpf,
            @Min(10000000) @Max(99999999) int numeroConta, @Min(0) float saldo) {
        this.titular = titular;
        this.cpf = cpf;
        this.numeroConta = numeroConta;
        this.saldo = saldo;
    }

    // Getters e setters omitidos para brevidade
}
```

## Resumo das anotações usadas:

- `@NotBlank` e `@Size(min = 2)` são usadas para validar a propriedade `titular`, garantindo que ela não esteja em branco e tenha pelo menos 2 caracteres.

- `@Min(10000000000L)` e `@Max(99999999999L)` são usadas para validar a propriedade `cpf`, garantindo que esteja dentro do intervalo válido de CPF.

- `@Min(10000000)` e `@Max(99999999)` são usadas para validar a propriedade `numeroConta`, garantindo que esteja dentro do intervalo válido de números de conta.

- `@Min(0)` é usado para validar a propriedade `saldo`, garantindo que seja um valor não negativo.