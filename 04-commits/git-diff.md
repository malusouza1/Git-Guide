# Git Diff

## 1. O que é?

O `git diff` é o comando utilizado para comparar alterações realizadas nos arquivos de um projeto.

Ele permite visualizar exatamente quais linhas foram adicionadas, removidas ou modificadas.

## 2. Para que serve?

Permite analisar as diferenças entre versões dos arquivos antes de registrar as alterações em um commit.

É uma ferramenta importante para revisar o código e verificar o que realmente foi modificado.

## 3. Sintaxe

Visualizar alterações ainda não adicionadas à Staging Area:

```bash
git diff
```

Comparar alterações da Staging Area com o último commit:

```bash
git diff --staged
```

## 4. Como funciona?

O Git utiliza o `git diff` para comparar diferentes estados dos arquivos.

As principais marcações exibidas são:

- `+` representa uma linha adicionada.
- `-` representa uma linha removida.
- Linhas sem essas marcações representam trechos de contexto.

O comando permite identificar as diferenças antes de registrar as alterações no histórico.

## 5. Exemplos práticos

Visualizar alterações ainda não preparadas:

```bash
git diff
```

Visualizar alterações já adicionadas com `git add`:

```bash
git diff --staged
```

Comparar dois commits:

```bash
git diff hash-do-commit-1 hash-do-commit-2
```

Visualizar alterações de um arquivo específico:

```bash
git diff README.md
```

## 6. Entendendo o resultado

Exemplo simplificado:

```diff
- Versão antiga do conteúdo.
+ Versão atualizada do conteúdo.
```

Nesse exemplo:

- A linha iniciada com `-` foi removida.
- A linha iniciada com `+` foi adicionada.

Isso significa que o conteúdo original foi substituído por uma nova versão.

## 7. Quando utilizar?

- Antes de adicionar alterações com `git add`.
- Antes de criar um commit.
- Para revisar modificações realizadas nos arquivos.
- Para comparar versões diferentes do projeto.
- Para identificar alterações indesejadas.

## 8. Cuidados importantes

- `git diff` não modifica arquivos.
- Não cria commits.
- Não envia alterações para o GitHub.
- O comando `git diff` padrão não apresenta alterações que já estão na Staging Area.
- Para visualizar alterações preparadas para commit, utilize `git diff --staged`.

## 9. Resumo

`git diff` = compara alterações entre diferentes estados dos arquivos e permite identificar o que foi adicionado, removido ou modificado.