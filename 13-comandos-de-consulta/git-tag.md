
# Git Tag

## 1. O que é o Git Tag?

O comando `git tag` permite criar, listar, consultar e excluir tags no Git.

As tags são identificadores utilizados para marcar pontos específicos do histórico de um projeto, geralmente associados a versões importantes, como lançamentos de software.

Por exemplo: `v1.0.0`, `v1.1.0` e `v2.0.0`.

## 2. Para que serve?

O `git tag` é utilizado para:

- Identificar versões importantes de um projeto.
- Marcar lançamentos de software.
- Facilitar a localização de commits específicos.
- Organizar o histórico de desenvolvimento.
- Identificar versões estáveis ou entregas importantes.

## 3. Sintaxe básica

```bash
git tag
```

Lista as tags existentes no repositório local.

## 4. Principais variações

### Listar todas as tags

```bash
git tag
```

Exibe todas as tags existentes no repositório local.

### Criar uma tag simples (lightweight)

```bash
git tag v1.0.0
```

Cria uma tag simples apontando para o commit atual.

Esse tipo de tag funciona como uma referência direta para um commit, sem armazenar informações adicionais de anotação.

### Criar uma tag anotada

```bash
git tag -a v1.0.0 -m "Primeira versão estável"
```

Cria uma tag anotada com uma mensagem.

As tags anotadas armazenam informações adicionais, como autor, data e mensagem.

São geralmente recomendadas para marcar versões oficiais de um projeto.

### Criar uma tag em um commit específico

```bash
git tag -a v1.0.0 HASH_DO_COMMIT -m "Primeira versão"
```

Cria uma tag apontando para um commit específico, em vez de utilizar o commit atual.

### Consultar informações de uma tag

```bash
git show v1.0.0
```

Exibe informações sobre a tag e o commit ao qual ela está associada.

### Excluir uma tag local

```bash
git tag -d v1.0.0
```

Remove a tag do repositório local.

### Enviar uma tag para o GitHub

```bash
git push origin v1.0.0
```

Envia uma tag específica para o repositório remoto.

### Enviar todas as tags para o GitHub

```bash
git push origin --tags
```

Envia todas as tags locais que ainda não foram enviadas ao repositório remoto.

### Excluir uma tag do repositório remoto

```bash
git push origin --delete v1.0.0
```

Solicita a exclusão da tag `v1.0.0` do repositório remoto.

## 5. Exemplo prático

Imagine que você concluiu uma versão importante do seu projeto e deseja identificá-la como `v1.0.0`.

Primeiro, crie uma tag anotada:

```bash
git tag -a v1.0.0 -m "Primeira versão estável"
```

Depois, confira se a tag foi criada:

```bash
git tag
```

Para visualizar os detalhes:

```bash
git show v1.0.0
```

Por último, envie a tag para o GitHub:

```bash
git push origin v1.0.0
```

Agora, a versão identificada está registrada também no repositório remoto.

## 6. O que significam as versões?

É comum utilizar o padrão de versionamento semântico, conhecido como Semantic Versioning.

O formato é:

```text
MAJOR.MINOR.PATCH
```

Exemplo:

`v2.4.1`

- **MAJOR:** indica mudanças importantes que podem quebrar a compatibilidade.
- **MINOR:** indica a adição de funcionalidades mantendo a compatibilidade.
- **PATCH:** indica correções de erros sem alterar a compatibilidade.

Esse padrão ajuda a comunicar o impacto das alterações entre versões.

## 7. Quando utilizar?

Utilize o `git tag` quando:

- Finalizar uma versão importante do projeto.
- Preparar um lançamento oficial.
- Precisar identificar um commit específico.
- Organizar o histórico de versões.
- Quiser facilitar a identificação de versões anteriores.

## 8. Cuidados importantes

- Tags são referências para commits e não representam branches.
- Criar uma tag local não significa que ela já está disponível no GitHub.
- Utilize `git push` para enviar as tags ao repositório remoto.
- Evite reutilizar nomes de tags para versões diferentes.
- Antes de excluir uma tag, verifique se ela está sendo utilizada em algum processo de desenvolvimento ou publicação.

## 9. Diferença entre Git Tag e Git Branch

| Recurso | Função |
|---|---|
| Git Tag | Marca um commit específico, geralmente para identificar uma versão |
| Git Branch | Cria uma linha de desenvolvimento que pode avançar com novos commits |

## 10. Resumo

| Comando | Função |
|---|---|
| `git tag` | Lista as tags locais |
| `git tag v1.0.0` | Cria uma tag simples |
| `git tag -a v1.0.0 -m "Mensagem"` | Cria uma tag anotada |
| `git show v1.0.0` | Exibe informações da tag |
| `git tag -d v1.0.0` | Exclui uma tag local |
| `git push origin v1.0.0` | Envia uma tag específica ao GitHub |
| `git push origin --tags` | Envia todas as tags locais ao GitHub |
| `git push origin --delete v1.0.0` | Exclui uma tag do repositório remoto |

**Lembre-se:** o `git tag` é utilizado para identificar pontos importantes do histórico, principalmente versões e lançamentos de um projeto.
