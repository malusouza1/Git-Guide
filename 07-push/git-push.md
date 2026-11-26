
# Git Push

## 1. O que é o Git Push?

O comando `git push` envia os commits realizados no repositório local para um repositório remoto, como o GitHub.

Ele permite atualizar o projeto online com as alterações feitas no computador.

## 2. Para que serve?

O `git push` é utilizado para:

- Enviar novos commits para o GitHub.
- Atualizar o repositório remoto.
- Compartilhar alterações com outros desenvolvedores.
- Publicar o progresso do projeto.

## 3. Sintaxe básica

```bash
git push
```

Envia os commits locais para o repositório remoto configurado, utilizando a branch que já possui uma conexão de rastreamento.

## 4. Principais variações

### Enviar uma branch específica

```bash
git push origin nome-da-branch
```

Envia os commits da branch informada para o repositório remoto chamado `origin`.

### Configurar o primeiro envio da branch

```bash
git push -u origin main
```

Envia a branch `main` para o GitHub e configura a conexão de rastreamento.

A opção `-u` é uma abreviação de `--set-upstream`.

Depois dessa configuração, normalmente será possível utilizar apenas:

```bash
git push
```

### Enviar todas as branches

```bash
git push --all origin
```

Envia todas as branches locais para o repositório remoto `origin`.

## 5. Exemplo prático

Imagine que você modificou um arquivo chamado `README.md` e deseja atualizar o projeto no GitHub.

Primeiro, adicione as alterações:

```bash
git add .
```

Depois, crie um commit:

```bash
git commit -m "Atualiza documentação do projeto"
```

Por último, envie as alterações:

```bash
git push
```

Após a execução, os commits serão enviados ao repositório remoto.

## 6. Quando utilizar?

Utilize o `git push` quando:

- Finalizar uma etapa do desenvolvimento.
- Criar um novo commit.
- Precisar atualizar o GitHub.
- Compartilhar suas alterações com outros colaboradores.

## 7. Cuidados importantes

- O `git push` envia commits, não arquivos que ainda não foram commitados.
- Antes de enviar alterações, confira se está na branch correta.
- Se houver alterações remotas que ainda não estão no seu repositório local, o envio poderá ser rejeitado.
- Evite utilizar `git push --force` sem entender os riscos, pois ele pode sobrescrever o histórico remoto.

## 8. Erros comuns

### Erro: No upstream branch

Mensagem:

```bash
fatal: The current branch main has no upstream branch.
```

Significa que a branch local ainda não está vinculada a uma branch remota.

Solução:

```bash
git push -u origin main
```

### Erro: Rejected

O envio pode ser rejeitado quando o repositório remoto possui commits que ainda não estão presentes localmente.

Uma solução comum é atualizar primeiro o repositório local:

```bash
git pull
```

Depois, tente novamente:

```bash
git push
```

## 9. Resumo

| Comando | Função |
|---|---|
| `git push` | Envia commits para o repositório remoto |
| `git push origin main` | Envia a branch main |
| `git push -u origin main` | Envia e configura o rastreamento |
| `git push --all origin` | Envia todas as branches locais |

**Lembre-se:** o `git push` é responsável por enviar os commits locais para o repositório remoto, atualizando o projeto no GitHub.
