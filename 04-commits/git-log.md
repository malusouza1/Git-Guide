# Git Log

## 1. O que é?

O `git log` é o comando utilizado para visualizar o histórico de commits de um repositório Git.

Ele apresenta informações sobre os registros realizados ao longo do desenvolvimento do projeto.

## 2. Para que serve?

Permite consultar o histórico de alterações, identificar quem realizou cada commit, verificar quando ele foi criado e entender quais mudanças foram registradas.

## 3. Sintaxe

Consultar o histórico completo:

```bash
git log
```

Consultar o histórico resumido:

```bash
git log --oneline
```

## 4. Como funciona?

Ao executar `git log`, o Git apresenta os commits registrados no repositório, geralmente começando pelo mais recente.

Entre as principais informações exibidas estão:

- **Commit Hash:** identificador único do commit.
- **Author:** pessoa responsável pelo registro.
- **Date:** data e horário em que o commit foi criado.
- **Commit Message:** mensagem que descreve as alterações realizadas.

## 5. Exemplos práticos

Visualizar o histórico completo:

```bash
git log
```

Visualizar os commits em formato resumido:

```bash
git log --oneline
```

Visualizar os últimos três commits:

```bash
git log -3
```

Visualizar o histórico de uma branch específica:

```bash
git log nome-da-branch
```

## 6. Entendendo o resultado

Um exemplo simplificado:

```text
commit a1b2c3d4e5f6
Author: Matheus
Date: Sun Nov 22 2026

    Adiciona documentação do Git Commit
```

- `commit`: identifica o registro realizado.
- `Author`: informa quem criou o commit.
- `Date`: apresenta a data do registro.
- Mensagem final: descreve o que foi realizado.

## 7. Quando utilizar?

- Para consultar o histórico do projeto.
- Para identificar commits anteriores.
- Para verificar a sequência de alterações.
- Para localizar um commit específico.
- Para acompanhar a evolução do repositório.

## 8. Cuidados importantes

- O `git log` apenas consulta informações.
- Não modifica arquivos.
- Não cria novos commits.
- Não envia alterações para o GitHub.
- É necessário existir pelo menos um commit para visualizar um histórico de registros.

## 9. Resumo

`git log` = consulta o histórico de commits registrados no repositório Git.