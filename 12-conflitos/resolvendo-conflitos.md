
# Resolvendo Conflitos no Git

## 1. O que são conflitos no Git?

Um conflito acontece quando o Git não consegue integrar automaticamente alterações feitas em uma mesma parte de um arquivo.

Isso geralmente ocorre quando duas branches modificam as mesmas linhas de um arquivo de maneiras diferentes.

O Git interrompe a integração para que o desenvolvedor analise e escolha como as alterações devem ficar.

## 2. Por que os conflitos acontecem?

Os conflitos podem acontecer quando:

- Duas pessoas modificam as mesmas linhas de um arquivo.
- Uma branch altera um arquivo enquanto outra o exclui.
- Alterações diferentes são realizadas na mesma parte de um documento.
- Um `git merge`, `git pull` ou `git rebase` encontra modificações incompatíveis.

## 3. Como identificar um conflito?

Quando ocorre um conflito, o Git informa quais arquivos precisam de resolução.

Para verificar a situação do repositório, utilize:

```bash
git status
```

O resultado poderá indicar arquivos com conflitos, normalmente identificados como `both modified`.

No VS Code, os arquivos com conflitos também podem apresentar opções visuais para aceitar uma das versões ou combinar as alterações.

## 4. Como identificar as marcações de conflito?

Quando o Git encontra um conflito, ele pode inserir marcações diretamente no arquivo.

Exemplo:

```text
<<<<<<< HEAD
Texto da branch atual
=======
Texto da outra branch
>>>>>>> outra-branch
```

O significado de cada marcação:

- `<<<<<<< HEAD`: indica o início das alterações da versão atual.
- `=======`: separa as duas versões.
- `>>>>>>> outra-branch`: indica o final das alterações da outra branch.

Essas marcações são temporárias e precisam ser removidas durante a resolução.

## 5. Como resolver um conflito?

Imagine que duas branches modificaram a mesma linha de um arquivo.

Para resolver o conflito:

1. Execute `git status` para identificar os arquivos afetados.
2. Abra o arquivo que apresenta o conflito.
3. Analise as duas versões do conteúdo.
4. Escolha uma das versões ou combine as alterações.
5. Remova as marcações de conflito.
6. Salve o arquivo.
7. Adicione o arquivo resolvido à área de preparação.
8. Finalize a operação conforme o tipo de integração.

## 6. Opções disponíveis no VS Code

Durante a resolução de conflitos, o VS Code pode apresentar opções como:

### Accept Current Change

Aceita as alterações da branch atual.

### Accept Incoming Change

Aceita as alterações recebidas da outra branch.

### Accept Both Changes

Mantém as duas versões do conteúdo, permitindo organizá-las posteriormente.

### Compare Changes

Permite comparar as duas versões para decidir como resolver o conflito.

É importante revisar o resultado antes de salvar o arquivo.

## 7. Exemplo prático com Git Merge

Imagine que você esteja na branch `main` e queira integrar as alterações da branch `nova-funcionalidade`.

Primeiro, execute:

```bash
git switch main
```

Depois, tente realizar a integração:

```bash
git merge nova-funcionalidade
```

Se houver conflito, o Git interromperá o processo.

Verifique os arquivos afetados:

```bash
git status
```

Após resolver os conflitos e salvar os arquivos, adicione as alterações:

```bash
git add .
```

Finalize o merge:

```bash
git commit
```

O Git poderá abrir o editor para confirmar a mensagem do commit de merge.

## 8. Como resolver conflitos durante um Git Rebase?

Durante um rebase, o Git pode interromper a operação quando encontrar um conflito.

Depois de resolver os arquivos, adicione as alterações:

```bash
git add .
```

Continue o rebase:

```bash
git rebase --continue
```

Se decidir cancelar o processo e retornar ao estado anterior ao início do rebase, utilize:

```bash
git rebase --abort
```

## 9. Como cancelar um Merge?

Se você iniciou um merge e encontrou conflitos, mas deseja cancelar a operação, utilize:

```bash
git merge --abort
```

Esse comando tenta retornar o repositório ao estado anterior ao início do merge.

## 10. Cuidados importantes

- Sempre analise as duas versões antes de resolver um conflito.
- Não remova as marcações sem decidir qual conteúdo deve permanecer.
- Verifique se o arquivo continua funcionando após a resolução.
- Execute os testes necessários antes de finalizar a integração.
- Evite aceitar automaticamente uma versão sem compreender as alterações.
- Antes de cancelar uma operação, verifique se existem modificações locais que precisam ser preservadas.

## 11. Resumo

| Comando ou opção | Função |
|---|---|
| `git status` | Identifica arquivos com conflitos |
| `git add .` | Marca os arquivos resolvidos como preparados |
| `git merge --abort` | Cancela um merge em andamento |
| `git rebase --continue` | Continua um rebase após resolver os conflitos |
| `git rebase --abort` | Cancela um rebase em andamento |
| `git commit` | Finaliza um merge após a resolução dos conflitos |

**Lembre-se:** conflitos fazem parte do trabalho com Git, principalmente em projetos colaborativos. O importante é analisar as alterações, escolher o conteúdo correto e verificar se a integração foi realizada corretamente.
