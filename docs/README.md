# Node.js (Resumo aprimorado)

O **Node.js** é um ambiente de execução (runtime) que permite rodar **JavaScript fora do navegador**, geralmente para construir aplicações **backend** (APIs, serviços, servidores, automações e CLIs).

## Instalação (via NVM)

```bash
nvm install node --latest-npm
```

## Principais características

1. Executa o JavaScript usando a **V8 Engine** (mesma do Chrome).
2. É amplamente usado para **aplicações server-side** (servidores HTTP, APIs REST, WebSockets, filas, jobs).
3. Oferece **APIs nativas** (ex.: `fs`, `path`, `http`, `crypto`, etc.) para acessar recursos do sistema com segurança e eficiência.

## Como funciona internamente

1. O Node.js segue o modelo **single-thread** para execução do JavaScript (uma thread principal).
2. O **Event Loop** coordena o fluxo do programa e trata eventos/tarefas assíncronas.
3. A biblioteca **libuv** implementa a infraestrutura de I/O assíncrono (rede, sistema de arquivos, timers) e gerencia um *pool* de threads para operações que precisam disso.
4. O modelo é **non-blocking I/O**: enquanto uma operação de I/O aguarda (ex.: leitura de arquivo, request HTTP), o Event Loop continua processando outras tarefas.
5. Resultado: mesmo com uma thread principal, o Node consegue lidar com **muitas requisições simultâneas** de forma eficiente, especialmente em cenários I/O-bound.

## Vantagens

1. **Alta performance** em workloads orientados a I/O.
2. **Escalabilidade** (especialmente para APIs e serviços concorrentes).
3. **Simplicidade** no desenvolvimento e no ecossistema.


4. **Baixo consumo de memória e energia** em muitos cenários.
5. **Unificação de stack** (JavaScript/TypeScript no front e no back).
6. **Ecossistema maduro** e grande demanda no mercado.

---

# Termos Técnicos - NPM (Node Package Manager)

O **NPM** é o gerenciador de pacotes do ecossistema Node.js. Ele permite:

1. Organizar um projeto e suas dependências via `package.json`.
2. Usar módulos nativos do Node (ex.: `path`, `fs`, `http`) e módulos próprios do projeto.
3. Instalar bibliotecas de terceiros (ex.: `express`, `nodemon`, etc.).

## Importação de módulos (CommonJS)

```javascript
const path = require("path");                    // Módulo nativo
const meuArquivo = require("./meu-arquivo.js");  // Módulo local (arquivo do projeto)
```

## Inicialização do projeto e instalação de pacotes

```bash
npm init                  # Cria o package.json (configurações e dependências do projeto)

npm install express       # Instala localmente (somente no projeto atual)

npm install -g nodemon    # Instala globalmente (disponível no sistema)
npm install -g typescript
npm install -g ts-node
node -v                   # Verifica a versão do Node.js instalada
```
