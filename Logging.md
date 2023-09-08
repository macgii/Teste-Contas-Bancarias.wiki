## Configuração do Logback

O Logback é uma estrutura de registro de código aberto para aplicativos Java que permite configurar como as mensagens de log são formatadas e para onde elas são direcionadas.Abaixo está a configuração do Logback em formato XML:

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>[%d{dd/MM/yyyy HH:mm:ss}] %highlight(%-5level) %cyan(%logger{0}) - %msg%n</pattern>
        </encoder>
    </appender>
    
    <root level="info">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```

### Detalhes da Configuração:

- `<appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">`: Define um appender chamado "CONSOLE" que envia as mensagens de log para a saída do console.

- `<encoder>`: Configura como as mensagens de log serão formatadas antes de serem exibidas no console.

  - `<pattern>`: Define o padrão de formatação das mensagens de log, que inclui:
    - `%d{dd/MM/yyyy HH:mm:ss}`: Data e hora no formato "dd/MM/yyyy HH:mm:ss".
    - `%highlight(%-5level)`: Nível de log com destaque.
    - `%cyan(%logger{0})`: Nome do logger com cor ciano.
    - `%msg`: A própria mensagem de log.
    - `%n`: Nova linha.

- `<root level="info">`: Configura o nível mínimo de log para o logger raiz como "info", o que significa que apenas mensagens de log com nível "info" ou superior serão registradas.

- `<appender-ref ref="CONSOLE" />`: Associa o appender "CONSOLE" ao logger raiz, ou seja, todas as mensagens de log com nível "info" ou superior serão enviadas para o console.

Esta configuração fornece uma formatação clara e destacada das mensagens de log, tornando mais fácil a leitura e identificação de informações importantes no registro do aplicativo.

# SLF4J 

SLF4J (Simple Logging Facade for Java) é um framework de registro (logging) que fornece uma API simples e flexível para lidar com mensagens de log em aplicações.<br/>
Neste exemplo, mostraremos como usar o SLF4J em um serviço de contas bancárias (`ContaService`) para registrar informações relevantes ao realizar operações bancárias, como saques, depósitos e consultas de saldo.

## Como usar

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