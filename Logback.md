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