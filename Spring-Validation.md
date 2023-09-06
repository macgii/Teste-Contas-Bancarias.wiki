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