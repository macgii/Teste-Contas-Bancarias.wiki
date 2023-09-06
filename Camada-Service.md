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