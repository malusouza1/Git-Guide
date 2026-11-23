# Git Status

## 1. O que é?

O `git status` é o comando utilizado para consultar a situação atual de um repositório Git.

Ele informa quais arquivos foram modificados, quais são novos, quais estão preparados para commit e quais ainda não estão sendo rastreados pelo Git.

## 2. Para que serve?

Permite acompanhar as alterações realizadas no projeto e verificar o que está pendente antes de criar um commit.

## 3. Sintaxe

```bash
git status
```

## 4. Como funciona?

Ao executar o comando, o Git analisa o estado dos arquivos do repositório e apresenta informações sobre:

- Branch atual.
- Commits existentes.
- Arquivos modificados.
- Arquivos não rastreados (Untracked).
- Arquivos preparados para commit (Staged).

## 5. Exemplo prático

```bash
git status
```

Um possível resultado:

```text
On branch main

No commits yet

Untracked files:
    README.md

nothing added to commit but untracked files present
```

## 6. Entendendo o resultado

- `On branch main`: informa que estamos na branch main.
- `No commits yet`: indica que ainda não existe nenhum commit.
- `Untracked files`: apresenta arquivos que o Git ainda não está rastreando.
- `nothing added to commit`: indica que ainda não existem alterações preparadas para commit.

## 7. Quando utilizar?

- Antes de adicionar arquivos com `git add`.
- Antes de criar um commit.
- Depois de modificar arquivos.
- Para conferir se existem alterações pendentes.
- Durante qualquer etapa do desenvolvimento.

## 8. Cuidados importantes

- O comando não modifica arquivos.
- Não cria commits.
- Não envia alterações para o GitHub.
- Pode ser executado quantas vezes forem necessárias.

## 9. Resumo

`git status` = consulta a situação atual do repositório Git.
```