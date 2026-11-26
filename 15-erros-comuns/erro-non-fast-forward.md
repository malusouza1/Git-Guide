
# Erro: Non-Fast-Forward

## 1. O que significa esse erro?

A mensagem:

```text
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/usuario/repositorio.git'
```

significa que o Git recusou o envio dos commits locais porque a branch remota possui alterações que ainda não estão presentes na branch local.

Em outras palavras, o histórico remoto avançou e o Git não permite que o envio sobrescreva esse histórico automaticamente.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- Alguém realizou um commit diretamente no GitHub.
- O README.md foi criado diretamente no repositório remoto.
- Outro computador enviou alterações para a mesma branch.
- Você está trabalhando com uma versão desatualizada do repositório.
- Existem commits remotos que ainda não foram integrados localmente.

## 3. Como identificar o problema?

O erro geralmente aparece ao executar:

```bash
git push origin main
```

O Git apresenta uma mensagem semelhante a:

```text
! [rejected] main -> main (non-fast-forward)
```

Para investigar, verifique o estado do repositório:

```bash
git status
```

Depois, atualize as referências remotas:

```bash
git fetch origin
```

Consulte as diferenças entre a branch local e a remota:

```bash
git log --oneline --graph --all
```

Esse comando apresenta o histórico de commits e ajuda a identificar divergências.

## 4. Como resolver?

### Solução 1: integrar as alterações remotas utilizando merge

Se você deseja preservar o histórico e integrar as alterações remotas, execute:

```bash
git pull origin main
```

O Git buscará as alterações remotas e tentará integrá-las à branch local.

Se ocorrerem conflitos:

1. Verifique os arquivos indicados pelo Git.
2. Resolva os conflitos manualmente.
3. Salve os arquivos.
4. Prepare as alterações:

```bash
git add .
```

5. Finalize o merge:

```bash
git commit
```

Depois, envie novamente:

```bash
git push origin main
```

### Solução 2: integrar as alterações utilizando rebase

Outra possibilidade é utilizar:

```bash
git pull --rebase origin main
```

Nesse processo, o Git busca os commits remotos e reaplica seus commits locais sobre o histórico atualizado.

Se ocorrerem conflitos:

1. Abra os arquivos indicados.
2. Resolva os conflitos.
3. Salve os arquivos.
4. Prepare as alterações:

```bash
git add .
```

5. Continue o rebase:

```bash
git rebase --continue
```

Se necessário, você pode cancelar a operação:

```bash
git rebase --abort
```

Depois que o rebase terminar, envie:

```bash
git push origin main
```

O rebase pode alterar os identificadores dos commits locais. Por isso, tenha cuidado se esses commits já foram compartilhados com outras pessoas.

## 5. Exemplo prático

Imagine que você possui um repositório local e realiza algumas alterações.

Enquanto isso, outra pessoa atualiza o README.md diretamente pelo GitHub.

Agora existem commits diferentes nos históricos local e remoto.

Você tenta executar:

```bash
git push origin main
```

O Git apresenta:

```text
! [rejected] main -> main (non-fast-forward)
```

Para resolver, primeiro integre as alterações remotas:

```bash
git pull --rebase origin main
```

Depois, envie suas alterações:

```bash
git push origin main
```

Agora o Git poderá realizar o envio, desde que não existam novas divergências ou outros problemas.

## 6. Cuidados importantes

- Não utilize `git push --force` como primeira solução.
- Antes de integrar alterações, verifique o estado do repositório.
- Faça um backup de arquivos importantes quando necessário.
- Resolva todos os conflitos antes de continuar.
- Não execute `git reset --hard` sem compreender as consequências.
- Evite reescrever históricos de commits que já foram compartilhados.
- Em projetos colaborativos, mantenha comunicação com os demais desenvolvedores.

## 7. Quando utilizar?

Este procedimento é útil quando:

- O comando `git push` apresenta `non-fast-forward`.
- O repositório remoto possui commits que ainda não estão no computador.
- Outra pessoa atualizou a mesma branch.
- Você criou arquivos diretamente pelo GitHub.
- O histórico local e remoto precisa ser sincronizado antes do envio.

## 8. Resumo

| Comando | Função |
|---|---|
| `git status` | Verifica o estado do repositório |
| `git fetch origin` | Busca atualizações remotas sem integrá-las |
| `git log --oneline --graph --all` | Visualiza o histórico de commits |
| `git pull origin main` | Busca e integra alterações remotas utilizando merge |
| `git pull --rebase origin main` | Busca alterações e reaplica os commits locais sobre o histórico remoto |
| `git add .` | Prepara as alterações |
| `git rebase --continue` | Continua um rebase após a resolução de conflitos |
| `git rebase --abort` | Cancela o rebase atual |
| `git push origin main` | Envia os commits para o GitHub |

**Lembre-se:** o erro `Non-Fast-Forward` acontece quando o histórico remoto possui alterações que sua branch local ainda não incorporou. A solução normalmente é integrar essas alterações antes de realizar um novo `push`.
