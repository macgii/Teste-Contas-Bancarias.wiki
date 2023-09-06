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