
# Erro: Permission Denied

## 1. O que significa esse erro?

A mensagem:

```text
Permission denied (publickey).
```

significa que o Git tentou se conectar ao GitHub utilizando autenticação SSH, mas não conseguiu validar sua identidade.

Isso geralmente acontece porque a chave SSH não está configurada corretamente ou não foi adicionada à sua conta do GitHub.

Outra mensagem possível é:

```text
Permission to usuario/repositorio.git denied to usuario.
```

Nesse caso, o GitHub identificou a conta utilizada, mas ela não possui permissão para realizar a operação solicitada.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- Não possuir uma chave SSH configurada.
- Não ter adicionado a chave pública à conta do GitHub.
- Utilizar uma chave SSH diferente da cadastrada.
- Não ter iniciado o SSH Agent.
- Estar autenticado com uma conta do GitHub sem acesso ao repositório.
- Tentar enviar alterações para um repositório sem permissão de escrita.

## 3. Como identificar o problema?

Primeiro, verifique o endereço remoto:

```bash
git remote -v
```

Se aparecer um endereço semelhante a:

```text
git@github.com:usuario/repositorio.git
```

Você está utilizando SSH.

Se aparecer:

```text
https://github.com/usuario/repositorio.git
```

Você está utilizando HTTPS.

Essa diferença é importante porque cada método utiliza uma forma de autenticação.

## 4. Como resolver?

### Solução 1: verificar o acesso ao GitHub

Se estiver utilizando SSH, teste a conexão:

```bash
ssh -T git@github.com
```

Se a autenticação funcionar, o GitHub deverá apresentar uma mensagem identificando sua conta.

Se aparecer `Permission denied (publickey)`, será necessário verificar sua configuração SSH.

### Solução 2: verificar se existe uma chave SSH

No terminal, execute:

```bash
ls ~/.ssh
```

No Windows PowerShell, também é possível verificar a pasta:

```powershell
Get-ChildItem ~/.ssh
```

Procure arquivos como:

```text
id_ed25519
id_ed25519.pub
```

O arquivo terminado em `.pub` contém a chave pública, que pode ser cadastrada no GitHub.

Nunca compartilhe sua chave privada, que é o arquivo sem `.pub`.

### Solução 3: gerar uma nova chave SSH

Caso não exista uma chave SSH, você pode gerar uma:

```bash
ssh-keygen -t ed25519 -C "seu-email@example.com"
```

Substitua o endereço pelo e-mail associado à sua conta do GitHub.

Siga as instruções apresentadas no terminal para salvar a chave.

### Solução 4: adicionar a chave ao GitHub

Copie o conteúdo da chave pública:

No PowerShell:

```powershell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

Depois:

1. Acesse o GitHub.
2. Abra Settings.
3. Entre em SSH and GPG keys.
4. Clique em New SSH key.
5. Informe um título para identificar o computador.
6. Cole a chave pública.
7. Salve a configuração.

Depois, teste novamente:

```bash
ssh -T git@github.com
```

### Solução 5: verificar as permissões do repositório

Se a autenticação funcionar, mas o acesso continuar sendo negado, verifique:

- Se está utilizando a conta correta.
- Se o repositório realmente pertence à sua conta ou organização.
- Se você possui permissão de escrita.
- Se o proprietário do repositório concedeu acesso ao seu usuário.

Se necessário, solicite acesso ao proprietário.

## 5. Alternativa: utilizar HTTPS

Se você não quiser configurar SSH, pode utilizar HTTPS como endereço remoto.

Para alterar o endereço:

```bash
git remote set-url origin https://github.com/usuario/repositorio.git
```

Verifique a alteração:

```bash
git remote -v
```

Ao realizar operações que exigem autenticação, o Git poderá solicitar que você autentique sua conta.

O GitHub não aceita a senha normal da conta como senha para operações Git via HTTPS. É necessário utilizar um método de autenticação compatível, como um Personal Access Token ou Git Credential Manager.

## 6. Cuidados importantes

- Nunca compartilhe sua chave SSH privada.
- Não envie tokens ou credenciais para repositórios públicos.
- Utilize somente a chave pública para cadastrar no GitHub.
- Verifique se está autenticado na conta correta.
- Confirme se possui permissão para acessar o repositório.
- Não confunda problemas de autenticação com problemas de autorização.

## 7. Quando utilizar?

Este procedimento é útil quando:

- O Git não consegue autenticar sua conta no GitHub.
- O comando `git push` retorna erro de permissão.
- A conexão SSH apresenta `Permission denied (publickey)`.
- Você precisa configurar uma chave SSH em um computador novo.
- Está tentando acessar um repositório de outra pessoa ou organização.

## 8. Resumo

| Comando | Função |
|---|---|
| `git remote -v` | Verifica os endereços remotos |
| `ssh -T git@github.com` | Testa a autenticação SSH |
| `ls ~/.ssh` | Lista os arquivos da pasta SSH |
| `ssh-keygen -t ed25519` | Gera uma chave SSH |
| `git remote set-url origin URL` | Altera o endereço remoto |
| `Get-Content ~/.ssh/id_ed25519.pub \| Set-Clipboard` | Copia a chave pública no PowerShell |

**Lembre-se:** o erro `Permission denied` pode indicar um problema de autenticação ou de autorização. Primeiro identifique qual dos dois está acontecendo para escolher a solução correta.
