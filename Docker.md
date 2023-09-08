# Dockerfile para Construir e Executar um Aplicativo Java com Maven e Alpine Linux

Este Dockerfile é usado para construir e executar um aplicativo Java usando Maven e Alpine Linux como base. Ele é dividido em duas fases: construção e execução.

## Fase de Construção

```Dockerfile
# Define a imagem base para a fase de construção usando o Maven e o JDK 17
FROM maven:3.9.2-eclipse-temurin-17-alpine AS build

# Define o diretório de trabalho dentro do contêiner
WORKDIR /app

# Copia o arquivo pom.xml para o diretório de trabalho
COPY pom.xml .

# Copia o diretório 'src' (código-fonte do aplicativo) para o diretório de trabalho
COPY src ./src

# Executa o comando Maven para compilar e empacotar o aplicativo, pulando os testes
RUN mvn package -DskipTests
```

Nesta fase, usamos uma imagem Maven com o JDK 17 no Alpine Linux como base. O código-fonte do aplicativo é copiado para o contêiner e o Maven é usado para compilar e empacotar o aplicativo. Os testes são pulados nesta fase.

## Fase de Execução

```Dockerfile
# Define uma nova imagem base para a fase de execução usando o OpenJDK 17 e Alpine Linux
FROM openjdk:17-jdk-alpine

# Define o diretório de trabalho para a fase de execução
WORKDIR /app

# Copia o arquivo JAR construído a partir da fase de construção
COPY --from=build /app/target/banco-*.jar banco-*.jar

# Expõe a porta 8080, que pode ser usada para acessar o aplicativo
EXPOSE 8080

# Define o comando a ser executado quando o contêiner for iniciado
CMD ["java", "-jar", "-Dspring.profiles.active=prod", "banco-*.jar"]
```

Nesta fase, usamos uma imagem OpenJDK 17 no Alpine Linux como base. O arquivo JAR construído na fase anterior é copiado para o contêiner. A porta 8080 é exposta para acessar o aplicativo e, finalmente, o comando `java -jar` é usado para iniciar o aplicativo Java com o perfil de ativação `prod`.

Este Dockerfile permite construir um contêiner que pode ser usado para executar o aplicativo Java.


# Documentação do Arquivo Docker Compose
O arquivo Docker Compose é usado para orquestrar vários contêineres em um ambiente Docker. O exemplo a seguir demonstra um cenário em que vários serviços são implantados, incluindo Prometheus, Grafana, MySQL e uma aplicação personalizada.

```yaml
version: '3.8'

networks:
  aw-networks:
    driver: bridge

volumes:
  prometheus_data:
  grafana_data:

services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml 
      - prometheus_data:/prometheus
    networks:
      - aw-networks
    ports:
      - 9090:9090
      
  grafana:
    image: grafana/grafana:latest
    networks:
      - aw-networks
    ports:
      - 3000:3000
      
  mysql:
    image: mysql:8.1.0
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=root
    ports:
      - 3306:3306
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 30s
      timeout: 10s
      retries: 5
    volumes:
      - ./data:/var/lib/mysql

  app:
    image: api-contas-bancarias
    restart: always
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - 8080:8080
    depends_on:
      - mysql
    environment:
      - SPRING_PROFILES_ACTIVE=prod
```

## Versão do Docker Compose

```yaml
version: '3.8'
```

Este arquivo Docker Compose utiliza a versão 3.8 da especificação do Docker Compose.

## Definição de Redes

```yaml
networks:
  aw-networks:
    driver: bridge
```

Define uma rede chamada `aw-networks` com o driver de rede "bridge". Essa rede será usada para conectar os contêineres e permitir a comunicação entre eles.

## Definição de Volumes

```yaml
volumes:
  prometheus_data:
  grafana_data:
```

Define dois volumes Docker: `prometheus_data` e `grafana_data`. Esses volumes podem ser usados para persistir dados entre as reinicializações dos contêineres.

## Serviços Docker

A seguir, são descritos os serviços Docker que serão criados neste ambiente.

### Prometheus

```yaml
prometheus:
  image: prom/prometheus:latest
  volumes:
    - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml 
    - prometheus_data:/prometheus
  networks:
    - aw-networks
  ports:
    - 9090:9090
```

- Utiliza a imagem Docker oficial do Prometheus.
- Mapeia o arquivo de configuração `prometheus.yml` do host para o diretório `/etc/prometheus/` no contêiner.
- Utiliza o volume `prometheus_data` para armazenar dados persistentes, permitindo que as métricas do Prometheus sejam mantidas entre reinicializações.
- Faz parte da rede `aw-networks`, permitindo a comunicação com outros contêineres na mesma rede.
- Expõe a porta 9090 do contêiner para a porta 9090 do host, permitindo o acesso à interface do Prometheus.

### Grafana

```yaml
grafana:
  image: grafana/grafana:latest
  networks:
    - aw-networks
  ports:
    - 3000:3000
```

- Utiliza a imagem Docker oficial do Grafana.
- Faz parte da rede `aw-networks`, permitindo a comunicação com outros contêineres na mesma rede.
- Expõe a porta 3000 do contêiner para a porta 3000 do host, permitindo o acesso à interface do Grafana.

### MySQL

```yaml
mysql:
  image: mysql:8.1.0
  restart: always
  environment:
    - MYSQL_ROOT_PASSWORD=root
  ports:
    - 3306:3306
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
    interval: 30s
    timeout: 10s
    retries: 5
  volumes:
    - ./data:/var/lib/mysql
```

- Utiliza a imagem Docker oficial do MySQL na versão 8.1.0.
- Define uma senha de root para o servidor MySQL.
- Mapeia a porta 3306 do contêiner para a porta 3306 do host, permitindo a comunicação com o MySQL.
- Configura um teste de saúde (healthcheck) para verificar a disponibilidade do serviço MySQL.
- Utiliza o volume `./data` para persistência de dados do MySQL.

### Aplicação Personalizada

```yaml
app:
  image: api-contas-bancarias
  restart: always
  build:
    context: .
    dockerfile: Dockerfile
  ports:
    - 8080:8080
  depends_on:
    - mysql
  environment:
    - SPRING_PROFILES_ACTIVE=prod
```

- Utiliza uma imagem personalizada denominada `api-contas-bancarias` para executar a aplicação.
- Define a política de reinicialização como "always", garantindo que o contêiner seja reiniciado em caso de falha.
- Especifica o contexto e o Dockerfile para construir a imagem personalizada.
- Mapeia a porta 8080 do contêiner para a porta 8080 do host, permitindo o acesso à aplicação.
- Dependente do serviço MySQL, garantindo que o banco de dados esteja pronto antes que a aplicação seja iniciada.
- Define a variável de ambiente `SPRING_PROFILES_ACTIVE` com o valor "prod".

Este arquivo Docker Compose permite criar um ambiente de desenvolvimento ou produção com vários serviços integrados. Certifique-se de ter as imagens Docker apropriadas disponíveis para executar esses serviços e de que os volumes definidos existem no sistema de arquivos do host.

### **Dockerhub** - [https://hub.docker.com/u/macgii](https://hub.docker.com/u/macgii)
Dockerhub é um registro de contêineres que permite armazenar, compartilhar e gerenciar imagens de contêineres Docker.

![Dockerhub](https://github.com/macgii/assets/blob/main/dockerhub.png)