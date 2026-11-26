
# Erro: No Upstream Branch

## 1. O que significa esse erro?

A mensagem:

```text
fatal: The current branch main has no upstream branch.
```

significa que a branch local atual não possui uma branch remota configurada como referência de acompanhamento.

Em outras palavras, o Git não sabe automaticamente para qual branch remota deve enviar ou de qual branch deve buscar atualizações.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- A branch foi criada localmente e ainda não foi enviada ao GitHub.
- O primeiro `git push` foi executado sem configurar o acompanhamento remoto.
- A branch não possui uma associação com uma branch remota.
- Você criou uma nova branch e ainda não configurou seu upstream.
- O repositório foi configurado recentemente.

## 3. Como identificar o problema?

Verifique a branch atual:

```bash
git branch
```

Depois, consulte as informações de acompanhamento:

```bash
git branch -vv
```

Se a branch não apresentar uma referência entre colchetes, como `[origin/main]`, pode ser que ela ainda não tenha um upstream configurado.

## 4. Como resolver?

### Solução 1: configurar o upstream durante o primeiro push

Execute:

```bash
git push --set-upstream origin main
```

Também é possível utilizar a versão abreviada:

```bash
git push -u origin main
```

Esse comando realiza duas operações:

- Envia a branch local `main` para o repositório remoto `origin`.
- Configura `origin/main` como referência de acompanhamento da branch local.

Depois disso, normalmente será possível utilizar apenas:

```bash
git push
```

E:

```bash
git pull
```

### Solução 2: configurar o upstream de uma branch existente

Se a branch já foi enviada ao GitHub, mas ainda não possui acompanhamento configurado, utilize:

```bash
git branch --set-upstream-to=origin/main main
```

Esse comando associa a branch local `main` à branch remota `origin/main`.

Depois, verifique:

```bash
git branch -vv
```

### Solução 3: verificar se a branch remota existe

Antes de configurar o upstream, atualize as referências remotas:

```bash
git fetch origin
```

Depois, consulte as branches:

```bash
git branch -r
```

Se `origin/main` não aparecer, verifique se a branch existe no GitHub e se o nome está correto.

## 5. Exemplo prático

Imagine que você criou uma nova branch:

```bash
git switch -c feature/login
```

Depois, realizou alterações e criou um commit:

```bash
git add .
git commit -m "Adiciona funcionalidade de login"
```

Ao executar:

```bash
git push
```

O Git apresenta:

```text
fatal: The current branch feature/login has no upstream branch.
```

Isso acontece porque a branch ainda não possui uma referência remota configurada.

Para resolver:

```bash
git push -u origin feature/login
```

Agora a branch será enviada ao GitHub e terá seu upstream configurado.

Nos próximos envios, basta executar:

```bash
git push
```

## 6. Cuidados importantes

- Verifique se o nome da branch está correto.
- Confirme se o remoto `origin` está configurado.
- Utilize `git branch -vv` para consultar o acompanhamento das branches.
- O upstream não é a mesma coisa que a existência de um repositório remoto.
- O parâmetro `-u` configura o acompanhamento para os próximos comandos.
- Se a branch remota não existir, o primeiro `git push -u` poderá criá-la, desde que você tenha permissão de escrita.

## 7. Quando utilizar?

Este procedimento é útil quando:

- O Git informa que a branch atual não possui upstream.
- Você criou uma branch nova.
- Está realizando o primeiro push de uma branch.
- O Git não sabe automaticamente para qual branch remota enviar as alterações.
- Você deseja configurar o acompanhamento entre uma branch local e uma remota.

## 8. Resumo

| Comando | Função |
|---|---|
| `git branch` | Lista as branches locais |
| `git branch -vv` | Mostra as branches e suas referências de acompanhamento |
| `git push -u origin main` | Envia a branch e configura o upstream |
| `git push --set-upstream origin main` | Faz o mesmo que `git push -u` |
| `git branch --set-upstream-to=origin/main main` | Configura o upstream de uma branch existente |
| `git fetch origin` | Atualiza as referências do remoto |
| `git branch -r` | Lista as branches remotas |

**Lembre-se:** o erro `No Upstream Branch` acontece quando uma branch local não possui uma referência remota de acompanhamento. Na maioria dos casos, `git push -u origin nome-da-branch` resolve o problema.
