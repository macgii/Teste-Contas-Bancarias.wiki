# SwaggerConfig
### **Swagger** - [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
![Swagger](https://github.com/macgii/assets/blob/main/swagger.png)
Swagger é uma ferramenta que permite criar, documentar e testar APIs REST de forma interativa.

Esta configuração foi usada para gerar a documentação do Swagger para a API de Contas Bancárias.

## Configuração do Swagger

```java
@Configuration
public class SwaggerConfig {

    @Bean
    public OpenAPI springContasBancariasOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                    .title("API de Contas Bancárias")
                    .description("API de gerenciamento de contas bancárias que permite criar, buscar, atualizar e deletar contas")
                    .version("v1.0.0"));
    }
}
```

### Método `springContasBancáriasOpenAPI()`

Este método cria e configura um objeto `OpenAPI` que descreve a API de Contas Bancárias. Ele inclui as seguintes informações:

- **Título:** "API de Contas Bancárias"
- **Descrição:** "API de gerenciamento de contas bancárias que permite criar, buscar, atualizar e deletar contas"
- **Versão:** "v1.0.0"

