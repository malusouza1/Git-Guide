
# Git Revert

## 1. O que é o Git Revert?

O comando `git revert` é utilizado para desfazer as alterações introduzidas por um commit específico, criando um novo commit que registra a reversão.

Diferentemente do `git reset`, ele não remove o commit anterior do histórico. Em vez disso, preserva o histórico e registra a correção.

## 2. Para que serve?

O `git revert` é utilizado para:

- Desfazer alterações de um commit específico.
- Corrigir modificações que já foram enviadas ao GitHub.
- Preservar o histórico de desenvolvimento.
- Reverter funcionalidades que apresentaram problemas.
- Desfazer alterações sem apagar os commits anteriores.

## 3. Sintaxe básica

```bash
git revert identificador-do-commit
```

O comando recebe o identificador do commit cujas alterações devem ser desfeitas.

O Git cria um novo commit com as alterações inversas às do commit selecionado.

## 4. Principais variações

### Reverter o último commit

```bash
git revert HEAD
```

Desfaz as alterações introduzidas pelo último commit, criando um novo commit de reversão.

### Reverter um commit específico

```bash
git revert a1b2c3d
```

Desfaz as alterações introduzidas pelo commit informado.

O identificador utilizado é apenas um exemplo. Substitua-o pelo hash real do commit.

### Reverter sem criar o commit automaticamente

```bash
git revert --no-commit a1b2c3d
```

Aplica as alterações inversas do commit selecionado, mas não cria automaticamente o commit de reversão.

Isso permite revisar ou ajustar as alterações antes de registrar um novo commit.

## 5. Como funciona o Git Revert?

Quando executamos `git revert`, o Git:

1. Identifica o commit que deve ser revertido.
2. Analisa as alterações realizadas naquele commit.
3. Aplica alterações inversas para desfazer essas modificações.
4. Cria um novo commit registrando a reversão, caso não seja utilizada a opção `--no-commit`.

O commit original continua presente no histórico.

## 6. Exemplo prático

Imagine que você adicionou uma funcionalidade ao projeto, criou um commit e enviou as alterações para o GitHub.

Depois, percebeu que essa funcionalidade causou um problema.

Primeiro, consulte o histórico:

```bash
git log --oneline
```

Identifique o hash do commit que introduziu o problema.

Em seguida, execute:

```bash
git revert a1b2c3d
```

O Git preparará a reversão das alterações e solicitará a confirmação da mensagem do novo commit, conforme a configuração do ambiente.

Depois de concluir a operação, envie o novo commit ao GitHub:

```bash
git push
```

Assim, as alterações serão desfeitas sem remover o commit original do histórico.

## 7. Quando utilizar?

Utilize o `git revert` quando:

- Precisar desfazer um commit que já foi enviado ao GitHub.
- Trabalhar em uma branch compartilhada.
- Quiser preservar o histórico do projeto.
- Uma alteração introduzir um erro.
- Precisar registrar formalmente a reversão de uma funcionalidade.

## 8. Cuidados importantes

- O `git revert` cria um novo commit, não apaga o commit original.
- Antes de executar o comando, confira se selecionou o commit correto.
- Podem ocorrer conflitos durante a reversão.
- Se houver conflitos, será necessário resolvê-los antes de concluir a operação.
- A reversão de um commit de merge exige atenção especial, pois pode precisar da opção `-m` para indicar o commit principal.

## 9. Diferença entre Git Reset e Git Revert

| Comando | Função |
|---|---|
| `git reset` | Move a branch para outro commit e pode modificar a área de preparação e os arquivos |
| `git revert` | Cria um novo commit para desfazer alterações de um commit anterior |

A principal diferença é que o `git reset` pode alterar o histórico da branch, enquanto o `git revert` preserva os commits existentes e registra a reversão.

## 10. Resumo

| Comando | Função |
|---|---|
| `git revert HEAD` | Desfaz as alterações do último commit |
| `git revert hash` | Desfaz as alterações de um commit específico |
| `git revert --no-commit hash` | Aplica a reversão sem criar automaticamente um novo commit |

**Lembre-se:** o `git revert` é uma forma segura de desfazer alterações mantendo o histórico do projeto, especialmente quando os commits já foram compartilhados com outras pessoas.
