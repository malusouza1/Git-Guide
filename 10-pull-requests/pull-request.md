
# Pull Request (PR)

## 1. O que é um Pull Request?

Um Pull Request (PR) é uma solicitação para integrar alterações realizadas em uma branch a outra branch de um repositório.

É um recurso muito utilizado no GitHub para permitir que outros desenvolvedores analisem, discutam e aprovem alterações antes que elas sejam incorporadas ao projeto principal.

Apesar de utilizar Git, o Pull Request é um recurso oferecido por plataformas como GitHub, GitLab e Bitbucket, e não um comando nativo do Git.

## 2. Para que serve?

O Pull Request é utilizado para:

- Solicitar a integração de alterações entre branches.
- Permitir a revisão do código por outros desenvolvedores.
- Identificar erros antes de incorporar alterações.
- Discutir possíveis melhorias.
- Registrar decisões e comentários sobre o desenvolvimento.
- Organizar o trabalho em equipe.

## 3. Como funciona?

O fluxo básico de um Pull Request geralmente segue estas etapas:

1. Criar uma nova branch para desenvolver uma funcionalidade ou correção.
2. Realizar as alterações necessárias nos arquivos.
3. Criar commits com as modificações.
4. Enviar a branch para o repositório remoto utilizando `git push`.
5. Abrir um Pull Request na plataforma.
6. Aguardar a análise e revisão dos colaboradores.
7. Realizar ajustes, caso sejam solicitados.
8. Após a aprovação, integrar as alterações à branch de destino.

## 4. Exemplo prático

Imagine que você esteja trabalhando em um projeto e precise adicionar uma nova funcionalidade.

Primeiro, crie uma branch:

```bash
git switch -c nova-funcionalidade
```

Depois, realize as alterações nos arquivos e adicione os arquivos modificados:

```bash
git add .
```

Crie um commit:

```bash
git commit -m "Adiciona nova funcionalidade"
```

Envie a branch para o GitHub:

```bash
git push -u origin nova-funcionalidade
```

Agora, acesse o repositório no GitHub e selecione a opção para criar um Pull Request.

Informe:

- **Base:** branch que receberá as alterações, geralmente `main`.
- **Compare:** branch que contém as alterações, neste exemplo `nova-funcionalidade`.
- **Title:** título que descreve o objetivo do Pull Request.
- **Description:** explicação das alterações realizadas.

Depois, crie a solicitação para que ela possa ser analisada.

## 5. Principais elementos de um Pull Request

### Base branch

É a branch que receberá as alterações após a integração.

### Compare branch

É a branch que contém as modificações que estão sendo propostas.

### Review

É o processo de análise das alterações realizado por outros colaboradores.

### Approve

Indica que um revisor aprovou as alterações propostas.

### Merge Pull Request

É a ação que integra as alterações da branch de origem à branch de destino.

## 6. Tipos de integração

Ao concluir um Pull Request no GitHub, existem diferentes estratégias de integração.

### Create a merge commit

Cria um commit de merge para integrar as alterações, preservando o histórico das branches.

### Squash and merge

Agrupa os commits da branch em um único commit antes de integrá-los à branch de destino.

### Rebase and merge

Reaplica os commits da branch sobre a branch de destino, criando um histórico linear.

## 7. Quando utilizar?

Utilize Pull Requests quando:

- Trabalhar em equipe.
- Desenvolver funcionalidades em branches separadas.
- Corrigir erros sem alterar diretamente a branch principal.
- Precisar revisar o código antes da integração.
- Quiser documentar e acompanhar as alterações propostas.

## 8. Cuidados importantes

- Verifique se a branch de destino está correta.
- Escreva títulos e descrições claros.
- Analise os arquivos modificados antes de solicitar a integração.
- Resolva conflitos quando necessário.
- Não aprove alterações sem compreender o que está sendo integrado.
- Verifique se os testes necessários foram executados.

## 9. Diferença entre Pull Request e Git Pull

Apesar dos nomes semelhantes, são conceitos diferentes.

| Recurso | Função |
|---|---|
| `git pull` | Busca e integra alterações do repositório remoto à branch local |
| Pull Request | Solicita a revisão e integração de alterações entre branches em uma plataforma como GitHub |

## 10. Resumo

O Pull Request é um recurso utilizado para propor, revisar e integrar alterações entre branches de um projeto.

Ele ajuda a organizar o desenvolvimento, facilita a colaboração e permite identificar problemas antes que as modificações sejam incorporadas ao projeto principal.

**Lembre-se:** o Pull Request solicita a integração de alterações, enquanto o `git pull` atualiza seu repositório local com alterações remotas.
