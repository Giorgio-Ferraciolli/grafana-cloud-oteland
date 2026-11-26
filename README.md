# Grafana Cloud Labs — Sandbox de Observabilidade

Repositório de laboratórios, exemplos e testes práticos de **observabilidade com Grafana Cloud**, usado como ambiente de validação (sandbox) antes de levar configurações para produção.

Aqui concentro experimentos de instrumentação de aplicações, coleta de telemetria e integração com o ecossistema Grafana — sempre com foco em aprender, validar e documentar o que funciona.

## 🎯 Objetivo

Centralizar projetos de estudo e testes envolvendo:

- Instrumentação de aplicações com **OpenTelemetry**
- Coleta e roteamento de telemetria com **Grafana Alloy**
- Envio de traces, métricas e logs para o **Grafana Cloud**
- Integrações com diferentes stacks (Python, Java, Node.js, bancos relacionais)
- Ambientes locais reproduzíveis (Docker, venv, WSL/Linux)

Este repositório é o **par de sandbox** do meu ambiente de produção — tudo que é validado aqui pode ser promovido para os repositórios de produção usados com clientes.

## 🧪 Projetos

| Projeto | Stack | Descrição |
|---|---|---|
| `fastapi-test` | FastAPI + Python | Exemplo de API instrumentada com OpenTelemetry e Grafana Alloy para envio de traces ao Grafana Cloud |
| `app-fitness` | Python | Laboratório de aplicação com foco em observabilidade |
| `django-project` | Django + Python | Projeto Django com configuração de telemetria |
| `fast-api-sites` | FastAPI + Python | Variação de API para testes de instrumentação |
| `ferrari-sale` | Python | Laboratório de aplicação de vendas com observabilidade |
| `java-crud-grafana` | Java | CRUD com configuração de Grafana |
| `node-crud-api` | Node.js | API CRUD para testes de integração com o stack |
| `laboratorios_2apps` | Flask + Java + Postgres + Alloy | Laboratório multi-app com banco relacional e Alloy |
| `vw-seminovos` | Python | Projeto de aplicação com foco em observabilidade |
| `grafana-o11y` | Grafana Cloud | Exemplos e configurações gerais de observabilidade |

## 🛠️ Tecnologias

- **Grafana Cloud** (métricas, logs, traces)
- **Grafana Alloy** (coleta e roteamento de telemetria)
- **OpenTelemetry** (instrumentação)
- **FastAPI**, **Django**, **Flask** (Python)
- **Java**, **Node.js**
- **PostgreSQL**
- **Docker / docker-compose**
- **Linux / WSL**
- **Git / GitHub**

## 🚀 Como usar

Cada projeto possui seu próprio `README.md` e instruções específicas. De forma geral:

1. Clone o repositório:
   ```bash
   git clone https://github.com/Giorgio-Ferraciolli/grafana_cloud-mysandbox-lab.git
   cd grafana_cloud-mysandbox-lab
