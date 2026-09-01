# Fluxo de Branches e Commits

## Estratégia de branches

O projeto segue um fluxo de 3 branches:

- **`main`** — versão estável do projeto.
- **`desenvolvimento`** — branch de integração das novas funcionalidades antes de irem para `main`.
- **`features`** — branch onde novas funcionalidades são desenvolvidas isoladamente.

Fluxo de trabalho: `features` → `desenvolvimento` → `main`

## Convenção de mensagens de commit

As mensagens de commit seguem um padrão descritivo, indicando o tipo de alteração:

- `feat:` — nova funcionalidade (ex: `feat: adiciona função de despedida`)
- `fix:` — correção de bug ou erro de teste
- `docs:` — alterações em documentação (README, Wiki)
- `merge:` — commits de finalização de merge entre branches
- `chore:` — tarefas de manutenção e configuração (ajustes no `.gitignore`, dependências)
- `test:` — criação ou ajuste de testes automatizados (`test: corrige teste de geração de html`)

## Resolução de conflitos

Durante a integração entre as branches `main` e `desenvolvimento`, foi necessário 
resolver um conflito real no arquivo `README.md`, documentado no relatório da 
disciplina como evidência do critério de Versionamento.