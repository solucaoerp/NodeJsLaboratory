# Node.js (Resumo)

Este README reúne os conceitos essenciais de `Node.js` e comandos úteis para consulta rápida.

## O que é Node.js

O **Node.js** é um *runtime* (ambiente de execução) que permite rodar **JavaScript fora do navegador**, muito usado para construir aplicações **backend** (servidor e APIs), automações e **CLIs** (*Command Line Interfaces*: ferramentas executadas via terminal/linha de comando).

## Instalação (via NVM)

Usamos o **NVM** (*Node Version Manager*: gerenciador de versões do Node) para instalar e alternar versões do Node.

```bash
nvm install node --latest-npm   # Instala a versão mais recente do Node
nvm use node                    # Usa a versão mais recente do Node
nvm ls                          # Lista as versões instaladas
nvm ls-remote                   # Lista as versões disponíveis
nvm uninstall node              # Desinstala a versão mais recente do Node
nvm cache clean                 # Limpa o cache do NVM
nvm use 18.16.0                 # Alternar versão
```

## Principais características

Resumo do que o Node entrega como plataforma (motor de execução e APIs para backend).

1. Executa o JavaScript usando a **V8** (*JavaScript engine*: motor que interpreta/executa JavaScript; é o motor usado no Chrome).
2. É usado para **aplicações server-side** (no lado do servidor), como servidores HTTP, APIs REST e WebSockets.
3. Oferece **APIs nativas** (bibliotecas internas do Node, como `fs`, `path`, `http`, `crypto`) para acessar recursos do sistema com segurança e eficiência.
   3.1 fs: File System (sistema de arquivos)
   3.2 path: Path (caminho)
   3.3 http: HTTP (protocolo de transferência de hipertexto)
   3.4 crypto: Crypto (criptografia)

## Como funciona internamente

Visão geral de como o Node lida com concorrência e operações assíncronas, mesmo com JavaScript rodando em uma thread principal.

1. O Node.js segue o modelo **single-thread** (uma thread principal) para executar o JavaScript.
2. O **Event Loop** (laço de eventos) coordena a execução e gerencia tarefas assíncronas.
3. A biblioteca **libuv** (biblioteca que dá suporte a I/O assíncrono) implementa rede, timers e sistema de arquivos e também gerencia um *thread pool* (grupo de threads) para operações que precisam disso.
4. O modelo é **non-blocking I/O** (entrada/saída não bloqueante): enquanto uma operação de I/O espera (ex.: leitura de arquivo, requisição HTTP), o Event Loop continua processando outras tarefas.
5. Resultado: mesmo com uma thread principal, o Node consegue lidar com **muitas requisições simultâneas** de forma eficiente, principalmente em cenários *I/O-bound* (quando o gargalo é entrada/saída e não CPU).

## Vantagens

Pontos que fazem o Node ser uma escolha frequente, especialmente para APIs e serviços com muitas conexões simultâneas.

1. **Alta performance** em workloads orientados a I/O.
2. **Escalabilidade** (boa capacidade de lidar com crescimento de carga e conexões).
3. **Simplicidade** no desenvolvimento e no ecossistema.
4. **Baixo consumo de memória e energia** em muitos cenários.
5. **Unificação de stack** (JavaScript/TypeScript no front-end e no back-end).
6. **Ecossistema maduro** e grande demanda no mercado.

---

## Termos Técnicos — NPM (Node Package Manager)

O **NPM** (*Node Package Manager*: gerenciador de pacotes do Node) serve para instalar dependências, padronizar scripts e versionar o que o projeto usa.

1. Organizar o projeto e suas dependências via `package.json`.
2. Usar módulos nativos do Node (ex.: `path`, `fs`, `http`) e módulos próprios do projeto.
3. Instalar bibliotecas de terceiros (ex.: `express`, `nodemon`).

### Importação de módulos (CommonJS)

O **CommonJS** (padrão tradicional de módulos no Node) usa `require()` para importar módulos.

```javascript
const path = require("path");                    // Módulo nativo
const meuArquivo = require("./meu-arquivo.js");  // Módulo local (arquivo do projeto)
```

### Inicialização do projeto e instalação de pacotes

Comandos essenciais para criar o `package.json`, instalar dependências e validar a versão do Node.

```bash
npm init                  # Cria o package.json (configurações e dependências do projeto)

npm install express       # Instala localmente (somente no projeto atual)

npm install -g nodemon    # Instala globalmente (disponível no sistema)
npm install -g typescript
npm install -g ts-node
node -v                   # Verifica a versão do Node.js instalada
```

---

## Git — checagem, configurações e primeiro sincronismo (SSH)

Esta seção cobre o essencial para criar o repositório local, fazer o **primeiro commit** e sincronizar com o repositório remoto usando **SSH** (*Secure Shell*: protocolo de acesso seguro).

### Checagem e configurações básicas

Configuração mínima do Git para garantir que os commits sejam registrados com identidade correta e com comportamento adequado no Windows.

```bash
git --version                                        # Verifica a versão do Git instalada
git config --list                                     # Lista as configurações do Git

git config --global user.name "Seu Nome"              # Configura o nome do usuário
git config --global user.email "seu.email@example.com" # Configura o email do usuário

git config --global core.editor "notepad"             # Configura o editor padrão
git config --global core.autocrlf true                # Ajusta conversão de quebras de linha no Windows
```

### Validar autenticação SSH com o GitHub

Usado para confirmar que a chave SSH já está funcionando com sua conta do GitHub.

```bash
ssh -T git@github.com                                 # Testa autenticação SSH no GitHub
```

### Primeiro commit (projeto criado localmente)

Use quando você já tem a pasta do projeto e quer iniciar o versionamento.

```bash
git init                                              # Inicializa o repositório local (cria a pasta .git)
git status                                            # Mostra o estado atual (arquivos novos/modificados)

git add .                                             # Adiciona todos os arquivos para "stage" (preparar commit)
git commit -m "chore: initial commit"                 # Primeiro commit (registro inicial do projeto)
```

### Conectar ao repositório remoto via SSH e fazer o primeiro push

Aqui configuramos o remoto **origin** (nome padrão do remoto) e enviamos o histórico para o GitHub pela primeira vez.

```bash
git branch -M main                                    # Garante o nome do branch principal como main
git remote add origin git@github.com:USUARIO/REPO.git  # Associa o remoto (SSH)

git remote -v                                         # Confere os remotos configurados
git push -u origin main                               # Primeiro push; -u define o upstream (padrão) para próximos pushes
```

### Fluxo do dia a dia (commits posteriores + sincronismo)

Ciclo básico para manter local e remoto alinhados após o primeiro push.

```bash
git status                                            # Verifica o que mudou
git pull origin main                                  # Baixa atualizações do remoto (sincroniza)

git add -A                                            # Adiciona todas as alterações (inclui remoções)
git commit -m "feat: descreva a mudança"              # Cria um novo commit

git push                                              # Envia commits para o remoto (após o -u, fica simples)
```

### Comandos de consulta rápida (úteis)

Comandos curtos para auditar histórico, branch e remoto.

```bash
git log --oneline                                     # Histórico resumido de commits
git branch                                            # Mostra o branch atual e os existentes
git remote -v                                         # Confere URLs do remoto (SSH)
```
