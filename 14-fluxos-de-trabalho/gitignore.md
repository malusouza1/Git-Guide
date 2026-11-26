
# Git Ignore (.gitignore)

## 1. O que é o .gitignore?

O `.gitignore` é um arquivo de configuração utilizado pelo Git para indicar quais arquivos e pastas devem ser ignorados pelo controle de versão.

Isso significa que os arquivos especificados nele não serão adicionados automaticamente ao repositório quando utilizarmos comandos como `git add .`.

O `.gitignore` não é um comando Git, mas um arquivo especial reconhecido pelo Git.

## 2. Para que serve?

O `.gitignore` serve para:

- Evitar o envio de arquivos desnecessários ao GitHub.
- Impedir que arquivos temporários sejam versionados.
- Ignorar pastas geradas automaticamente por ferramentas.
- Evitar o compartilhamento de arquivos de configuração locais.
- Reduzir a quantidade de arquivos desnecessários no repositório.

## 3. Como criar um arquivo .gitignore?

Na pasta principal do projeto, crie um arquivo com o nome:

```text
.gitignore
```

O arquivo deve ficar na raiz do projeto, normalmente no mesmo nível do `README.md`.

## 4. Sintaxe básica

Dentro do `.gitignore`, cada linha representa um arquivo, uma pasta ou um padrão que o Git deverá ignorar.

### Ignorar um arquivo específico

```gitignore
configuracao.txt
```

Ignora arquivos com esse nome, conforme a regra de correspondência do Git.

### Ignorar uma pasta

```gitignore
node_modules/
```

Ignora a pasta `node_modules` e seu conteúdo.

### Ignorar arquivos com determinada extensão

```gitignore
*.log
```

Ignora arquivos que terminam com `.log`.

### Ignorar arquivos temporários

```gitignore
*.tmp
```

Ignora arquivos com a extensão `.tmp`.

### Ignorar arquivos de ambiente

```gitignore
.env
```

Impede que o arquivo `.env` seja incluído no controle de versão, desde que ainda não esteja sendo rastreado.

### Ignorar uma pasta específica

```gitignore
dist/
```

Ignora a pasta `dist` e seu conteúdo.

### Ignorar arquivos de uma pasta específica

```gitignore
logs/*.log
```

Ignora arquivos com extensão `.log` diretamente dentro da pasta `logs`.

## 5. Como permitir um arquivo ignorado?

O símbolo `!` permite incluir novamente um arquivo que seria ignorado por uma regra anterior.

Exemplo:

```gitignore
*.log
!important.log
```

Nesse caso, todos os arquivos `.log` serão ignorados, exceto `important.log`.

## 6. Exemplo prático

Imagine que você está desenvolvendo um projeto em Node.js.

Algumas pastas e arquivos são gerados automaticamente e não precisam ser enviados ao GitHub.

Você pode criar um `.gitignore` com o seguinte conteúdo:

```gitignore
# Dependências
node_modules/

# Arquivos de ambiente
.env
.env.local

# Arquivos temporários
*.tmp
*.log

# Arquivos gerados
dist/
build/

# Configurações locais do VS Code
.vscode/
```

Com essas regras, o Git deixará de considerar esses arquivos e pastas para novos registros no repositório.

## 7. Como verificar se o Git está ignorando um arquivo?

Utilize:

```bash
git status
```

Arquivos ignorados não aparecem como arquivos não rastreados no resultado normal do comando.

Para verificar especificamente se um arquivo está sendo ignorado:

```bash
git check-ignore -v nome-do-arquivo
```

Esse comando mostra qual regra do `.gitignore` está fazendo com que o arquivo seja ignorado.

## 8. Cuidados importantes

- O `.gitignore` deve ser criado preferencialmente antes de adicionar os arquivos ao Git.
- Arquivos que já estão sendo rastreados pelo Git não deixam de ser rastreados apenas porque foram adicionados ao `.gitignore`.
- Nunca utilize o `.gitignore` como única proteção para informações confidenciais.
- Arquivos como `.env` podem conter senhas, tokens e chaves de acesso.
- Confira as regras antes de enviar alterações ao GitHub.

### Como parar de rastrear um arquivo que já foi adicionado?

Se um arquivo já estiver sendo rastreado, é possível removê-lo do controle de versão sem apagá-lo do computador:

```bash
git rm --cached nome-do-arquivo
```

Para uma pasta:

```bash
git rm -r --cached nome-da-pasta
```

Depois, registre a alteração:

```bash
git add .
git commit -m "Adiciona regras do gitignore"
```

**Atenção:** se um arquivo confidencial já foi enviado ao GitHub, removê-lo do repositório atual não apaga automaticamente seu conteúdo do histórico anterior. Nesse caso, também é necessário tratar a exposição da informação, incluindo a substituição de senhas ou tokens.

## 9. Quando utilizar?

Utilize o `.gitignore` quando:

- Trabalhar com projetos de programação.
- Utilizar ferramentas que geram arquivos automaticamente.
- Desenvolver aplicações com Node.js, Python, Java ou outras tecnologias.
- Precisar evitar o envio de arquivos locais ao GitHub.
- Quiser manter o repositório organizado.

## 10. Resumo

| Regra ou comando | Função |
|---|---|
| `.gitignore` | Arquivo que define o que será ignorado |
| `*.log` | Ignora arquivos com extensão `.log` |
| `node_modules/` | Ignora a pasta `node_modules` |
| `.env` | Ignora o arquivo de ambiente |
| `!arquivo.log` | Permite incluir um arquivo anteriormente ignorado |
| `git status` | Verifica o estado do repositório |
| `git check-ignore -v arquivo` | Identifica a regra que ignora um arquivo |
| `git rm --cached arquivo` | Remove um arquivo do rastreamento sem apagá-lo localmente |

**Lembre-se:** o `.gitignore` ajuda a manter o repositório organizado, evitando que arquivos desnecessários ou locais sejam enviados ao GitHub.
