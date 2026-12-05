# 🌐 CyberNode: Invasão de Rede — Jogo de Estratégia em Teoria dos Grafos

<p align="center">
  <a href="https://jpedro-io.github.io/CyberNodeGame/">
    <img src="https://img.shields.io/badge/Jogar%20Agora-jpedro--io.github.io%2FCyberNodeGame-00FF88?style=for-the-badge&logo=githubpages&logoColor=black" alt="Jogar Online" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-18.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-7.0-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/HTML5%20Canvas-Grafo%202D-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5 Canvas" />
  <img src="https://img.shields.io/badge/Web%20Audio%20API-Synth%20SFX-FF3366?style=for-the-badge" alt="Web Audio" />
  <img src="https://img.shields.io/badge/IFBA-Matem%C3%A1tica%20Discreta%20II-10B981?style=for-the-badge" alt="IFBA" />
</p>

> Jogo web estratégico com estética **cyberpunk / hacking**, desenvolvido na disciplina de **Matemática Discreta II** do curso de **Sistemas de Informação (IFBA — Campus Vitória da Conquista)** para transformar conceitos formais de **Teoria dos Grafos** em uma simulação interativa.

---

## 🎓 Contexto Acadêmico e Modelagem Matemática

Em vez de apenas exibir algoritmos estáticos em tela, o **CyberNode** coloca o próprio grafo como o tabuleiro do jogo (`src/game/graph.ts`):

```mermaid
flowchart LR
    E((🟢 Entry<br/>Nó Inicial)) --- N1((🔵 Neutral<br/>Passagem / Dados))
    N1 --- FW((🔴 Firewall<br/>Risco / Custo Alto))
    N1 --- N2((🔵 Neutral<br/>Passagem / Dados))
    FW --- M((🟡 Mainframe<br/>Objetivo Final))
    N2 --- M
```

### 📐 Conceitos de Teoria dos Grafos Aplicados na Prática
- **Vértices Tipados (`Node`):** cada servidor da infraestrutura é modelado como um vértice com coordenadas espaciais, estado de visitação, recompensa de dados (`dataValue`) e papel na topologia:
  - 🟢 **`entry` (`#00FF88`):** ponto inicial de intrusão na rede;
  - 🔵 **`neutral` (`#00D4FF`):** servidores intermediários de coleta de pacotes e roteamento;
  - 🔴 **`firewall` (`#FF3366`):** nós de defesa ativa que impõem penalidades/desafios táticos;
  - 🟡 **`mainframe` (`#FFD700`):** vértice-alvo que conclui a invasão do nível.
- **Lista de Adjacência e Arestas Ponderadas (`adjacencyList: Map<number, Edge[]>`):** cada conexão lógica entre máquinas possui peso (`weight`) e só permite movimentação entre **vértices estritamente adjacentes** (vizinhos diretos do nó atual).
- **Geração Procedural Conectada e Escalável:** a classe `CyberGraph` posiciona os vértices sem sobreposição espacial, escala a quantidade de nós (`12 + 3 * dificuldade`) e valida a conectividade por algoritmos de busca em grafos — garantindo que toda fase gerada possua pelo menos um caminho viável entre o `entry` e o `mainframe`.

---

## 🛠️ Linguagens, Ferramentas e Tecnologias Utilizadas

Abaixo está a função exata de cada linguagem e ferramenta na arquitetura do jogo:

| Linguagem / Ferramenta | Categoria | Para que foi usada no projeto |
| :--- | :--- | :--- |
| **TypeScript (`~5.8`)** | Linguagem Principal | Implementação orientada a objetos e fortemente tipada da estrutura de grafos (`CyberGraph`, `Node`, `Edge`, `NodeType` em `src/game/graph.ts`), motor sonoro (`audio.ts`) e estados da partida. |
| **React 18 (`CyberNodeGame.tsx`)** | Interface & HUD | Gerenciamento do ciclo de vida do jogo, HUD cyberpunk em tempo real (pontuação, dados coletados, nível de dificuldade, instruções e telas de vitória/fim de jogo). |
| **HTML5 Canvas API** | Renderização Gráfica 2D | Desenho performático das arestas, brilho neon dos vértices, destaque visual dos vizinhos alcançáveis, trilha percorrida e detecção precisa de cliques por distância euclidiana. |
| **Web Audio API + HTML5 Audio** | Áudio & Imersão | Síntese procedural de efeitos sonoros sci-fi em cada ação de hack/movimento (`src/game/audio.ts`) combinada com trilha ambiente cyberpunk (`public/background-music.mp3`). |
| **Tailwind CSS 3 + CSS3** | Estilização Visual | Composição rápida dos painéis translúcidos, tipografia futurista, contrastes neon sobre fundo escuro e responsividade da interface (`src/Index.css`). |
| **Vite 7** | Bundler & Dev Server | Compilação instantânea de TypeScript/JSX durante o desenvolvimento e geração otimizada dos ativos estáticos na pasta `dist/`. |
| **`gh-pages` & GitHub Pages** | Publicação Web | Automação do deploy estático (`npm run deploy`) diretamente para `https://jpedro-io.github.io/CyberNodeGame/`. |

---

## 🚀 Como Jogar e Como Rodar Localmente

### 🎮 Jogar direto no navegador
Acesse: **[jpedro-io.github.io/CyberNodeGame](https://jpedro-io.github.io/CyberNodeGame/)**

1. Você inicia no vértice verde (**Entry**).
2. Observe as arestas conectadas ao seu nó atual: apenas **nós adjacentes** podem ser invadidos no próximo turno.
3. Planeje sua rota coletando dados nos nós **Neutral**, evitando ou contornando **Firewalls** até alcançar o **Mainframe** dourado! A cada invasão bem-sucedida, a topologia da rede cresce em densidade e dificuldade.

### 💻 Rodando no seu computador

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com/jpedro-io/CyberNodeGame.git
   cd CyberNodeGame
   npm install
   ```

2. **Inicie o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```
   Abra **`http://localhost:5173`** no navegador.

3. **Gerar build de produção ou publicar no GitHub Pages:**
   ```bash
   npm run build     # Compila para a pasta dist/
   npm run preview   # Visualiza o build localmente
   npm run deploy    # Publica a pasta dist/ na branch gh-pages
   ```

---

## 📂 Estrutura do Projeto

```text
CyberNodeGame/
├── index.html                  # Entrada da aplicação web
├── public/
│   └── background-music.mp3    # Trilha sonora ambiente cyberpunk
├── src/
│   ├── main.tsx & App.tsx      # Inicialização do React 18
│   ├── Index.css               # Diretivas Tailwind CSS e efeitos visuais neon
│   └── game/
│       ├── graph.ts            # Classe CyberGraph, geração procedural, adjacência e algoritmos de busca
│       ├── CyberNodeGame.tsx   # Loop principal, Canvas 2D interativo e HUD do jogador
│       ├── audio.ts            # Efeitos sonoros sintetizados e controle de áudio
│       └── index.ts            # Exportações do módulo do jogo
├── tailwind.config.js          # Configuração de tema do Tailwind CSS
├── vite.config.ts              # Configuração de build e base path do Vite
└── package.json                # Scripts de desenvolvimento, build e deploy (gh-pages)
```

---

## 👤 Autor

Desenvolvido por **João Pedro Campos Rocha** ([`@jpedro-io`](https://github.com/jpedro-io)) · Bacharelado em Sistemas de Informação — **IFBA Campus Vitória da Conquista**.
