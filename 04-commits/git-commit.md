# Git Commit

## 1. O que é?

O `git commit` é o comando utilizado para registrar oficialmente as alterações adicionadas à Staging Area.

Cada commit representa um registro de uma determinada etapa do desenvolvimento de um projeto.

## 2. Para que serve?

Permite salvar o histórico das alterações realizadas no projeto, facilitando o acompanhamento do desenvolvimento e a recuperação de versões anteriores.

## 3. Sintaxe

```bash
git commit -m "mensagem do commit"
```

O parâmetro `-m` permite adicionar uma mensagem que descreve as alterações registradas.

## 4. Como funciona?

O processo básico de versionamento com Git acontece em três etapas:

1. **Working Directory:** onde os arquivos são criados ou modificados.
2. **Staging Area:** onde as alterações são selecionadas utilizando `git add`.
3. **Repository:** onde as alterações são registradas por meio do `git commit`.

Depois de executar o commit, o Git cria um registro das alterações selecionadas e adiciona esse registro ao histórico do repositório.

## 5. Exemplos práticos

Criar um commit com uma mensagem:

```bash
git commit -m "Adiciona documentação inicial"
```

Criar um commit registrando a criação de um arquivo:

```bash
git commit -m "Adiciona documentação do Git Add"
```

Visualizar o histórico de commits:

```bash
git log
```

Visualizar o histórico resumido:

```bash
git log --oneline
```

## 6. Boas práticas para mensagens de commit

Uma boa mensagem deve ser curta, objetiva e descrever claramente o que foi realizado.

Exemplos:

- `Adiciona documentação do Git Init`
- `Corrige informações do README`
- `Atualiza exemplos de comandos`
- `Cria estrutura inicial do projeto`

Evite mensagens genéricas como:

- `Alterações`
- `Teste`
- `Atualização`
- `Commit 1`

## 7. Quando utilizar?

- Depois de adicionar arquivos com `git add`.
- Quando concluir uma etapa do desenvolvimento.
- Depois de corrigir um erro.
- Quando implementar uma nova funcionalidade.
- Sempre que houver alterações que mereçam um registro no histórico.

## 8. Cuidados importantes

- O `git commit` registra somente as alterações que estão na Staging Area.
- É necessário utilizar `git add` antes de criar um commit, caso existam alterações ainda não preparadas.
- Uma mensagem clara facilita a identificação de cada alteração.
- O commit é salvo localmente no repositório.
- Criar um commit não significa enviar as alterações para o GitHub. Para isso, utiliza-se o `git push`.

## 9. Resumo

`git commit` = registra oficialmente as alterações selecionadas na Staging Area e adiciona um novo registro ao histórico do repositório.