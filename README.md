# Novo F1

[![CI](https://github.com/FranciscoAssislsj/novo_f1/actions/workflows/ci.yml/badge.svg)](https://github.com/FranciscoAssislsj/novo_f1/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-mkdocs-blue)](https://franciscoassislsj.github.io/novo_f1/)
![Python](https://img.shields.io/badge/python-3.14-blue)
![Streamlit](https://img.shields.io/badge/streamlit-1.66+-FF4B4B)

Dashboard em **Streamlit** para explorar dados históricos de Fórmula 1
(temporadas de 2023 em diante) da [OpenF1 API](https://openf1.org). Cada sessão
é baixada da API uma única vez e guardada em **cache local em Parquet**, então
as próximas consultas são instantâneas e funcionam sem rede.

📖 **Documentação completa:** <https://franciscoassislsj.github.io/novo_f1/>

## O que o dashboard mostra

| Página | Conteúdo |
|---|---|
| **Calendário** | Linha do tempo da temporada, sprints, cancelamentos e sessões de cada GP |
| **Resultados** | Classificação (Q1–Q3), grid x chegada e campeonato de pilotos e equipes |
| **Voltas** | Tempo por volta, melhores setores e ritmo por stint |
| **Estratégia** | Gantt de pneus, pit stops, posição por volta, gap para o líder e ultrapassagens |
| **Telemetria** | Velocidade, acelerador, freio, marcha e traçado de até 2 pilotos, além de clima e direção de prova |

A barra lateral (temporada → Grande Prêmio → sessão → pilotos) é a mesma em
todas as páginas. Por padrão, ela abre no GP mais recente, na corrida, com os
três primeiros colocados.

## Como rodar

Pré-requisitos: [pyenv](https://github.com/pyenv/pyenv) (ou Python 3.14) e
[Poetry](https://python-poetry.org) 2.x.

```bash
git clone https://github.com/FranciscoAssislsj/novo_f1.git
cd novo_f1

pyenv install 3.14.2                     # versão de .python-version
poetry env use "$(pyenv which python)"   # cria .venv/ no projeto
poetry install

poetry run python -m novo_f1.main dashboard
```

O dashboard abre em <http://localhost:8501> e busca na API o que ainda não
estiver em cache.

## CLI

```bash
# Sobe o dashboard
poetry run python -m novo_f1.main dashboard

# Pré-carrega o cache de uma temporada inteira (opcional)
poetry run python -m novo_f1.main sync --year 2024

# ...ou de uma única sessão
poetry run python -m novo_f1.main sync --year 2024 --session-key 9590
```

O `sync` baixa calendário, pilotos, resultados, voltas, stints, pit stops,
posições e grid de largada. A telemetria (`car_data` e `location`) não entra no
`sync`: o dashboard a busca sob demanda, uma volta por vez.

## Cache local

```text
data/raw/<endpoint>/year=<ano>/session_key=<k>.parquet
data/raw/<meetings|sessions>/year=<ano>/all.parquet
data/raw/<car_data|location>/year=<ano>/session_key=<k>_driver=<d>_lap=<n>.parquet
```

- Dados históricos não mudam: se o arquivo existe, a API não é chamada.
- O calendário do ano corrente expira após `CALENDAR_TTL_HOURS` (24h).
- Respostas vazias não são gravadas, para serem buscadas de novo mais tarde.
- Para limpar o cache, apague a pasta `data/` ou só o arquivo desejado.

## Configuração

Tudo é configurado por variáveis de ambiente (veja [.env.example](.env.example))
e nenhuma é obrigatória: o histórico da OpenF1 não exige token.

| Variável | Padrão | Descrição |
|---|---|---|
| `OPENF1_BASE_URL` | `https://api.openf1.org/v1` | URL base da API |
| `OPENF1_API_TOKEN` | *(vazio)* | Token opcional (só para dados ao vivo) |
| `DATA_DIR` | `data` | Diretório raiz do cache |
| `REQUEST_TIMEOUT` | `30` | Timeout por requisição (s) |
| `MAX_RETRIES` | `3` | Novas tentativas em 429, 5xx e erros de rede |
| `MIN_REQUEST_INTERVAL` | `0.35` | Intervalo mínimo entre requisições (s) |
| `BACKOFF_FACTOR` | `1.0` | Base do backoff exponencial (s) |
| `CALENDAR_TTL_HOURS` | `24` | Validade do calendário do ano corrente (h) |

## Arquitetura

```mermaid
flowchart LR
    API[(OpenF1 API)] --> C[ingestion<br/>retry, backoff, throttle]
    C --> R[services.repository<br/>cache-or-fetch]
    R <--> P[(storage<br/>Parquet)]
    R --> T[transformation<br/>funções puras pandas]
    T --> UI[dashboard<br/>Streamlit + Plotly]
```

```text
src/novo_f1/
├── config/          # Settings lidas do ambiente
├── ingestion/       # Cliente HTTP e funções por endpoint da OpenF1
├── storage/         # Leitura e escrita do cache em Parquet
├── services/        # Repositório (cache-or-fetch) e sync de temporada
├── transformation/  # Regras de negócio: DataFrame → DataFrame, sem I/O
├── dashboard/       # App Streamlit, gráficos Plotly e páginas (views/)
└── main.py          # CLI: sync e dashboard
```

As transformações são funções puras e testadas sem rede, disco ou Streamlit.
Os detalhes e as decisões de projeto estão em
[docs/architecture.md](docs/architecture.md).

## Desenvolvimento

```bash
poetry run ruff format . && poetry run ruff check . --fix   # formatação e lint
poetry run pytest                                           # testes (cobertura mínima de 50%, sem rede)
poetry check --lock                                         # valida o poetry.lock
poetry run pre-commit install                               # hooks de pre-commit

poetry install --with docs && poetry run mkdocs serve       # documentação local
```

O CI (GitHub Actions) roda lint, formatação e testes em cada pull request. Em
pushes na `main`, ele também publica a documentação no GitHub Pages. Os padrões
de código do projeto estão em `.claude/SKILL.md`.

## Aviso

A OpenF1 é uma API open source e **não oficial**, sem vínculo com as empresas da
Fórmula 1. Este projeto usa apenas os dados históricos, que são gratuitos.
