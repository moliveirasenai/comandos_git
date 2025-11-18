# Passo a passo: criar repositório Git, commit, push, clone e configurar credenciais (via terminal)

> Este guia está em ordem cronológica e mostra **todos os comandos via terminal**, com explicações e exemplos.

---

## Pré-requisitos

* Git instalado (`git --version` para checar).
* Conta em um serviço remoto (ex.: GitHub, GitLab, Bitbucket).
* Acesso ao terminal (Linux / macOS / Windows PowerShell ou WSL).

---

## 1) Configurar seu nome e email (identidade local do Git)

Essas informações aparecem em cada commit e devem ser configuradas ao menos uma vez.

**Comando**:

```bash
# configura globalmente (para todos os repositórios do usuário)
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"

# (opcional) verificar as configurações
git config --global --list
```

**O que faz**: define `user.name` e `user.email` que o Git usará ao criar commits.

**Exemplo**:

```bash
git config --global user.name "Matheus Oliveira"
git config --global user.email "matheus@example.com"
```

---

## 2) Criar repositório local e primeiro commit

Navegue para a pasta do projeto e inicialize o repositório.

**Comandos**:

```bash
# entrar na pasta do projeto
cd caminho/para/meu-projeto

# inicializar repositório git
git init

# ver status (arquivos não rastreados)
git status

# adicionar arquivos ao index (staging area)
git add .

# criar o commit inicial
git commit -m "Inicial: adicionar arquivos iniciais"
```

**O que faz**:

* `git init`: cria a pasta oculta `.git` e transforma a pasta atual em repositório.
* `git add .`: adiciona todos os arquivos (alterações) à área de preparação.
* `git commit -m "mensagem"`: cria um snapshot (commit) com a mensagem.

**Exemplo**:

```bash
mkdir meu-projeto && cd meu-projeto
echo "# Meu Projeto" > README.md
git init
git add README.md
git commit -m "primeiro commit: README"
```

---

## 3) Criar repositório remoto (opção A: via site) — ação manual

1. Acesse GitHub/GitLab/Bitbucket no navegador.
2. Clique em "New repository" / "Criar repositório".
3. Dê um nome `meu-projeto` e crie.
4. Copie a URL do repositório (HTTPS ou SSH):

   * HTTPS: `https://github.com/usuario/meu-projeto.git`
   * SSH: `git@github.com:usuario/meu-projeto.git`

> Se quiser tudo via terminal, veja a opção B (usando `gh`) abaixo.

---

## 3b) Criar repositório remoto via terminal com GitHub CLI (opcional)

Se tiver a GitHub CLI (`gh`) instalada e autenticada, pode criar sem abrir o navegador.

**Comando (GitHub)**:

```bash
# cria repositório público no GitHub a partir da pasta atual
gh repo create usuario/meu-projeto --public --source=. --remote=origin --push
```

**O que faz**: cria o repositório remoto e adiciona o `remote` chamado `origin`, além de dar um push inicial (se usar `--push`).

---

## 4) Adicionar o remote e enviar (push) para o remoto

Se já criou o repositório remoto, adicione-o como `origin` e envie seus commits.

**Comandos (SSH)**:

```bash
# define branch principal como main (opcional)
git branch -M main

# adiciona remote usando SSH
git remote add origin git@github.com:usuario/meu-projeto.git

# envia o branch local 'main' para o remoto 'origin' e configura upstream
git push -u origin main
```

**Comandos (HTTPS)**:

```bash
git branch -M main
git remote add origin https://github.com/usuario/meu-projeto.git
git push -u origin main
```

**O que faz**:

* `git remote add origin <url>`: associa um nome (`origin`) ao repositório remoto.
* `git push -u origin main`: envia os commits e define `origin/main` como upstream do branch `main`.

**Observação importante (HTTPS)**: serviços como GitHub exigem hoje o uso de **token/personal access token (PAT)** ao invés de senha para operações via HTTPS. Você pode usar credenciais guardadas (ver seção Credenciais).

---

## 5) Fazer alterações, commitar e dar push (fluxo cotidiano)

Sempre que alterar arquivos:

**Comandos**:

```bash
# ver alterações
git status

git add caminho/arquivo.txt
# ou adicionar todos
git add .

# criar commit com mensagem explicativa
git commit -m "Corrige bug X e ajusta Y"

# enviar para remoto
git push
```

**O que faz**:
Fluxo típico: editar → `git add` → `git commit` → `git push`.

---

## 6) Clonar um repositório (criar cópia local a partir do remoto)

**Comandos**:

```bash
# clonando via SSH
git clone git@github.com:usuario/meu-projeto.git

# clonando via HTTPS
git clone https://github.com/usuario/meu-projeto.git
```

**O que faz**: cria uma pasta `meu-projeto` com todo o histórico git e configura `origin` automaticamente.

**Exemplo**:

```bash
# clonar para pasta atual
git clone git@github.com:matheus/meu-projeto.git
cd meu-projeto
git branch --show-current  # normalmente 'main' ou 'master'
```

---

## 7) Gerenciar credenciais (HTTPS) — credential helper

Para não digitar usuário/senha toda vez via HTTPS, configure um helper.

**Salvar permanentemente em texto (não recomendado por segurança)**:

```bash
git config --global credential.helper store
```

> Na próxima vez que você fizer `git push` via HTTPS, o Git pedirá usuário e token e então salvará em `~/.git-credentials`.

**Usar cache temporário (Linux/macOS)**:

```bash
# guarda em memória por 1 hora (3600 segundos)
git config --global credential.helper 'cache --timeout=3600'
```

**Windows (credencial helper integrado)**:

```bash
git config --global credential.helper wincred
# ou
git config --global credential.helper manager-core
```

**Observação**: para GitHub, ao usar HTTPS você precisa usar um **Personal Access Token (PAT)** como senha — gere no site do GitHub em Settings → Developer settings → Personal access tokens.

---

## 8) Usar SSH (recomendado para segurança e facilidade)

### 8.1 Gerar chave SSH

**Comandos**:

```bash
# gera chave ed25519 (recomendado)
ssh-keygen -t ed25519 -C "seu.email@exemplo.com"

# alternativa RSA (se necessário):
# ssh-keygen -t rsa -b 4096 -C "seu.email@exemplo.com"
```

Durante a execução, aceite o local padrão (pressione Enter) e opcionalmente coloque uma passphrase.

### 8.2 Iniciar o ssh-agent e adicionar a chave

```bash
# no macOS / Linux
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# no Windows PowerShell
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

### 8.3 Copiar a chave pública e colar no GitHub/GitLab

```bash
# ver a chave pública
cat ~/.ssh/id_ed25519.pub
```

Copie o conteúdo (começa com `ssh-ed25519 AAAA...`) e cole em **Settings → SSH and GPG keys → New SSH key** (no GitHub).

### 8.4 Testar a conexão SSH

```bash
ssh -T git@github.com
```

Se tudo estiver certo, receberá uma mensagem de boas-vindas. Agora você pode usar URLs SSH (`git@github.com:usuario/repo.git`) sem digitar suas credenciais.

---

## 9) Branches e trabalho colaborativo (comandos úteis rápidos)

```bash
# criar e trocar para novo branch
git checkout -b minha-feature

# enviar branch ao remoto
git push -u origin minha-feature

# atualizar seu branch local a partir do remoto
git fetch origin
git pull origin main

# ver histórico de commits
git log --oneline --graph --all
```

---

## 10) Situações comuns e dicas

* **Esqueci de adicionar algo antes do commit**: `git add arquivo && git commit --amend --no-edit` (altera o último commit sem mudar a mensagem).
* **Reverter arquivo para versão do último commit**: `git checkout -- arquivo` (atenção: perde alterações locais).
* **Ver diferenças antes de commitar**: `git diff` (diferenças não staged) e `git diff --staged` (diferenças staged).
* **Remover remote**: `git remote remove origin`

---

## Exemplo completo (fluxo mínimo) — resumo rápido

```bash
# 1. configurar identidade (uma vez)
git config --global user.name "Matheus Oliveira"
git config --global user.email "matheus@example.com"

# 2. criar repositório local
mkdir meu-projeto && cd meu-projeto
git init
echo "# Meu Projeto" > README.md
git add README.md
git commit -m "primeiro commit"

# 3. criar repositório remoto (no GitHub) e adicionar remote
# (supondo SSH)
git remote add origin git@github.com:usuario/meu-projeto.git

git branch -M main

# 4. enviar para remoto
git push -u origin main

# 5. clonar em outra máquina
git clone git@github.com:usuario/meu-projeto.git
```

---

## Referências rápidas de comando

* `git init` — inicializa repositório
* `git add` — adiciona ao staging
* `git commit -m "msg"` — cria commit
* `git remote add origin <url>` — associa remote
* `git push -u origin main` — envia e define upstream
* `git clone <url>` — clona repositório
* `ssh-keygen` / `ssh-add` — gerar e adicionar chave SSH
* `git config --global user.name "..."` — configurar usuário

---

Se quiser, eu posso:

* gerar uma versão mais curta (cheatsheet) ou uma versão avançada com exemplos de `rebase`, `merge` e `pull request` (PR);
* adaptar o guia para GitLab/Bitbucket com instruções específicas;
* gerar um arquivo `README` pronto ou um script shell que automatize a criação do repositório e push inicial.

Quer que eu inclua também o exemplo do fluxo com `gh` (GitHub CLI) ou um script automatizado?
