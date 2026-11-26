
# Workflow com Branches

## 1. O que é um workflow com branches?

Um workflow com branches é uma forma organizada de trabalhar com Git utilizando diferentes ramificações do projeto.

Em vez de desenvolver todas as funcionalidades diretamente na branch principal (`main`), criamos branches separadas para trabalhar em novas funcionalidades, correções de erros ou melhorias.

Depois de concluir e testar as alterações, elas podem ser integradas à branch principal.

## 2. Para que serve?

Esse fluxo de trabalho serve para:

- Desenvolver funcionalidades sem modificar diretamente a branch principal.
- Separar diferentes tarefas e alterações.
- Facilitar o trabalho em equipe.
- Evitar que código incompleto seja integrado à versão principal.
- Organizar correções e melhorias.
- Facilitar a revisão das alterações antes da integração.

## 3. Estrutura básica

Um exemplo de organização pode ser:

```text
main
 |
 |------ feature/login
 |
 |------ feature/cadastro
 |
 |------ fix/erro-login
```

Nesse exemplo:

- `main`: branch principal do projeto.
- `feature/login`: branch para desenvolver a funcionalidade de login.
- `feature/cadastro`: branch para desenvolver o cadastro.
- `fix/erro-login`: branch para corrigir um problema no login.

Cada branch permite trabalhar em uma tarefa separadamente.

## 4. Principais comandos

### Verificar as branches existentes

```bash
git branch
```

Lista as branches locais do repositório.

### Criar uma nova branch

```bash
git branch nome-da-branch
```

Cria uma nova branch sem mudar automaticamente para ela.

### Criar e mudar para uma nova branch

```bash
git switch -c nome-da-branch
```

Cria uma branch e muda imediatamente para ela.

### Mudar de branch

```bash
git switch nome-da-branch
```

Alterna para a branch indicada.

### Registrar alterações

```bash
git add .
git commit -m "feat: adiciona nova funcionalidade"
```

Prepara e registra as alterações na branch atual.

### Enviar uma branch para o GitHub

```bash
git push -u origin nome-da-branch
```

Envia a branch para o repositório remoto e configura o acompanhamento da branch remota.

### Integrar uma branch à main

Primeiro, mude para a branch principal:

```bash
git switch main
```

Depois, integre a branch de desenvolvimento:

```bash
git merge nome-da-branch
```

Esse comando tenta integrar os commits da branch indicada à branch atual.

## 5. Exemplo prático completo

Imagine que você está desenvolvendo um sistema e precisa criar uma funcionalidade de login.

Em vez de trabalhar diretamente na `main`, você cria uma branch específica.

**Etapa 1: verificar a branch atual**

```bash
git branch
```

**Etapa 2: atualizar a branch principal**

```bash
git switch main
git pull
```

**Etapa 3: criar uma branch para a funcionalidade**

```bash
git switch -c feature/login
```

**Etapa 4: desenvolver a funcionalidade**

Realize as alterações necessárias nos arquivos do projeto.

**Etapa 5: preparar as alterações**

```bash
git add .
```

**Etapa 6: criar um commit**

```bash
git commit -m "feat: adiciona funcionalidade de login"
```

**Etapa 7: enviar a branch ao GitHub**

```bash
git push -u origin feature/login
```

**Etapa 8: revisar e integrar as alterações**

Em um fluxo de equipe, normalmente é aberta uma Pull Request no GitHub para revisar as alterações antes de integrá-las à `main`.

Depois da aprovação, a branch pode ser integrada.

## 6. O que é uma convenção de nomenclatura de branches?

É uma forma padronizada de nomear branches para facilitar a identificação das tarefas.

Alguns exemplos:

| Prefixo | Utilização | Exemplo |
|---|---|---|
| `feature/` | Nova funcionalidade | `feature/login` |
| `fix/` | Correção de erro | `fix/erro-login` |
| `hotfix/` | Correção urgente | `hotfix/erro-producao` |
| `docs/` | Documentação | `docs/atualiza-readme` |
| `refactor/` | Refatoração | `refactor/organiza-codigo` |
| `test/` | Testes | `test/testes-login` |

Esses prefixos são convenções de organização, não palavras obrigatórias do Git.

## 7. Quando utilizar?

Utilize workflows com branches quando:

- Desenvolver novas funcionalidades.
- Corrigir problemas em um projeto.
- Trabalhar em equipe.
- Precisar revisar alterações antes de integrá-las.
- Quiser manter a branch principal mais estável.
- Trabalhar em projetos que possuem várias tarefas simultâneas.

## 8. Cuidados importantes

- Evite desenvolver funcionalidades diretamente na `main` quando o projeto exigir isolamento das alterações.
- Utilize nomes claros e objetivos para as branches.
- Atualize sua branch com as alterações da principal quando necessário.
- Faça commits frequentes e com mensagens descritivas.
- Teste as alterações antes de integrá-las.
- Verifique se existem conflitos durante o merge.
- Evite manter branches antigas sem necessidade.
- Não exclua uma branch antes de confirmar que suas alterações foram integradas ou preservadas.

## 9. Resumo

| Comando | Função |
|---|---|
| `git branch` | Lista as branches locais |
| `git branch nome` | Cria uma branch |
| `git switch -c nome` | Cria e acessa uma branch |
| `git switch nome` | Alterna entre branches |
| `git add .` | Prepara as alterações |
| `git commit -m "Mensagem"` | Registra as alterações |
| `git push -u origin nome` | Envia uma branch ao GitHub |
| `git merge nome` | Integra uma branch à atual |

**Lembre-se:** trabalhar com branches permite desenvolver funcionalidades e corrigir problemas de forma isolada, mantendo a branch principal mais organizada e facilitando a colaboração.
