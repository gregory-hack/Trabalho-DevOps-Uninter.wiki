# Arquitetura do Projeto

## Estrutura de pastas

```
codefactory-devops/
├── .github/workflows/   # Pipeline de Integração Contínua (GitHub Actions)
├── app/                  # Código-fonte do script
│   └── app.py
├── tests/                # Testes automatizados (pytest)
│   └── test_app.py
├── Dockerfile             # Imagem da aplicação
├── requirements.txt       # Dependências do projeto
├── README.md
└── LICENSE
```

## Principais funções (`app/app.py`)

| Função | Responsabilidade |
|---|---|
| `boas_vindas()` | Gera o texto de boas-vindas ao colaborador |
| `despedida()` | Gera o texto de despedida ao colaborador |
| `gerar_css()` | Gera o arquivo `style.css` usado pelas páginas |
| `gerar_html_boas_vindas()` | Monta e salva `index.html` |
| `gerar_html_despedida()` | Monta e salva `despedida.html` |

## Fluxo de execução

1. O script é executado (localmente ou via container Docker).
2. As funções de texto (`boas_vindas`, `despedida`) geram o conteúdo.
3. `gerar_css()` cria o arquivo de estilo compartilhado.
4. As funções de HTML geram `index.html` e `despedida.html`, já vinculados ao `style.css`.
5. Os testes em `tests/test_app.py` validam esse comportamento a cada execução do pipeline de CI.
