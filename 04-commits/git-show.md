# Git Show

## 1. O que é?

O `git show` é o comando utilizado para visualizar os detalhes de um objeto do Git, principalmente commits.

Ele permite consultar informações sobre um commit e verificar exatamente quais alterações foram realizadas.

## 2. Para que serve?

Permite analisar o conteúdo de um commit, identificar os arquivos modificados e visualizar as diferenças entre a versão anterior e a versão registrada.

## 3. Sintaxe

Visualizar os detalhes do último commit:

```bash
git show
```

Visualizar um commit específico:

```bash
git show identificador-do-commit
```

## 4. Como funciona?

Ao executar `git show`, o Git apresenta informações como:

- **Commit Hash:** identificador do commit.
- **Author:** responsável pelo registro.
- **Date:** data em que o commit foi criado.
- **Commit Message:** mensagem descritiva.
- **Diff:** diferenças entre a versão anterior e a versão registrada.

O Diff permite identificar quais linhas foram adicionadas, removidas ou modificadas.

## 5. Exemplos práticos

Visualizar o último commit:

```bash
git show
```

Visualizar um commit específico:

```bash
git show a1b2c3d
```

Visualizar somente os arquivos modificados em um commit:

```bash
git show --name-only
```

Visualizar as alterações de um commit sem mostrar os detalhes completos:

```bash
git show --stat
```

## 6. Entendendo o resultado

No resultado do comando, algumas marcações são importantes:

- Linhas iniciadas com `+` representam conteúdo adicionado.
- Linhas iniciadas com `-` representam conteúdo removido.
- Linhas sem essas marcações representam trechos de contexto utilizados para localizar as alterações.

## 7. Quando utilizar?

- Para investigar o conteúdo de um commit.
- Para verificar quais arquivos foram modificados.
- Para analisar alterações realizadas anteriormente.
- Para entender o histórico de desenvolvimento.
- Para conferir o que foi registrado antes de compartilhar alterações.

## 8. Cuidados importantes

- O `git show` não modifica arquivos.
- Não cria novos commits.
- Não envia alterações para o GitHub.
- Sem informar um identificador, normalmente apresenta o commit mais recente da referência atual.
- Para consultar um commit específico, utilize seu Hash ou uma referência válida.

## 9. Resumo

`git show` = apresenta os detalhes de um commit e permite visualizar as alterações registradas.