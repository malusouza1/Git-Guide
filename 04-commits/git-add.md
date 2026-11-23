# Git Add

## 1. O que é?

O `git add` é o comando utilizado para adicionar arquivos à área de preparação do Git, conhecida como *Staging Area*.

Essa área funciona como uma etapa intermediária entre a modificação dos arquivos e a criação de um commit.

## 2. Para que serve?

Permite selecionar quais arquivos ou alterações serão incluídos no próximo commit.

## 3. Sintaxe

Adicionar um arquivo específico:

```bash
git add nome-do-arquivo
```

Adicionar todos os arquivos modificados e novos:

```bash
git add .
```

## 4. Como funciona?

O Git utiliza três etapas principais no processo de versionamento:

1. **Working Directory:** local onde os arquivos são criados e modificados.
2. **Staging Area:** área onde selecionamos as alterações que entrarão no próximo commit.
3. **Repository:** local onde os commits são registrados.

O comando `git add` transfere as alterações selecionadas do Working Directory para a Staging Area.

## 5. Exemplos práticos

Adicionar um arquivo específico:

```bash
git add README.md
```

Adicionar todos os arquivos modificados e novos:

```bash
git add .
```

Adicionar todos os arquivos de uma pasta:

```bash
git add nome-da-pasta/
```

## 6. Como verificar se funcionou?

Depois de executar o comando, utilize:

```bash
git status
```

Os arquivos adicionados à Staging Area aparecerão na seção:

```text
Changes to be committed
```

Isso significa que estão preparados para entrar no próximo commit.

## 7. Quando utilizar?

- Depois de criar um arquivo.
- Depois de modificar um arquivo existente.
- Antes de executar `git commit`.
- Quando quiser selecionar quais alterações serão registradas.

## 8. Cuidados importantes

- `git add` não cria um commit.
- `git add` não envia arquivos para o GitHub.
- É possível adicionar arquivos individualmente.
- O comando `git add .` adiciona todas as alterações elegíveis dentro do diretório atual e seus subdiretórios.
- Sempre utilize `git status` para conferir o que foi preparado.

## 9. Resumo

`git add` = adiciona alterações à Staging Area, preparando-as para o próximo commit.