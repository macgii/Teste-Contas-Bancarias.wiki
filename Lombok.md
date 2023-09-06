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