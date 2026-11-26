
# Git Pull

## 1. O que é o Git Pull?

O comando `git pull` busca as alterações existentes no repositório remoto e integra essas alterações à branch local atual.

Ele é utilizado para manter o projeto local atualizado em relação ao GitHub.

## 2. Para que serve?

O `git pull` é utilizado para:

- Baixar alterações feitas no GitHub.
- Atualizar a branch local.
- Receber commits enviados por outros colaboradores.
- Sincronizar o repositório local com o remoto.

## 3. Sintaxe básica

```bash
git pull
```

Busca as alterações do repositório remoto configurado e tenta integrá-las à branch atual.

## 4. Principais variações

### Informar o repositório e a branch

```bash
git pull origin main
```

Busca as alterações da branch `main` do repositório remoto `origin` e integra ao trabalho local.

### Utilizar rebase durante a integração

```bash
git pull --rebase
```

Busca as alterações remotas e reaplica os commits locais que ainda não foram enviados, colocando-os depois dos commits recebidos.

Essa opção pode manter um histórico mais linear.

### Buscar sem integrar automaticamente

```bash
git pull --no-rebase
```

Busca as alterações remotas e utiliza merge para integrá-las à branch local.

## 5. Como funciona o Git Pull?

O `git pull` combina duas operações:

1. `git fetch`: busca as atualizações do repositório remoto.
2. `git merge`: integra as atualizações à branch local.

Por padrão, essa integração é feita por merge, mas o comportamento pode ser alterado por configurações ou opções, como `--rebase`.

## 6. Exemplo prático

Imagine que você esteja trabalhando em um projeto e outra pessoa tenha atualizado o arquivo `README.md` diretamente pelo GitHub.

Para receber essa atualização no seu computador, execute:

```bash
git pull
```

O Git buscará as alterações remotas e tentará integrá-las à sua branch atual.

Depois, você poderá continuar trabalhando com a versão atualizada do projeto.

## 7. Quando utilizar?

Utilize o `git pull` quando:

- Outra pessoa atualizar o repositório remoto.
- Você fizer alterações diretamente pelo GitHub.
- Começar a trabalhar em um projeto compartilhado.
- Precisar sincronizar seu computador com a versão mais recente do projeto.

## 8. Cuidados importantes

- Antes de executar o comando, confira em qual branch você está.
- Alterações locais não commitadas podem dificultar a integração.
- Se houver conflitos, será necessário resolvê-los antes de concluir a operação.
- O `git pull` não substitui o `git push`: cada comando possui uma finalidade diferente.

## 9. Diferença entre Git Pull e Git Push

| Comando | Função |
|---|---|
| `git pull` | Busca e integra alterações do repositório remoto |
| `git push` | Envia commits locais para o repositório remoto |

## 10. Resumo

O `git pull` mantém o repositório local atualizado, buscando alterações do repositório remoto e integrando-as à branch atual.

**Lembre-se:** o `git pull` traz atualizações do GitHub para o seu computador.
