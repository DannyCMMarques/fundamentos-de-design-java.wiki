
# 📊 Observabilidade e Monitoramento no Spring Boot

## 1️⃣ Conceito Geral
**Observabilidade** e **monitoramento** são áreas complementares, mas não idênticas:

- **Monitoramento** → Ação de coletar, armazenar e analisar métricas, logs e traços para identificar problemas.
- **Observabilidade** → Capacidade do sistema de expor informações suficientes para entender seu comportamento interno a partir de dados externos.

Em resumo: **monitoramento diz que algo está errado; observabilidade ajuda a descobrir o porquê**.

---

## 2️⃣ Pilares da Observabilidade

### 📜 Logs
- Registro detalhado de eventos e mensagens da aplicação.
- **Boas práticas:**
  - Usar formato estruturado (ex.: JSON).
  - Incluir *Correlation ID* para rastrear requisições.
  - Configurar níveis de log (`INFO`, `WARN`, `ERROR`, `DEBUG`).
- **Ferramentas comuns no Spring Boot:**
  - Logback (default)
  - SLF4J
  - Integração com ELK Stack (Elasticsearch, Logstash, Kibana).

---

### 📈 Métricas
- Dados quantitativos que mostram a saúde e performance do sistema.
- **Exemplos:**
  - Latência de requisições
  - Taxa de erros
  - Uso de CPU e memória
  - Métricas da JVM (GC, threads)
- **Spring Boot + Micrometer:**
  - `/actuator/metrics` expõe métricas.
  - Integração com Prometheus, Datadog, New Relic.

---

### 🔍 Tracing Distribuído
- Rastreamento ponta a ponta de requisições em sistemas distribuídos.
- Permite entender como cada serviço participa do fluxo.
- **Spring Boot integra com:**
  - Micrometer Tracing
  - OpenTelemetry
  - Jaeger / Zipkin

---

### ❤️ Health Checks
- **Liveness Probe** → Verifica se o app está vivo.
- **Readiness Probe** → Verifica se o app está pronto para receber tráfego.
- **Spring Boot Actuator:**
  - `/actuator/health` — endpoint de saúde da aplicação.

---

### 🛠 Perfis e Diagnósticos
- **JMX** → Monitoramento e gerenciamento da JVM.
- **Java Flight Recorder (JFR)** → Análise de performance.
- Heap dump / Thread dump para debugging.

---

### 🚨 Alertas e Visualização
- Ferramentas de alerta: Alertmanager, Grafana Alerts.
- Dashboards: Grafana, Kibana, Jaeger.

---

## 3️⃣ Diferença entre Observabilidade e Monitoramento

| Aspecto               | Observabilidade                              | Monitoramento                       |
|-----------------------|----------------------------------------------|--------------------------------------|
| **Objetivo**          | Entender o sistema                          | Detectar problemas                   |
| **Proatividade**      | Permite investigação aprofundada            | Reage a eventos                      |
| **Base**              | Logs, métricas e traços                      | Métricas e alertas                    |
| **Complexidade**      | Mais abrangente                              | Mais direto                           |

---

## 4️⃣ Boas Práticas no Spring Boot
1. **Habilitar Spring Boot Actuator** para expor endpoints de métricas, logs e saúde.
2. **Integrar Micrometer** para métricas customizadas.
3. **Configurar logs estruturados** com Logback e MDC para correlação.
4. **Implementar tracing distribuído** em ambientes com microsserviços.
5. **Automatizar alertas** com thresholds críticos.
6. **Usar dashboards visuais** para acompanhar a saúde do sistema.

---

## 5️⃣ Ferramentas Recomendadas
- **Coleta de métricas:** Micrometer, Prometheus.
- **Visualização:** Grafana, Kibana.
- **Tracing:** Jaeger, Zipkin, OpenTelemetry.
- **Logs:** ELK Stack, Loki.

---

## 📌 Conclusão
- **Monitoramento** é o que te alerta sobre um problema.
- **Observabilidade** é o que te ajuda a entender e corrigir o problema.
- No Spring Boot, a combinação de Actuator, Micrometer e ferramentas externas cria um ecossistema robusto para manter a saúde da aplicação sob controle.
