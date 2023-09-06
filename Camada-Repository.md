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