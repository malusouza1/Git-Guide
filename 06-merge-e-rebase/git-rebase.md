# Git Rebase

## 1. O que é?

O `git rebase` é o comando utilizado para reorganizar o histórico de commits de uma branch, aplicando suas alterações sobre outra base.

Ele permite atualizar uma branch com as alterações mais recentes de outra, mantendo um histórico de desenvolvimento mais linear e organizado.

## 2. Para que serve?

Permite incorporar alterações de outra branch sem necessariamente criar um commit de merge.

É muito utilizado para atualizar branches de funcionalidades com as mudanças mais recentes da branch principal.

## 3. Sintaxe

```bash
git rebase nome-da-branch
```

O comando deve ser executado na branch que terá seu histórico reorganizado.

## 4. Como funciona?

Imagine que estamos trabalhando em duas branches:

- `main`: branch principal do projeto.
- `feature-login`: branch utilizada para desenvolver uma funcionalidade.

Enquanto trabalhamos na `feature-login`, a branch `main` recebe novos commits.

O processo de rebase funciona assim:

1. Acessamos a branch `feature-login`.
2. Executamos o comando `git rebase main`.
3. O Git identifica os commits exclusivos da `feature-login`.
4. Reaplica esses commits sobre a versão mais recente da `main`.
5. O histórico passa a apresentar uma sequência mais linear de commits.

## 5. Exemplos práticos

Acessar a branch de desenvolvimento:

```bash
git switch feature-login
```

Atualizar a branch utilizando o histórico mais recente da `main`:

```bash
git rebase main
```

Visualizar o histórico de commits:

```bash
git log --oneline
```

Realizar rebase com uma branch remota atualizada:

```bash
git fetch origin
git rebase origin/main
```

## 6. Diferença entre Git Merge e Git Rebase

Os dois comandos permitem integrar alterações entre branches, mas trabalham de maneiras diferentes.

| Característica | Git Merge | Git Rebase |
|---|---|---|
| Objetivo | Integrar alterações | Reorganizar o histórico |
| Histórico | Preserva a estrutura das branches | Cria uma sequência mais linear |
| Commit de merge | Pode criar | Não cria um commit de merge |
| Histórico original | Preserva os commits existentes | Recria os commits reaplicados |
| Uso comum | Integrar funcionalidades | Atualizar branches de desenvolvimento |

## 7. Como resolver conflitos durante um Rebase?

Assim como no merge, o rebase pode apresentar conflitos quando existem alterações incompatíveis.

Durante um conflito, o processo geralmente é:

1. Identificar os arquivos com conflitos.
2. Abrir os arquivos e resolver manualmente as diferenças.
3. Adicionar os arquivos corrigidos à Staging Area.
4. Continuar o rebase.

Comandos utilizados:

```bash
git status
```

```bash
git add nome-do-arquivo
```

```bash
git rebase --continue
```

Caso queira cancelar o processo:

```bash
git rebase --abort
```

## 8. Quando utilizar?

- Para atualizar uma branch de desenvolvimento com as alterações da `main`.
- Para organizar o histórico de commits.
- Para manter uma sequência linear de desenvolvimento.
- Antes de integrar uma funcionalidade ao projeto principal.

## 9. Cuidados importantes

- O rebase altera o histórico dos commits, criando novos identificadores.
- Evite realizar rebase em branches compartilhadas que outras pessoas já utilizam.
- Não utilize rebase indiscriminadamente em commits já publicados.
- Antes de iniciar, verifique se existem alterações pendentes.
- Em caso de conflito, resolva os arquivos antes de continuar.
- Utilize `git rebase --abort` caso precise cancelar a operação.

## 10. Resumo

`git rebase` = reorganiza o histórico de commits, reaplicando alterações sobre outra base e permitindo manter uma sequência de desenvolvimento mais linear.