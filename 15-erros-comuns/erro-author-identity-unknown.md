
# Erro: Author Identity Unknown

## 1. O que significa esse erro?

A mensagem:

```text
Author identity unknown

*** Please tell me who you are.

fatal: unable to auto-detect email address
```

significa que o Git não conseguiu identificar o autor do commit porque o nome ou o e-mail do usuário não estão configurados.

O Git precisa dessas informações para registrar quem realizou cada commit.

## 2. Por que esse erro acontece?

As causas mais comuns são:

- O Git foi instalado recentemente.
- O nome do usuário ainda não foi configurado.
- O e-mail do usuário ainda não foi configurado.
- A configuração foi removida ou alterada.
- O usuário está utilizando um computador diferente.

## 3. Como identificar o problema?

Execute:

```bash
git config --global user.name
```

Esse comando verifica o nome configurado globalmente.

Depois:

```bash
git config --global user.email
```

Esse comando verifica o e-mail configurado globalmente.

Se os comandos não apresentarem informações, provavelmente a identidade ainda não foi configurada.

## 4. Como resolver?

### Solução 1: configurar o nome do usuário

Execute:

```bash
git config --global user.name "Seu Nome"
```

Substitua `Seu Nome` pelo nome que deseja utilizar nos commits.

### Solução 2: configurar o e-mail

Execute:

```bash
git config --global user.email "seu-email@example.com"
```

Utilize o e-mail associado à sua conta do GitHub ou um endereço de e-mail privado fornecido pelo GitHub.

### Solução 3: verificar as configurações

Depois de configurar os dados, execute:

```bash
git config --global --list
```

O resultado deverá apresentar informações semelhantes a:

```text
user.name=Seu Nome
user.email=seu-email@example.com
```

Agora tente criar o commit novamente:

```bash
git add .
git commit -m "Adiciona documentação"
```

## 5. Diferença entre configuração global e local

O Git permite configurar a identidade de duas maneiras.

### Configuração global

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@example.com"
```

Aplica essas informações a todos os repositórios do usuário no computador, salvo quando houver uma configuração local que as substitua.

### Configuração local

Dentro da pasta do repositório, execute:

```bash
git config user.name "Outro Nome"
git config user.email "outro-email@example.com"
```

Aplica essas informações somente ao repositório atual.

A configuração local tem prioridade sobre a global.

## 6. Exemplo prático

Imagine que você acabou de instalar o Git e tentou criar seu primeiro commit:

```bash
git add .
git commit -m "Primeiro commit"
```

O Git apresenta:

```text
Author identity unknown
```

Para resolver, configure seu nome e e-mail:

```bash
git config --global user.name "Matheus"
git config --global user.email "seu-email@example.com"
```

Depois, tente novamente:

```bash
git commit -m "Primeiro commit"
```

Agora o Git conseguirá identificar o autor.

## 7. Cuidados importantes

- Utilize um nome que permita identificar seus commits.
- Configure um e-mail válido.
- Não confunda a identidade do Git com a autenticação do GitHub.
- Configurar `user.name` e `user.email` não realiza login no GitHub.
- A configuração global vale para todos os repositórios do usuário, mas pode ser substituída por configurações locais.
- Evite utilizar seu e-mail pessoal publicamente se preferir preservar sua privacidade. O GitHub oferece endereços de e-mail privados para essa finalidade.

## 8. Resumo

| Comando | Função |
|---|---|
| `git config --global user.name "Nome"` | Configura o nome global |
| `git config --global user.email "email"` | Configura o e-mail global |
| `git config --global --list` | Lista as configurações globais |
| `git config user.name "Nome"` | Configura o nome no repositório atual |
| `git config user.email "email"` | Configura o e-mail no repositório atual |
| `git config --list` | Lista as configurações aplicáveis ao repositório |

**Lembre-se:** o Git precisa de um nome e um e-mail configurados para identificar o autor dos commits. Essas informações são diferentes das credenciais utilizadas para acessar o GitHub.
