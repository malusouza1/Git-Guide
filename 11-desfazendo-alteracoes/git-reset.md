
# Git Reset

## 1. O que é o Git Reset?

O comando `git reset` é utilizado para mover o ponteiro da branch atual para outro commit, podendo também modificar o estado da área de preparação e do diretório de trabalho.

Ele permite desfazer commits e reorganizar alterações locais.

## 2. Para que serve?

O `git reset` é utilizado para:

- Desfazer commits locais.
- Retirar arquivos da área de preparação.
- Voltar para um commit anterior.
- Reorganizar o histórico de commits.
- Desfazer alterações que ainda não foram enviadas ao repositório remoto.

## 3. Sintaxe básica

```bash
git reset [opção] [commit]
```

O comando recebe uma opção que determina o que acontecerá com os arquivos e com a área de preparação.

## 4. Principais variações

### Git Reset --soft

```bash
git reset --soft HEAD~1
```

Move a branch atual para o commit anterior, mas mantém as alterações do commit desfeito na área de preparação.

É útil quando você deseja refazer um commit sem perder as alterações.

### Git Reset --mixed

```bash
git reset --mixed HEAD~1
```

Move a branch atual para o commit anterior e retira as alterações desfeitas da área de preparação, mantendo os arquivos modificados no diretório de trabalho.

Essa é a opção padrão do `git reset`.

Também pode ser utilizada sem informar a opção:

```bash
git reset HEAD~1
```

### Git Reset --hard

```bash
git reset --hard HEAD~1
```

Move a branch atual para o commit anterior e descarta as alterações da área de preparação e do diretório de trabalho que não fazem mais parte do estado restaurado.

Essa opção pode causar perda permanente de alterações locais.

## 5. O que significa HEAD?

O `HEAD` é uma referência que indica o commit atualmente selecionado pelo Git, normalmente o último commit da branch atual.

Alguns exemplos:

- `HEAD`: commit atual.
- `HEAD~1`: commit anterior.
- `HEAD~2`: dois commits anteriores.

Essas referências permitem navegar pelo histórico do projeto.

## 6. Exemplo prático

Imagine que você realizou um commit com uma mensagem incorreta e deseja refazê-lo.

Primeiro, verifique o histórico:

```bash
git log --oneline
```

Se quiser desfazer o último commit, mantendo as alterações preparadas para um novo commit, execute:

```bash
git reset --soft HEAD~1
```

Agora, você poderá criar um novo commit com a mensagem correta:

```bash
git commit -m "Corrige documentação do projeto"
```

## 7. Quando utilizar?

Utilize o `git reset` quando:

- Criar um commit incorretamente.
- Precisar voltar para um commit anterior.
- Quiser reorganizar alterações locais.
- Precisar retirar alterações da área de preparação.
- Desejar refazer um commit antes de enviá-lo ao repositório remoto.

## 8. Cuidados importantes

- O `git reset --hard` pode descartar alterações locais permanentemente.
- Antes de utilizar o comando, confira o histórico com `git log`.
- Evite utilizar `git reset` em commits que já foram compartilhados com outras pessoas.
- Alterar o histórico de uma branch compartilhada pode causar problemas para outros colaboradores.
- Para desfazer alterações que já foram publicadas, considere utilizar `git revert`.

## 9. Diferença entre Git Reset e Git Restore

| Comando | Função |
|---|---|
| `git reset` | Move a branch para outro commit e pode alterar a área de preparação e os arquivos |
| `git restore` | Restaura arquivos e descarta alterações locais |

## 10. Resumo

| Comando | Função |
|---|---|
| `git reset --soft HEAD~1` | Desfaz o último commit e mantém as alterações preparadas |
| `git reset --mixed HEAD~1` | Desfaz o último commit e mantém as alterações fora da área de preparação |
| `git reset --hard HEAD~1` | Desfaz o último commit e descarta alterações locais afetadas |

**Lembre-se:** o `git reset` é utilizado principalmente para reorganizar o histórico local e desfazer commits. Utilize com cuidado, especialmente na opção `--hard`.
