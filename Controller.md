# Camada Controller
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
```