# Micrometer, Prometheus e Grafana

 são três ferramentas populares frequentemente utilizadas em conjunto para monitorização e observabilidade em aplicações de software. Cada uma delas desempenha papéis distintos na pilha de monitorização:

1. **Micrometer**:
   - *Papel*: O Micrometer é uma biblioteca Java que fornece uma API simples e neutra em relação a fornecedores para instrumentar o código da aplicação e recolher métricas.
   - *Utilização*: Os desenvolvedores utilizam o Micrometer para instrumentar o seu código, permitindo-lhes recolher várias métricas, como tempos de resposta, taxas de erro e métricas específicas da aplicação.
   - *Benefícios*: O Micrometer fornece uma API consistente para a instrumentação de código, facilitando a transição entre diferentes sistemas de monitorização sem a necessidade de reescrever o código de instrumentação.

2. **Prometheus**:
   - *Papel*: O Prometheus é uma ferramenta de monitorização e alerta de código aberto projetada para fiabilidade e escalabilidade. É um banco de dados de séries temporais e um sistema de monitorização de busca ativa.
   - *Utilização*: O Prometheus recolhe dados métricos de aplicações instrumentadas e armazena-os na sua base de dados de séries temporais. Também suporta consultas e alertas baseados nestas métricas.
   - *Benefícios*: O Prometheus é adequado para ambientes dinâmicos e pode escalar para lidar com um grande número de métricas. Possui uma linguagem de consulta poderosa (PromQL) para análise e visualização de métricas.

3. **Grafana**:
   - *Papel*: O Grafana é uma plataforma de código aberto para monitorização e observabilidade. Ele fornece uma interface gráfica para criar painéis, consultar fontes de dados (incluindo o Prometheus) e visualizar métricas.
   - *Utilização*: O Grafana conecta-se a fontes de dados como o Prometheus, permitindo aos utilizadores criar painéis personalizáveis com visualizações como gráficos, tabelas e gráficos. É uma escolha popular para criar painéis de monitorização interativos e amigáveis para o utilizador.
   - *Benefícios*: A flexibilidade do Grafana e a ampla gama de plugins tornam-no uma ferramenta valiosa para criar painéis de monitorização em tempo real e alertas. Permite aos utilizadores criar alertas personalizados e configurar notificações com base em limiares métricos.

O fluxo de trabalho típico envolve o uso do Micrometer para instrumentar o código da aplicação, recolher métricas e, em seguida, configurar o Prometheus para recolher e armazenar essas métricas. O Grafana é utilizado para criar painéis que visualizam os dados recolhidos pelo Prometheus. Essa combinação fornece uma solução abrangente para a monitorização e observabilidade em uma pilha de software.

Em resumo, o Micrometer é utilizado para instrumentar o código, o Prometheus para recolher e armazenar métricas e o Grafana para criar visualizações e painéis. Essa combinação é poderosa para monitorizar o desempenho e a saúde de aplicações e sistemas.

# Arquivo de Configuração do Prometheus

Este arquivo de configuração YAML é usado para definir as configurações de métricas no Prometheus, um sistema de monitoramento e alerta. O arquivo está estruturado da seguinte forma:

```yaml
global:
  scrape_interval: 15s
```

- `global`: Esta seção contém configurações globais que afetam todas as configurações de raspagem no arquivo.

- `scrape_interval`: Define o intervalo de tempo entre as raspagens globais. Neste caso, está configurado para 15 segundos, o que significa que o Prometheus coletará métricas dos alvos a cada 15 segundos.

### Configurações de Raspagem

```yaml
scrape_configs:
  - job_name: "contas"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["host.docker.internal:8080"]
        labels:
          application: "contas"
          job: "contas"
```

- `scrape_configs`: Esta seção contém a lista de configurações de raspagem para diferentes "jobs" (tarefas de raspagem).

- `- job_name: "contas"`: Define um nome para a tarefa de raspagem, neste caso, chamada "contas". Esse nome é usado para identificar essa configuração de raspagem.

- `metrics_path: "/actuator/prometheus"`: Especifica o caminho onde o Prometheus deve procurar as métricas. As métricas da aplicação estão disponíveis em "/actuator/prometheus".

- `static_configs`: Define alvos de raspagem que não mudam dinamicamente.

  - `- targets: ["host.docker.internal:8080"]`: Especifica o endereço e a porta do alvo de raspagem. Neste caso, o Prometheus irá coletar métricas da aplicação que está sendo executada em "host.docker.internal" na porta 8080.

  - `labels`: Define rótulos (labels) para o alvo de raspagem.

    - `application: "contas"`: Define o rótulo "application" como "contas" para identificar a aplicação monitorada.

    - `job: "contas"`: Define o rótulo "job" como "contas" para identificar a tarefa de raspagem relacionada a essa aplicação.

Este arquivo de configuração permite ao Prometheus coletar métricas da aplicação "contas" hospedada em "host.docker.internal" na porta 8080 e aplicar rótulos para identificação e organização das métricas.