# Guia de Instalação e Execução

## Pré-requisitos

- Python 3.11+
- Docker (opcional, mas recomendado)
- Git

## Opção 1 — Executando com Docker (recomendado)

```bash
git clone https://github.com/gregory-hack/Trabalho-DevOps-Uninter.git
cd Trabalho-DevOps-Uninter
docker build -t codefactory-boas-vindas .
docker run codefactory-boas-vindas
```

O container encapsula todas as dependências do projeto, eliminando a necessidade 
de configurar um ambiente Python local — um dos problemas relatados pela 
CodeFactory Solutions no contexto do trabalho (novos colaboradores levavam muito 
tempo para configurar o ambiente).

## Opção 2 — Executando localmente, sem Docker

```bash
git clone https://github.com/gregory-hack/Trabalho-DevOps-Uninter.git
cd Trabalho-DevOps-Uninter
pip install -r requirements.txt
python app/app.py
```

## Rodando os testes automatizados

```bash
pip install -r requirements.txt
python -m pytest
```

Esses mesmos testes são executados automaticamente pelo pipeline de Integração 
Contínua (GitHub Actions) a cada "git push" nas branches do projeto.