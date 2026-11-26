
# Fluxo Básico de Trabalho com Git e GitHub

## 1. O que é um fluxo de trabalho?

Um fluxo de trabalho (workflow) é uma sequência organizada de etapas utilizadas para desenvolver um projeto, controlar alterações e compartilhar o código com outras pessoas.

Com Git e GitHub, é possível trabalhar localmente, registrar alterações e sincronizar o projeto com um repositório remoto.

## 2. Para que serve?

O fluxo básico de trabalho com Git e GitHub serve para:

- Organizar o desenvolvimento de projetos.
- Registrar alterações realizadas nos arquivos.
- Manter um histórico das modificações.
- Compartilhar o projeto no GitHub.
- Atualizar o repositório remoto.
- Facilitar o trabalho em equipe.

## 3. Etapas do fluxo básico

O fluxo mais comum para atualizar um projeto já conectado ao GitHub é:

1. Verificar o estado do repositório.
2. Atualizar os arquivos do projeto.
3. Preparar as alterações.
4. Criar um commit.
5. Enviar as alterações ao GitHub.

## 4. Principais comandos

### Verificar o estado do repositório

```bash
git status
```

Mostra quais arquivos foram modificados, adicionados ou removidos.

### Atualizar o projeto com alterações remotas

```bash
git pull
```

Busca e integra as alterações do repositório remoto à branch atual.

É recomendado verificar se existem atualizações remotas antes de começar a trabalhar, especialmente em projetos compartilhados.

### Preparar as alterações

```bash
git add .
```

Adiciona todas as alterações da pasta atual e de suas subpastas à área de preparação (staging area).

Também é possível adicionar um arquivo específico:

```bash
git add nome-do-arquivo.md
```

### Criar um commit

```bash
git commit -m "Descrição das alterações"
```

Registra as alterações preparadas no histórico local do Git.

A mensagem deve explicar de forma objetiva o que foi realizado.

### Enviar as alterações ao GitHub

```bash
git push
```

Envia os commits locais para o repositório remoto, desde que a branch atual esteja configurada para acompanhar uma branch remota.

## 5. Exemplo prático completo

Imagine que você está desenvolvendo um projeto e modificou alguns arquivos.

Primeiro, verifique o estado do repositório:

```bash
git status
```

Depois, atualize sua branch com possíveis alterações remotas:

```bash
git pull
```

Prepare os arquivos modificados:

```bash
git add .
```

Registre as alterações:

```bash
git commit -m "Atualiza documentação do projeto"
```

Por último, envie o commit ao GitHub:

```bash
git push
```

Esse é o fluxo básico utilizado para registrar e compartilhar alterações.

## 6. Representação do fluxo

```text
Alterar arquivos do projeto
          |
          v
      git status
          |
          v
       git pull
          |
          v
       git add .
          |
          v
 git commit -m "Mensagem"
          |
          v
       git push
          |
          v
 Repositório atualizado no GitHub
```

## 7. Quando utilizar?

Esse fluxo pode ser utilizado quando:

- Estiver desenvolvendo um projeto individual.
- Precisar atualizar um repositório no GitHub.
- Estiver documentando seu aprendizado.
- Trabalhar em projetos compartilhados.
- Precisar manter um histórico organizado das alterações.

## 8. Cuidados importantes

- Confira o resultado de `git status` antes de preparar as alterações.
- Evite criar commits com mensagens genéricas, como "alterações" ou "teste".
- Verifique se os arquivos adicionados ao commit são realmente os desejados.
- Não utilize `git push` antes de criar um commit, pois ele envia commits, não alterações ainda não registradas.
- Em projetos compartilhados, sincronize as alterações remotas para reduzir o risco de conflitos.
- Se o `git pull` apresentar conflitos, resolva-os antes de continuar.
- Não envie senhas, tokens ou informações confidenciais para o GitHub.

## 9. Resumo

| Comando | Função |
|---|---|
| `git status` | Verifica o estado do repositório |
| `git pull` | Busca e integra alterações remotas |
| `git add .` | Prepara todas as alterações |
| `git add arquivo` | Prepara um arquivo específico |
| `git commit -m "Mensagem"` | Registra as alterações |
| `git push` | Envia os commits ao GitHub |

**Lembre-se:** o fluxo básico é verificar, sincronizar, preparar, registrar e enviar as alterações. Cada comando possui uma função específica dentro do processo de desenvolvimento.
