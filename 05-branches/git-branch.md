# Git Branch

## 1. O que é?

Uma Branch é uma ramificação do desenvolvimento de um projeto no Git.

Ela permite trabalhar em alterações, funcionalidades ou correções de forma independente, sem modificar diretamente a linha principal de desenvolvimento.

## 2. Para que serve?

As branches permitem que diferentes funcionalidades sejam desenvolvidas simultaneamente, mantendo o trabalho organizado e reduzindo o risco de afetar o código principal.

São muito utilizadas em equipes de desenvolvimento de software.

## 3. Como funciona?

Quando um repositório é criado, normalmente existe uma branch principal chamada `main`.

A partir dela, podemos criar outras branches para desenvolver funcionalidades ou corrigir problemas.

Exemplo:

- `main`: versão principal do projeto.
- `feature-login`: desenvolvimento de uma funcionalidade de login.
- `fix-bug`: correção de um problema.
- `feature-cadastro`: desenvolvimento de uma funcionalidade de cadastro.

Cada branch mantém uma linha independente de desenvolvimento, baseada em um commit específico.

## 4. Sintaxe

Visualizar as branches existentes:

```bash
git branch
```

Criar uma nova branch:

```bash
git branch nome-da-branch
```

Criar uma branch e mudar para ela:

```bash
git switch -c nome-da-branch
```

Mudar para uma branch existente:

```bash
git switch nome-da-branch
```

Excluir uma branch local já integrada:

```bash
git branch -d nome-da-branch
```

## 5. Exemplos práticos

Criar uma branch para desenvolver uma funcionalidade:

```bash
git branch feature-login
```

Acessar a nova branch:

```bash
git switch feature-login
```

Criar e acessar uma branch em um único comando:

```bash
git switch -c feature-cadastro
```

Visualizar todas as branches locais:

```bash
git branch
```

## 6. Entendendo o resultado

Ao executar:

```bash
git branch
```

Um possível resultado seria:

```text
  feature-login
* main
```

O asterisco `*` indica a branch que está ativa no momento.

Nesse exemplo, a branch atual é `main`.

## 7. Quando utilizar?

- Para desenvolver novas funcionalidades.
- Para corrigir erros sem alterar diretamente a branch principal.
- Para testar mudanças.
- Para trabalhar em diferentes tarefas simultaneamente.
- Para organizar o desenvolvimento em equipe.

## 8. Cuidados importantes

- Uma branch não é uma cópia independente de todo o projeto.
- Cada branch possui sua própria referência para uma sequência de commits.
- Criar uma branch não significa criar um novo repositório.
- Alterações realizadas em uma branch não são automaticamente incorporadas às outras.
- Antes de excluir uma branch, verifique se o trabalho importante já foi integrado.
- A branch `main` normalmente representa a linha principal de desenvolvimento.

## 9. Resumo

`git branch` = permite criar, visualizar e gerenciar ramificações de desenvolvimento dentro de um repositório Git.