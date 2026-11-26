
# Git Restore

## 1. O que é o Git Restore?

O comando `git restore` é utilizado para restaurar arquivos, descartando alterações locais ou retirando arquivos da área de preparação (staging area).

Ele permite recuperar o estado de um arquivo a partir de uma versão registrada pelo Git.

## 2. Para que serve?

O `git restore` é utilizado para:

- Descartar alterações feitas em arquivos.
- Restaurar arquivos para uma versão anterior.
- Retirar arquivos da área de preparação sem apagar suas modificações.
- Recuperar o conteúdo de arquivos a partir de commits existentes.

## 3. Sintaxe básica

```bash
git restore nome-do-arquivo
```

Restaura o arquivo informado para o estado registrado no índice (staging area), descartando alterações feitas no diretório de trabalho após esse estado.

## 4. Principais variações

### Restaurar um arquivo específico

```bash
git restore README.md
```

Descarta as alterações não preparadas do arquivo `README.md`, restaurando seu conteúdo para o estado registrado na área de preparação.

### Restaurar todos os arquivos modificados

```bash
git restore .
```

Descarta as alterações não preparadas de todos os arquivos do diretório atual e seus subdiretórios.

### Retirar um arquivo da área de preparação

```bash
git restore --staged README.md
```

Retira o arquivo `README.md` da área de preparação, mas mantém suas modificações no diretório de trabalho.

Essa operação é útil quando você executa `git add` por engano.

### Retirar todos os arquivos da área de preparação

```bash
git restore --staged .
```

Retira todos os arquivos da área de preparação, mantendo as modificações realizadas.

### Restaurar um arquivo a partir de um commit específico

```bash
git restore --source=HEAD~1 README.md
```

Recupera o conteúdo do arquivo `README.md` a partir do commit anterior ao atual.

O conteúdo restaurado será aplicado ao diretório de trabalho, mas não será automaticamente preparado para um novo commit.

## 5. Diferença entre diretório de trabalho e área de preparação

O Git possui diferentes estados para acompanhar as alterações.

- **Diretório de trabalho:** local onde os arquivos são editados.
- **Área de preparação (staging area):** local onde as alterações são selecionadas antes de criar um commit.
- **Repositório:** local onde os commits são registrados.

O `git restore` pode atuar em diferentes estados, dependendo das opções utilizadas.

## 6. Exemplo prático

Imagine que você modificou o arquivo `README.md`, mas decidiu que não deseja manter essas alterações.

Primeiro, confira o estado do repositório:

```bash
git status
```

Se quiser descartar as alterações que ainda não foram preparadas, execute:

```bash
git restore README.md
```

Agora, o arquivo retornará ao estado registrado na área de preparação.

Se você já tiver executado `git add README.md`, mas quiser retirar o arquivo da área de preparação sem perder suas modificações, utilize:

```bash
git restore --staged README.md
```

## 7. Quando utilizar?

Utilize o `git restore` quando:

- Modificar um arquivo por engano.
- Quiser descartar alterações ainda não commitadas.
- Adicionar arquivos incorretamente à área de preparação.
- Precisar recuperar o conteúdo de um arquivo a partir de outro commit.

## 8. Cuidados importantes

- O comando `git restore` pode descartar alterações permanentemente.
- Antes de restaurar um arquivo, confira se as modificações realmente podem ser descartadas.
- O comando não recupera automaticamente alterações que já foram perdidas e não estão registradas em commits.
- Utilize `git restore --staged` quando quiser apenas retirar arquivos da área de preparação.
- Tenha cuidado com `git restore .`, pois ele pode descartar alterações de vários arquivos.

## 9. Resumo

| Comando | Função |
|---|---|
| `git restore README.md` | Descarta alterações não preparadas do arquivo |
| `git restore .` | Descarta alterações não preparadas de todos os arquivos |
| `git restore --staged README.md` | Retira um arquivo da área de preparação |
| `git restore --staged .` | Retira todos os arquivos da área de preparação |
| `git restore --source=HEAD~1 README.md` | Restaura o arquivo a partir de um commit anterior |

**Lembre-se:** o `git restore` permite restaurar arquivos e descartar alterações locais. Antes de utilizá-lo, verifique se você não perderá modificações importantes.
