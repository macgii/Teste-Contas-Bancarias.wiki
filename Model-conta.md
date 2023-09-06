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