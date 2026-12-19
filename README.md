# AI Engineering

Projeto de estudos para aprender os primeiros passos com a API da OpenAI usando Python e Jupyter Notebook.

O notebook [`FirstProject/first.ipynb`](./FirstProject/first.ipynb) demonstra um fluxo simples:

1. Carregar a chave da API do arquivo `.env`.
2. Criar uma mensagem no formato esperado pela API.
3. Enviar a mensagem para um modelo da OpenAI.
4. Exibir a resposta gerada.

## Notebooks e projetos existentes

| Projeto | O que faz |
| --- | --- |
| [`FirstProject/first.ipynb`](./FirstProject/first.ipynb) | Introduz o uso da API da OpenAI: carrega a chave do arquivo `.env`, cria uma mensagem, envia-a ao modelo e exibe a resposta. |
| [`Computer Diagnostics/pc-diag.ipynb`](./Computer%20Diagnostics/pc-diag.ipynb) | Coleta informações da RAM, CPU, GPU, placa-mãe e armazenamento do Windows. Em seguida, usa uma conversa com IA para entender o problema, diagnosticar possíveis causas e recomendar soluções sem incentivar gastos desnecessários. |

## Requisitos

- Python 3.12 ou superior
- [uv](https://docs.astral.sh/uv/) para gerenciar o ambiente e as dependências
- VS Code com as extensões **Python** e **Jupyter**
- Uma chave de API da OpenAI

## Configuração do projeto

Na raiz do projeto, instale as dependências e crie o ambiente virtual:

```bash
uv sync
```

O comando cria o ambiente `.venv` e instala as dependências definidas no arquivo `pyproject.toml`.

## Configurando a chave da API

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
OPENAI_API_KEY=sua_chave_da_api
```

Substitua `sua_chave_da_api` pela sua chave real.

> **Atenção:** o arquivo `.env` está listado no `.gitignore` e não deve ser enviado para o GitHub. Nunca compartilhe sua chave da API.

## Executando o notebook

1. Abra a pasta do projeto no VS Code.
2. Abra o arquivo `FirstProject/first.ipynb`.
3. Selecione o kernel `.venv` criado pelo `uv`.
4. Execute as células na ordem apresentada.

Caso o kernel `.venv` não apareça, selecione **Python: Select Interpreter** no VS Code e escolha o interpretador dentro da pasta `.venv`.

## Estrutura do projeto

```text
AI-Engineering/
├── FirstProject/
│   └── first.ipynb       # Notebook com o primeiro exemplo da API
├── Computer Diagnostics/
│   └── pc-diag.ipynb     # Diagnóstico de computador com IA
├── src/
│   └── ai_engineering/
│       └── __init__.py
├── .env                  # Chave da API (não versionado)
├── pyproject.toml        # Dependências e configuração do projeto
└── uv.lock               # Versões bloqueadas das dependências
```

## Dependências principais

- `openai`: cliente oficial para acessar a API da OpenAI.
- `dotenv`: leitura das variáveis do arquivo `.env`.

## Próximos passos

A partir do notebook atual, você pode experimentar:

- Alterar a mensagem enviada ao modelo.
- Testar outros modelos disponíveis na sua conta.
- Incluir mensagens anteriores para criar uma conversa com contexto.
- Adicionar tratamento de erros para falhas de autenticação ou conexão.
