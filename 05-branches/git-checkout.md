# Git Checkout

## 1. O que é?

O `git checkout` é um comando utilizado para alternar entre branches e recuperar versões anteriores de arquivos dentro de um repositório Git.

É um comando tradicional do Git que possui diferentes funcionalidades.

## 2. Para que serve?

Permite navegar entre branches, criar novas ramificações e recuperar arquivos de versões anteriores.

Atualmente, algumas de suas funcionalidades foram separadas em comandos mais específicos, como `git switch` e `git restore`.

## 3. Sintaxe

Alternar para uma branch existente:

```bash
git checkout nome-da-branch
```

Criar uma nova branch e acessá-la:

```bash
git checkout -b nome-da-branch
```

Recuperar um arquivo a partir do último commit:

```bash
git checkout -- nome-do-arquivo
```

## 4. Como funciona?

O `git checkout` permite alterar o contexto de trabalho dentro do repositório.

Suas principais funcionalidades são:

1. **Trocar de branch:** permite acessar outra linha de desenvolvimento.
2. **Criar uma branch:** permite criar uma nova ramificação e acessá-la imediatamente.
3. **Recuperar arquivos:** permite descartar alterações locais de um arquivo e restaurar sua versão registrada no commit atual.

## 5. Exemplos práticos

Alternar para a branch principal:

```bash
git checkout main
```

Alternar para uma branch de desenvolvimento:

```bash
git checkout feature-login
```

Criar e acessar uma nova branch:

```bash
git checkout -b feature-cadastro
```

Recuperar um arquivo modificado:

```bash
git checkout -- README.md
```

## 6. Diferença entre Git Checkout e Git Switch

Os dois comandos podem ser utilizados para alternar entre branches.

Entretanto, o `git switch` foi criado para realizar essa tarefa de maneira mais específica e simples.

| Comando | Função |
|---|---|
| `git checkout` | Alterna entre branches e possui outras funcionalidades |
| `git switch` | Alterna entre branches |
| `git restore` | Recupera versões de arquivos |

Atualmente, recomenda-se utilizar `git switch` para trabalhar com branches e `git restore` para recuperar arquivos.

## 7. Quando utilizar?

- Para acessar branches existentes.
- Para criar e acessar novas branches.
- Para consultar versões anteriores do projeto.
- Para recuperar arquivos de versões registradas.

## 8. Cuidados importantes

- O `git checkout` pode descartar alterações locais quando utilizado para recuperar arquivos.
- Antes de executar comandos de recuperação, verifique se existem alterações importantes.
- Utilize `git status` para consultar a situação atual do repositório.
- Prefira `git switch` para alternar entre branches.
- Prefira `git restore` para recuperar arquivos.

## 9. Resumo

`git checkout` = comando tradicional utilizado para alternar entre branches, criar ramificações e recuperar versões anteriores de arquivos.