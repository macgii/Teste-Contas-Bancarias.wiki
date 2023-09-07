# Documentação SLF4J - Exemplo de Uso

## Resumo

SLF4J (Simple Logging Facade for Java) é um framework de registro (logging) que fornece uma API simples e flexível para lidar com mensagens de log em aplicações.
Neste exemplo, mostraremos como usar o SLF4J em um serviço de contas bancárias (`ContaService`) para registrar informações relevantes ao realizar operações bancárias, como saques, depósitos e consultas de saldo.

## Uso do SLF4J em Java

Para usar o SLF4J em um projeto Java, siga estas etapas:

1. Adicione as dependências necessárias ao seu arquivo de construção (por exemplo, Maven ou Gradle). Certifique-se de incluir a API do SLF4J e uma implementação de logging, como o Logback, junto com seu binding SLF4J correspondente.

2. Importe as classes necessárias do SLF4J no seu código Java:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
```

3. Crie uma instância de logger para a classe que deseja registrar mensagens. Recomenda-se que a instância de logger seja estática e final para otimizar o desempenho:

```java
private static final Logger logger = LoggerFactory.getLogger(ContaService.class);
```

4. Use o logger para registrar mensagens em diferentes níveis de log (por exemplo, INFO, ERROR, DEBUG) em seu código, como mostrado nos exemplos a seguir.

## Exemplo de Uso

Neste exemplo, o serviço `ContaService` realiza operações bancárias simples e usa o SLF4J para registrar informações relevantes.

```java
@Service
public class ContaService {

    private static final Logger logger = LoggerFactory.getLogger(ContaService.class);

    public void sacar(float valorSaque, Conta conta) {

        logger.info("ContaService: Iniciando método sacar() - valorSaque = {}, conta = {}", valorSaque, conta);

        if (conta.getSaldo() > valorSaque) {
            // ...
        }
    }
```

Neste código, o SLF4J é usado para registrar mensagens informativas no início de cada método. As mensagens incluem informações sobre os parâmetros passados e o contexto da execução. Essas mensagens de log podem ser extremamente úteis para depurar e rastrear o comportamento do serviço `ContaService` durante a execução.

Lembre-se de configurar adequadamente a implementação de registro desejada (por exemplo, Logback) e seu binding SLF4J correspondente para direcionar as mensagens de log para o destino desejado, como um arquivo de log ou console.