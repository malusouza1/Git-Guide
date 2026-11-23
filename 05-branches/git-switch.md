# Git Switch

## 1. O que é?

O `git switch` é o comando utilizado para alternar entre branches de um repositório Git.

Ele permite mudar a linha de desenvolvimento em que estamos trabalhando sem precisar criar um novo repositório.

## 2. Para que serve?

Permite alternar entre diferentes branches para desenvolver funcionalidades, corrigir problemas ou acessar outras etapas do projeto.

Também permite criar uma nova branch e acessá-la imediatamente.

## 3. Sintaxe

Alternar para uma branch existente:

```bash
git switch nome-da-branch
```

Criar uma nova branch e acessá-la:

```bash
git switch -c nome-da-branch
```

## 4. Como funciona?

Quando executamos `git switch`, o Git altera a branch ativa do repositório.

A partir desse momento, os próximos commits serão registrados na branch selecionada.

Por exemplo:

1. Estamos trabalhando na branch `main`.
2. Criamos a branch `feature-login`.
3. Utilizamos `git switch feature-login`.
4. Passamos a trabalhar na branch `feature-login`.
5. As alterações e novos commits serão associados a essa branch.

## 5. Exemplos práticos

Alternar para a branch principal:

```bash
git switch main
```

Alternar para uma branch de desenvolvimento:

```bash
git switch feature-login
```

Criar e acessar uma nova branch:

```bash
git switch -c feature-cadastro
```

Voltar para a branch anterior:

```bash
git switch -
```

## 6. Como verificar a branch atual?

Utilize:

```bash
git branch
```

A branch ativa será identificada pelo símbolo `*`.

Outra possibilidade é utilizar:

```bash
git status
```

O resultado apresentará o nome da branch atual.

## 7. Quando utilizar?

- Quando precisar alternar entre branches.
- Quando iniciar o desenvolvimento de uma nova funcionalidade.
- Quando precisar voltar para a branch principal.
- Quando trabalhar em diferentes tarefas do mesmo projeto.
- Quando quiser criar uma branch e começar a utilizá-la imediatamente.

## 8. Cuidados importantes

- O `git switch` não cria commits.
- Não envia alterações para o GitHub.
- Não incorpora alterações de uma branch em outra.
- Alterações locais não salvas em commits podem impedir a troca de branch quando houver risco de sobrescrita.
- Antes de trocar de branch, utilize `git status` para verificar se existem alterações pendentes.

## 9. Resumo

`git switch` = permite alternar entre branches ou criar uma nova branch e acessá-la imediatamente.