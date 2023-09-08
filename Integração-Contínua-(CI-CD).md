## Configuração do Pipeline de Integração Contínua (CI/CD)

![CI](https://github.com/macgii/assets/blob/main/ci.png)

Este código YAML define um pipeline de CI/CD com várias etapas para automação de compilação, testes, análise de código e implantação. Cada etapa do pipeline é definida como um "job" e é executada em um ambiente Ubuntu.

### Job "build" (Compilação)

- **Nome**: Build with Java
- **Execução em**: ubuntu-latest
- **Serviço**: Configura um serviço MySQL para o banco de dados.
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Configura o ambiente Java JDK 17.
  3. Usa cache para pacotes Maven para acelerar as compilações subsequentes.
  4. Compila o projeto com o Maven.

### Job "test" (Testes de Unidade)

- **Nome**: Unit Tests
- **Execução em**: ubuntu-latest
- **Depende de**: Job "build"
- **Serviço**: Configura um serviço MySQL para o banco de dados.
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Configura o ambiente Java JDK 17.
  3. Executa testes de unidade com o Maven.

### Job "coverage" (Testes de Cobertura)

- **Nome**: Coverage Tests
- **Execução em**: ubuntu-latest
- **Depende de**: Job "test"
- **Serviço**: Configura um serviço MySQL para o banco de dados.
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Configura o ambiente Java JDK 17.
  3. Compila o projeto e executa testes de cobertura com JaCoCo.
  4. Extrai relatórios de cobertura.
  5. Verifica a cobertura de código.

### Job "analysis" (Análise de Qualidade de Código)

- **Nome**: Analysis Quality Gate
- **Execução em**: ubuntu-latest
- **Depende de**: Job "test"
- **Serviço**: Configura um serviço MySQL para o banco de dados.
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Configura o ambiente Java JDK 17.
  3. Usa cache para pacotes do SonarCloud.
  4. Realiza a análise de qualidade do código com o SonarCloud.
  5. Extrai informações do Quality Gate e métricas do SonarCloud.
  6. Verifica o status do Quality Gate e métricas.

### Job "docker_build" (Construção do Docker)

- **Nome**: Run and Build with Docker
- **Execução em**: ubuntu-latest
- **Depende de**: Job "test"
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Lista arquivos e diretórios.
  3. Executa a construção de contêineres Docker usando `docker-compose`.
  4. Lista contêineres em execução e todas as imagens Docker.

### Job "deploy" (Implantação no Docker Hub)

- **Nome**: Deploy Dockerhub
- **Execução em**: ubuntu-latest
- **Depende de**: Jobs "analysis", "coverage" e "docker_build"
- **Condição**: Executa apenas quando ocorre um push na branch "main".
- **Passos**:
  1. Verifica o código-fonte do repositório.
  2. Verifica a versão do projeto.
  3. Define variáveis de ambiente para a versão e o SHA do commit.
  4. Constrói imagens Docker.
  5. Lista todas as imagens Docker.
  6. Faz login no Docker Hub.
  7. Cria tags específicas e "latest" para as imagens Docker.
  8. Lista todas as imagens Docker.
  9. Envia as imagens para o Docker Hub.

Este pipeline de CI/CD é projetado para automatizar o processo de construção, teste, análise e implantação de um projeto, garantindo que as etapas sejam executadas de forma sequencial e controlada. Ele é configurado para ser acionado automaticamente quando ocorrem pushs na branch "main" e fornece informações detalhadas sobre o status, a qualidade do código e as métricas.