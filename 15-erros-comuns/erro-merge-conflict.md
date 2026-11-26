
# Erro: Merge Conflict

## 1. O que significa esse erro?

Um Merge Conflict (conflito de merge) acontece quando o Git não consegue integrar automaticamente alterações realizadas em diferentes branches.

Isso geralmente ocorre quando duas alterações modificam a mesma parte de um arquivo e o Git não consegue determinar qual versão deve ser mantida.

Quando isso acontece, o Git interrompe a integração e solicita que o usuário resolva o conflito manualmente.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- Duas branches modificaram a mesma linha de um arquivo.
- Uma branch alterou um trecho enquanto outra removeu esse mesmo trecho.
- Diferentes desenvolvedores modificaram a mesma funcionalidade.
- Uma branch ficou desatualizada enquanto outras alterações foram realizadas.

## 3. Como identificar um conflito?

Quando ocorre um conflito durante um merge, o Git apresenta uma mensagem semelhante a:

```text
CONFLICT (content): Merge conflict in arquivo.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Para verificar quais arquivos possuem conflitos, utilize:

```bash
git status
```

O resultado poderá apresentar:

```text
Unmerged paths:
  both modified: arquivo.txt
```

Isso indica que o arquivo precisa de resolução manual.

## 4. Como resolver um Merge Conflict?

### Etapa 1: identificar os arquivos em conflito

Execute:

```bash
git status
```

Verifique quais arquivos aparecem como não mesclados (unmerged).

### Etapa 2: abrir o arquivo em conflito

O Git insere marcadores especiais no arquivo para indicar as alterações conflitantes.

Exemplo:

```text
<<<<<<< HEAD
console.log("Versão da branch main");
=======
console.log("Versão da branch feature");
>>>>>>> feature
```

Esses marcadores indicam:

- `<<<<<<< HEAD`: início das alterações da branch atual.
- `=======`: separação entre as duas versões.
- `>>>>>>> feature`: final das alterações da outra branch.

### Etapa 3: escolher como resolver

É necessário analisar as duas versões e decidir qual conteúdo deverá permanecer.

Você pode:

- Manter a versão da branch atual.
- Manter a versão da outra branch.
- Combinar as duas alterações.
- Escrever uma nova solução.

Exemplo de resultado após a resolução:

```javascript
console.log("Versão final combinada");
```

Os marcadores de conflito devem ser removidos.

### Etapa 4: salvar o arquivo

Depois de resolver o conflito, salve o arquivo modificado.

No VS Code, também é possível utilizar as opções de resolução que aparecem no editor, como:

- Accept Current Change.
- Accept Incoming Change.
- Accept Both Changes.
- Compare Changes.

Analise o resultado antes de aceitar uma opção.

### Etapa 5: preparar o arquivo corrigido

Depois de resolver todos os conflitos, execute:

```bash
git add .
```

Esse comando informa ao Git que os conflitos foram resolvidos nos arquivos preparados.

### Etapa 6: concluir o merge

Finalize a integração criando um commit:

```bash
git commit
```

O Git abrirá o editor de mensagem de commit, caso não tenha sido fornecida uma mensagem previamente.

Depois de concluir o commit, o merge estará finalizado.

## 5. Exemplo prático

Imagine que você possui duas branches:

```text
main
feature/login
```

Na branch `main`, um arquivo contém:

```javascript
const mensagem = "Bem-vindo";
```

Na branch `feature/login`, o mesmo trecho foi alterado para:

```javascript
const mensagem = "Acesse sua conta";
```

Ao tentar integrar a branch de funcionalidade:

```bash
git switch main
git merge feature/login
```

O Git pode identificar um conflito porque as duas branches modificaram a mesma linha.

Para resolver:

1. Abra o arquivo indicado pelo Git.
2. Analise as duas versões.
3. Escolha ou combine as alterações.
4. Remova os marcadores de conflito.
5. Salve o arquivo.

Depois execute:

```bash
git add .
git commit
```

Agora o merge estará concluído.

## 6. Como cancelar um merge com conflito?

Se você iniciou um merge e decidiu cancelar a operação antes de concluí-la, utilize:

```bash
git merge --abort
```

Esse comando tenta retornar o repositório ao estado anterior ao início do merge.

Antes de utilizá-lo, tenha cuidado com alterações locais que já existiam antes da operação.

## 7. Cuidados importantes

- Nunca remova os marcadores sem analisar as alterações.
- Não escolha uma versão automaticamente sem verificar seu conteúdo.
- Confira se todos os arquivos em conflito foram resolvidos.
- Execute `git status` para verificar se ainda existem conflitos.
- Teste o projeto depois da resolução.
- Evite cancelar um merge sem verificar se existem alterações locais que precisam ser preservadas.

## 8. Resumo

| Comando ou marcador | Função |
|---|---|
| `git status` | Identifica arquivos em conflito |
| `<<<<<<< HEAD` | Indica o início da versão atual |
| `=======` | Separa as versões conflitantes |
| `>>>>>>> branch` | Indica o final da outra versão |
| `git add .` | Prepara os arquivos após a resolução |
| `git commit` | Finaliza o merge |
| `git merge --abort` | Cancela o merge em andamento |

**Lembre-se:** um Merge Conflict não significa que o projeto foi danificado. Significa que o Git precisa de uma decisão humana para combinar alterações que não conseguiu integrar automaticamente.
