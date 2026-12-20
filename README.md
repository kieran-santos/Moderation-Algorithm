# Moderation Algorithm

API de moderação de conteúdo de posts desenvolvida para o projeto de faculdade **Hiker**. O serviço recebe o conteúdo de um post, calcula uma pontuação com um modelo previamente treinado e a compara com um limiar configurável para indicar se o conteúdo deve ser sinalizado.

O treinamento do modelo é feito separadamente, com dependências próprias. A inferência em produção usa apenas NumPy, o que mantém a imagem de implantação leve (sem PyTorch).

## Sumário

- [Visão geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Pré-requisitos](#pré-requisitos)
- [Configuração](#configuração)
- [Executando a API localmente](#executando-a-api-localmente)
- [Treinamento do modelo](#treinamento-do-modelo)
- [Backfill](#backfill)
- [Implantação no Google Cloud](#implantação-no-google-cloud)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Autenticação](#autenticação)
- [Solução de problemas](#solução-de-problemas)
- [Contexto acadêmico](#contexto-acadêmico)

## Visão geral

O projeto é dividido em três partes:

1. **API de inferência:** serviço FastAPI consumido pela `hiker-api`, backend da plataforma Hiker. A requisição é autenticada por uma chave enviada no cabeçalho `X-API-Key`.
2. **Treinamento:** scripts que geram os artefatos do modelo, salvos em `artefatos`. O limiar de decisão obtido no treino (valor padrão de 0,9) é gravado junto com o modelo.
3. **Backfill:** script que se conecta ao banco de dados para processar posts já existentes.

## Tecnologias

- Python
- FastAPI e Uvicorn
- NumPy (inferência)
- python-dotenv
- Dependências de treinamento listadas em `requirements-treino.txt`
- Google Cloud (implantação)

## Estrutura do repositório

```
.
├── artefatos/                Artefatos do modelo treinado
├── dados/                    Dados de treinamento (incluindo reviews_dominio.csv)
├── src/                      Código-fonte da API, do treino e do backfill
├── .env.example              Modelo de variáveis para execução local
├── .gcloudignore             Arquivos ignorados na implantação no Google Cloud
├── .gitignore
├── app.yaml                  Configuração de implantação
├── env.example.yaml          Modelo de variáveis para a implantação na nuvem
├── requirements.txt          Dependências da API (imagem de produção)
├── requirements-treino.txt   Dependências do treinamento
└── README.md
```

## Pré-requisitos

- Python 3.10 ou superior
- pip
- Google Cloud SDK (`gcloud`), apenas para implantação

## Configuração

1. Clone o repositório:

   ```bash
   git clone https://github.com/kieran-santos/Moderation-Algorithm.git
   cd Moderation-Algorithm
   ```

2. Crie e ative um ambiente virtual:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Linux e macOS
   .venv\Scripts\activate           # Windows
   ```

3. Instale as dependências da API:

   ```bash
   pip install -r requirements.txt
   ```

4. Crie o arquivo `.env` a partir do modelo e preencha os valores:

   ```bash
   cp .env.example .env
   ```

## Executando a API localmente

Com o `.env` configurado, inicie o servidor com o Uvicorn, apontando para o módulo da aplicação FastAPI dentro de `src`:

```bash
uvicorn src.<modulo>:app --reload --port 8000
```

Substitua `<modulo>` pelo nome do arquivo que define o objeto `app`. Com o servidor ativo, a documentação interativa gerada pelo FastAPI fica disponível em `http://localhost:8000/docs`.

## Treinamento do modelo

Para treinar ou retreinar o modelo, instale as dependências adicionais:

```bash
pip install -r requirements-treino.txt
```

Em seguida, execute o script de treino que está em `src`. Ao final, os artefatos são gravados em `artefatos`, e é esse diretório que a API carrega na inicialização.

Por padrão, o treino inclui as frases de revisão de domínio presentes em `dados/reviews_dominio.csv`. Para desativá-las, defina no `.env`:

```env
USAR_DADOS_DOMINIO=0
```

## Backfill

O script `backfill.py`, em `src`, processa posts já armazenados. Ele é o único componente que acessa o banco de dados e exige a variável `DATABASE_URL`:

```env
DATABASE_URL=<string_de_conexao_com_o_banco>
```

Depois de definir a variável, execute o script a partir da raiz do projeto.

## Implantação no Google Cloud

A API é publicada no Google Cloud com a configuração de `app.yaml` e `.gcloudignore`. Na nuvem, as variáveis de ambiente não vêm do `.env`, e sim de um arquivo `env.yaml`, que não é versionado.

1. Crie o `env.yaml` a partir do modelo:

   ```bash
   cp env.example.yaml env.yaml
   ```

2. Preencha os valores de `API_KEY` e, se necessário, `LIMIAR`.

3. Execute a implantação:

   ```bash
   gcloud app deploy
   ```

O `.gcloudignore` impede o envio de arquivos desnecessários, como dados e dependências de treinamento. Os artefatos do modelo, porém, precisam estar presentes na implantação, pois a API os carrega ao iniciar.

## Variáveis de ambiente

| Variável | Obrigatória | Descrição |
| --- | --- | --- |
| `API_KEY` | Sim | Chave que a `hiker-api` envia no cabeçalho `X-API-Key` |
| `LIMIAR` | Não | Sobrescreve o limiar salvo no modelo, entre 0 e 1. Vazio usa o valor do treino (0,9) |
| `DATABASE_URL` | Apenas no backfill | String de conexão com o banco de dados |
| `USAR_DADOS_DOMINIO` | Apenas no treino | `1` inclui as frases de `dados/reviews_dominio.csv`, `0` desliga |

## Autenticação

Toda requisição à API deve incluir o cabeçalho `X-API-Key` com o mesmo valor definido em `API_KEY`. Requisições sem a chave ou com chave incorreta são rejeitadas. Nunca versione o `.env` nem o `env.yaml`.

## Solução de problemas

**Requisições rejeitadas.** Confirme que o cabeçalho `X-API-Key` está sendo enviado e que o valor é idêntico ao de `API_KEY`.

**Erro ao carregar o modelo.** Verifique se o diretório `artefatos` contém os arquivos gerados pelo treino e se não foi excluído pelo `.gcloudignore` na implantação.

**Limiar diferente do esperado.** Se `LIMIAR` estiver preenchido, ele tem prioridade sobre o valor salvo no modelo. Deixe a variável vazia para usar o do treino.

**Falha no backfill.** Confirme que `DATABASE_URL` está definida e que o banco aceita conexões a partir da sua máquina.

## Contexto acadêmico

Este projeto foi desenvolvido para fins acadêmicos, como parte do trabalho de faculdade Hiker.

## Autor

Kieran Santos Corrêa - [github.com/kieran-santos](https://github.com/kieran-santos)