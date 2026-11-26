
# Erro: Untracked Files

## 1. O que significa Untracked Files?

Untracked Files significa arquivos não rastreados pelo Git.

São arquivos que existem dentro da pasta do projeto, mas ainda não foram adicionados ao controle de versão.

Isso significa que o Git reconhece a existência desses arquivos, mas ainda não acompanha suas alterações.

## 2. Por que isso acontece?

As causas mais comuns são:

- Um arquivo novo foi criado no projeto.
- Uma pasta nova foi adicionada.
- Um arquivo foi copiado para dentro do repositório.
- O arquivo ainda não foi incluído na área de preparação (staging area).

Arquivos novos não passam a ser rastreados automaticamente pelo Git.

## 3. Como identificar arquivos não rastreados?

Utilize:

```bash
git status
```

O Git poderá apresentar uma mensagem semelhante a:

```text
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        novo-arquivo.txt
```

Isso indica que `novo-arquivo.txt` ainda não está sendo rastreado.

## 4. Como resolver?

### Solução 1: adicionar um arquivo específico

```bash
git add nome-do-arquivo.txt
```

Adiciona o arquivo à área de preparação.

### Solução 2: adicionar todos os arquivos novos e modificados

```bash
git add .
```

Adiciona as alterações da pasta atual e de suas subpastas à área de preparação.

### Solução 3: verificar novamente o estado do repositório

```bash
git status
```

Depois de adicionar os arquivos, eles deverão aparecer na seção:

```text
Changes to be committed:
```

Isso significa que estão preparados para serem registrados em um commit.

### Solução 4: criar um commit

```bash
git commit -m "Adiciona novos arquivos"
```

Registra as alterações preparadas no histórico do repositório.

## 5. Exemplo prático

Imagine que você criou um arquivo chamado `anotacoes.md` dentro do seu projeto.

Ao executar:

```bash
git status
```

O Git apresenta:

```text
Untracked files:
        anotacoes.md
```

Para adicionar o arquivo:

```bash
git add anotacoes.md
```

Depois, confira novamente:

```bash
git status
```

O arquivo deverá aparecer como preparado para commit.

Agora registre a alteração:

```bash
git commit -m "Adiciona arquivo de anotações"
```

Pronto. O arquivo agora faz parte do histórico do Git.

## 6. O que fazer se o arquivo não deveria ser rastreado?

Nem todo arquivo novo precisa ser enviado ao repositório.

Se o arquivo for temporário, gerado automaticamente ou contiver configurações locais, você pode adicioná-lo ao `.gitignore`.

Exemplo:

```gitignore
*.tmp
.env
node_modules/
```

Essas regras fazem com que o Git ignore os arquivos correspondentes, desde que ainda não estejam sendo rastreados.

## 7. Cuidados importantes

- Verifique os arquivos antes de executar `git add .`.
- Não adicione arquivos confidenciais, como senhas e tokens.
- Utilize `.gitignore` para excluir arquivos desnecessários.
- Lembre-se de que `git add` prepara os arquivos, mas não cria um commit.
- Execute `git status` para conferir o estado do repositório.

## 8. Resumo

| Comando | Função |
|---|---|
| `git status` | Identifica arquivos não rastreados |
| `git add arquivo.txt` | Adiciona um arquivo específico |
| `git add .` | Adiciona alterações da pasta atual e subpastas |
| `git commit -m "Mensagem"` | Registra as alterações |
| `.gitignore` | Define arquivos e pastas que devem ser ignorados |

**Lembre-se:** arquivos Untracked são arquivos que ainda não foram adicionados ao controle de versão. Para começar a rastreá-los, utilize `git add`.
