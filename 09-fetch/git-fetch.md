
# Git Fetch

## 1. O que é o Git Fetch?

O comando `git fetch` busca atualizações do repositório remoto, como o GitHub, sem integrar automaticamente essas alterações à branch local atual.

Ele permite verificar o que mudou no repositório remoto antes de decidir como atualizar o projeto local.

## 2. Para que serve?

O `git fetch` é utilizado para:

- Buscar novos commits do repositório remoto.
- Atualizar as referências das branches remotas.
- Verificar alterações feitas por outros colaboradores.
- Comparar o histórico local com o remoto.
- Preparar a atualização do projeto sem modificar imediatamente os arquivos da branch atual.

## 3. Sintaxe básica

```bash
git fetch
```

Busca as atualizações do repositório remoto configurado, sem integrá-las automaticamente à branch local.

## 4. Principais variações

### Buscar atualizações de um repositório específico

```bash
git fetch origin
```

Busca as atualizações do repositório remoto chamado `origin`.

### Buscar atualizações de uma branch específica

```bash
git fetch origin main
```

Busca as atualizações da branch `main` do repositório remoto `origin`.

### Buscar atualizações de todos os repositórios remotos

```bash
git fetch --all
```

Busca atualizações de todos os repositórios remotos configurados.

### Remover referências de branches remotas excluídas

```bash
git fetch --prune
```

Busca as atualizações e remove referências locais de branches remotas que já foram excluídas do servidor.

## 5. Como funciona o Git Fetch?

Quando executamos `git fetch`, o Git:

1. Conecta-se ao repositório remoto.
2. Busca novos commits e informações das branches.
3. Atualiza as referências de acompanhamento remoto.
4. Mantém a branch local atual sem integrar automaticamente as alterações recebidas.

Depois disso, podemos analisar as diferenças e decidir se queremos utilizar `git merge` ou `git rebase` para integrar as atualizações.

## 6. Exemplo prático

Imagine que outra pessoa atualizou o projeto diretamente no GitHub.

Antes de integrar essas alterações ao seu computador, você pode executar:

```bash
git fetch origin
```

Para verificar os commits existentes no repositório remoto que ainda não estão na sua branch local, utilize:

```bash
git log HEAD..origin/main --oneline
```

Se decidir integrar as alterações recebidas, poderá executar:

```bash
git merge origin/main
```

Assim, você controla quando as atualizações remotas serão incorporadas ao projeto local.

## 7. Quando utilizar?

Utilize o `git fetch` quando:

- Quiser verificar atualizações antes de integrá-las.
- Trabalhar em projetos compartilhados.
- Precisar comparar sua branch com a versão remota.
- Quiser analisar novos commits sem modificar imediatamente seu trabalho local.
- Precisar atualizar as referências das branches remotas.

## 8. Cuidados importantes

- O `git fetch` não atualiza automaticamente os arquivos da branch local atual.
- Buscar atualizações não significa que elas já foram integradas ao projeto.
- Para incorporar as alterações, utilize `git merge` ou `git rebase`.
- O comando não substitui o `git pull`, pois possuem comportamentos diferentes.

## 9. Diferença entre Git Fetch e Git Pull

| Comando | Função |
|---|---|
| `git fetch` | Busca atualizações remotas sem integrá-las à branch local atual |
| `git pull` | Busca atualizações e tenta integrá-las à branch local atual |

## 10. Resumo

O `git fetch` permite buscar atualizações do repositório remoto e analisar as mudanças antes de incorporá-las ao projeto local.

**Lembre-se:** o `git fetch` busca as alterações, mas não realiza automaticamente a integração com a sua branch atual.
