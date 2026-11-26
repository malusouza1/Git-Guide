
# Conventional Commits

## 1. O que é Conventional Commits?

Conventional Commits é uma convenção utilizada para padronizar as mensagens de commits em projetos de desenvolvimento.

A proposta é utilizar uma estrutura organizada para identificar rapidamente o tipo de alteração realizada em cada commit.

Em vez de escrever mensagens genéricas, como "alterações" ou "atualização", utilizamos palavras-chave que descrevem o objetivo da mudança.

## 2. Para que serve?

O Conventional Commits serve para:

- Padronizar as mensagens de commits.
- Facilitar a leitura do histórico do projeto.
- Identificar rapidamente o tipo de alteração realizada.
- Melhorar a comunicação entre desenvolvedores.
- Facilitar a geração automática de changelogs.
- Ajudar na organização das versões do projeto.

## 3. Sintaxe básica

A estrutura mais comum é:

```text
tipo(escopo opcional): descrição
```

Exemplo:

```bash
git commit -m "feat: adiciona tela de login"
```

Nesse exemplo:

- `feat`: indica o tipo de alteração.
- `adiciona tela de login`: descreve o que foi realizado.

O escopo é opcional e serve para indicar a parte do projeto afetada.

Exemplo:

```bash
git commit -m "fix(login): corrige validação de senha"
```

Nesse caso, `login` é o escopo da alteração.

## 4. Principais tipos de commit

| Tipo | Significado | Quando utilizar |
|---|---|---|
| `feat` | Nova funcionalidade | Quando adicionar um recurso |
| `fix` | Correção de erro | Quando corrigir um bug |
| `docs` | Documentação | Quando modificar arquivos de documentação |
| `style` | Formatação | Quando alterar formatação sem modificar a lógica |
| `refactor` | Refatoração | Quando melhorar o código sem alterar seu comportamento externo |
| `test` | Testes | Quando adicionar ou modificar testes |
| `chore` | Tarefas gerais | Quando realizar manutenção ou configuração |
| `perf` | Performance | Quando melhorar o desempenho |
| `build` | Sistema de build | Quando alterar ferramentas ou dependências de build |
| `ci` | Integração contínua | Quando modificar configurações de CI/CD |

## 5. Exemplos práticos

### Adicionar uma funcionalidade

```bash
git commit -m "feat: adiciona cadastro de usuários"
```

Utilizado quando uma nova funcionalidade é implementada.

### Corrigir um erro

```bash
git commit -m "fix: corrige erro no formulário"
```

Utilizado quando um problema existente é corrigido.

### Atualizar documentação

```bash
git commit -m "docs: atualiza README"
```

Utilizado quando arquivos de documentação são modificados.

### Adicionar testes

```bash
git commit -m "test: adiciona testes de login"
```

Utilizado quando novos testes são criados ou os existentes são modificados.

### Refatorar código

```bash
git commit -m "refactor: simplifica validação de dados"
```

Utilizado quando a estrutura interna do código é melhorada sem alterar seu comportamento externo.

### Melhorar desempenho

```bash
git commit -m "perf: otimiza consulta ao banco de dados"
```

Utilizado quando uma alteração melhora a performance da aplicação.

## 6. Como indicar uma alteração que quebra compatibilidade?

Quando uma alteração introduz uma mudança incompatível com versões anteriores, podemos utilizar `!` após o tipo ou escopo.

Exemplo:

```bash
git commit -m "feat!: altera estrutura da API"
```

Também é possível explicar a mudança no corpo da mensagem:

```text
feat!: altera estrutura da API

BREAKING CHANGE: o endpoint antigo foi removido.
```

A expressão `BREAKING CHANGE` indica que a alteração pode exigir adaptações de quem utiliza o projeto.

## 7. Exemplo de fluxo completo

Imagine que você está desenvolvendo uma aplicação e adicionou uma nova funcionalidade.

Primeiro, prepare os arquivos:

```bash
git add .
```

Depois, crie o commit seguindo a convenção:

```bash
git commit -m "feat: adiciona autenticação de usuários"
```

Por último, envie as alterações ao GitHub:

```bash
git push
```

Assim, o histórico do projeto fica mais organizado e fácil de entender.

## 8. Boas práticas

- Utilize mensagens curtas e objetivas.
- Escreva a descrição indicando o que foi realizado.
- Utilize o tipo correto para cada alteração.
- Evite mensagens genéricas, como "mudanças" ou "atualização".
- Não misture várias alterações sem relação no mesmo commit.
- Mantenha um padrão consistente em todo o projeto.
- Utilize o escopo quando ele ajudar a identificar a área afetada.

## 9. Quando utilizar?

O Conventional Commits é especialmente útil quando:

- Trabalhar em projetos com outras pessoas.
- Desenvolver aplicações com várias funcionalidades.
- Precisar manter um histórico organizado.
- Participar de equipes que utilizam Git e GitHub.
- Trabalhar com processos automatizados de versionamento e publicação.

## 10. Resumo

| Prefixo | Utilização |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de erro |
| `docs` | Documentação |
| `style` | Formatação |
| `refactor` | Refatoração |
| `test` | Testes |
| `chore` | Manutenção geral |
| `perf` | Melhoria de desempenho |
| `build` | Configuração de build |
| `ci` | Integração contínua |

**Lembre-se:** Conventional Commits não é um comando do Git, mas uma convenção de escrita que ajuda a manter o histórico de alterações organizado e padronizado.
