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