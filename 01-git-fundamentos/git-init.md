# Git Init

## 1. O que é?

O `git init` é o comando utilizado para inicializar um repositório Git em um diretório.

Ao executá-lo, o Git cria uma estrutura interna chamada `.git`, responsável por armazenar os metadados e o histórico de versionamento do projeto.

## 2. Para que serve?

Serve para transformar uma pasta comum em um repositório que poderá utilizar os recursos de controle de versão do Git.

## 3. Sintaxe

```bash
git init
```

## 4. Como funciona?

Ao executar o comando dentro de uma pasta, o Git cria o diretório oculto `.git`.

Esse diretório armazena as informações necessárias para controlar as versões do projeto.

## 5. Exemplo prático

```bash
mkdir meu-projeto
cd meu-projeto
git init
```

## 6. Resultado esperado

O terminal apresenta uma mensagem semelhante a:

```text
Initialized empty Git repository in caminho/do/projeto/.git/
```

Isso significa que o repositório foi inicializado com sucesso.

## 7. Quando utilizar?

- Ao iniciar um projeto do zero.
- Ao transformar uma pasta existente em um repositório Git.
- Ao começar a controlar as versões de um projeto local.

## 8. Cuidados importantes

- Execute o comando dentro da pasta que deseja versionar.
- O comando não envia arquivos para o GitHub.
- Inicializar um repositório não cria automaticamente um commit.
- O diretório `.git` contém informações essenciais do histórico e da configuração do repositório. Não o exclua sem entender as consequências.

## 9. Resumo

`git init` = inicializa um repositório Git local.