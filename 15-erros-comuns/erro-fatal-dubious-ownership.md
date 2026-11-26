
# Erro: Fatal Dubious Ownership

## 1. O que significa esse erro?

A mensagem:

```text
fatal: detected dubious ownership in repository
```

significa que o Git identificou que o proprietário da pasta do repositório é diferente do usuário que está executando os comandos.

Por segurança, o Git pode bloquear o acesso ao repositório quando identifica essa situação.

Esse mecanismo ajuda a evitar que um usuário execute comandos em um repositório controlado por outra pessoa sem perceber.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- A pasta do projeto pertence a outro usuário do sistema.
- O repositório foi copiado de outro computador.
- O projeto está em uma pasta compartilhada.
- O repositório está em um disco externo.
- O usuário atual não possui a propriedade esperada sobre a pasta.
- O ambiente de execução mudou, mas as permissões do diretório permaneceram diferentes.

## 3. Como identificar o problema?

O erro pode aparecer ao executar comandos como:

```bash
git status
```

A mensagem pode apresentar algo semelhante a:

```text
fatal: detected dubious ownership in repository at 'C:/Projetos/Git-Guide'
```

O Git também pode sugerir a utilização de:

```bash
git config --global --add safe.directory 'C:/Projetos/Git-Guide'
```

Isso significa que o Git está solicitando uma confirmação explícita de que aquele diretório é confiável.

## 4. Como resolver?

### Solução 1: verificar o proprietário da pasta

Antes de alterar a configuração do Git, verifique se você reconhece a origem do repositório.

No Windows:

1. Abra o Explorador de Arquivos.
2. Localize a pasta do projeto.
3. Clique com o botão direito.
4. Acesse Propriedades.
5. Entre na aba Segurança.
6. Verifique as permissões dos usuários.

Não considere um repositório confiável apenas porque ele está apresentando esse erro.

### Solução 2: adicionar o repositório como confiável

Se você reconhece o projeto e confia na origem dele, execute:

```bash
git config --global --add safe.directory "C:/Projetos/Git-Guide"
```

Substitua o caminho pelo endereço real da pasta do seu repositório.

Essa configuração informa ao Git que aquele diretório específico é confiável.

Depois, teste:

```bash
git status
```

Se a configuração estiver correta, o Git deverá conseguir acessar o repositório normalmente.

### Solução 3: verificar os diretórios considerados confiáveis

Para consultar os diretórios adicionados à lista de confiança:

```bash
git config --global --get-all safe.directory
```

Para remover um diretório específico da lista:

```bash
git config --global --unset-all safe.directory "C:/Projetos/Git-Guide"
```

Depois disso, o Git voltará a aplicar a verificação normal de propriedade para aquele diretório.

## 5. Exemplo prático

Imagine que você recebeu um projeto de outro computador e colocou a pasta em:

```text
C:/Projetos/Git-Guide
```

Ao executar:

```bash
git status
```

O Git apresenta:

```text
fatal: detected dubious ownership in repository
```

Você verifica a origem do projeto, confirma que ele é confiável e decide autorizá-lo.

Execute:

```bash
git config --global --add safe.directory "C:/Projetos/Git-Guide"
```

Depois:

```bash
git status
```

O Git deverá permitir o acesso ao repositório.

## 6. Cuidados importantes

- Utilize `safe.directory` somente para repositórios cuja origem você conhece e confia.
- Não adicione diretórios desconhecidos à lista de confiança.
- Evite utilizar `*` para desativar a verificação de segurança de todos os repositórios.
- Não confunda esse erro com problemas de autenticação do GitHub.
- Se possível, corrija as permissões e a propriedade da pasta quando estiverem incorretas.
- A configuração global afeta todos os repositórios utilizados pelo seu usuário, mas a confiança é concedida somente aos caminhos adicionados.

## 7. Quando utilizar?

Este procedimento é útil quando:

- O Git apresenta `detected dubious ownership`.
- Você está utilizando um repositório copiado de outro computador.
- O projeto está em uma pasta compartilhada.
- O proprietário do diretório é diferente do usuário atual.
- O Git bloqueia comandos por motivos de segurança relacionados à propriedade da pasta.

## 8. Resumo

| Comando | Função |
|---|---|
| `git status` | Verifica o estado do repositório |
| `git config --global --add safe.directory "caminho"` | Adiciona um diretório à lista de confiança |
| `git config --global --get-all safe.directory` | Lista os diretórios considerados confiáveis |
| `git config --global --unset-all safe.directory "caminho"` | Remove um diretório da lista de confiança |

**Lembre-se:** o erro `Fatal Dubious Ownership` é uma proteção de segurança do Git. Antes de adicionar um diretório à lista de confiança, confirme que você conhece e confia na origem do repositório.
