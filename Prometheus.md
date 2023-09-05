### Arquivo de Configuração do Prometheus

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