# Git Merge

## 1. O que é?

O `git merge` é o comando utilizado para unir o histórico de alterações de uma branch com outra branch.

Ele permite incorporar funcionalidades, correções e modificações desenvolvidas separadamente ao projeto principal.

## 2. Para que serve?

Permite integrar o trabalho realizado em diferentes branches, reunindo as alterações em uma única linha de desenvolvimento.

É muito utilizado quando uma funcionalidade está concluída e precisa ser incorporada à branch principal.

## 3. Sintaxe

```bash
git merge nome-da-branch
```

O comando deve ser executado estando na branch que receberá as alterações.

## 4. Como funciona?

Imagine que estamos trabalhando em um projeto com duas branches:

- `main`: branch principal.
- `feature-login`: branch utilizada para desenvolver uma funcionalidade de login.

O processo de integração funciona assim:

1. Criamos a branch `feature-login`.
2. Desenvolvemos a funcionalidade nessa branch.
3. Registramos as alterações utilizando `git add` e `git commit`.
4. Voltamos para a branch `main`.
5. Executamos `git merge feature-login`.
6. As alterações da branch `feature-login` são incorporadas à `main`.

## 5. Exemplos práticos

Primeiro, acessar a branch que receberá as alterações:

```bash
git switch main
```

Depois, incorporar as alterações da outra branch:

```bash
git merge feature-login
```

Visualizar o histórico de commits:

```bash
git log --oneline
```

Visualizar as branches existentes:

```bash
git branch
```

## 6. Tipos de Merge

Existem diferentes formas de realizar uma integração.

### Fast-Forward Merge

Acontece quando a branch que receberá as alterações não possui novos commits desde a criação da outra branch.

Nesse caso, o Git consegue simplesmente avançar a referência da branch principal.

### Three-Way Merge

Acontece quando as duas branches possuem históricos diferentes de alterações.

O Git utiliza três referências para realizar a integração:

- O commit em comum entre as branches.
- O último commit da branch principal.
- O último commit da branch que será integrada.

Esse processo pode gerar um novo commit de merge.

## 7. Quando utilizar?

- Quando uma funcionalidade estiver concluída.
- Quando precisar incorporar correções à branch principal.
- Quando diferentes desenvolvedores trabalharem em branches separadas.
- Quando precisar reunir alterações de diferentes linhas de desenvolvimento.

## 8. Cuidados importantes

- O `git merge` deve ser executado na branch que receberá as alterações.
- Antes de realizar o merge, verifique se está na branch correta.
- É importante verificar se existem alterações pendentes.
- Um merge pode gerar conflitos quando existem modificações incompatíveis.
- O comando não envia alterações para o GitHub.
- Depois de realizar a integração, utilize `git status` para verificar a situação do repositório.

## 9. Resumo

`git merge` = integra as alterações de uma branch em outra, permitindo reunir diferentes linhas de desenvolvimento em um único projeto.