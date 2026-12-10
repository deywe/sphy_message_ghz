# 🛸 SPHY MESSAGE 3 — Simulador de Estados Emaranhados GHZ (Bare-Metal C99 + WebGL)

Simulador de campo contínuo e telemetria quântica tripartite baseado na arquitetura **SPHY**, executado originalmente em **C99 Bare-Metal** sobre silício físico, acompanhado do **Dataset Selado (CSV)** e do **Visualizador & Validador 3D em WebGL** com auditoria criptográfica **SHA-256** em tempo real.

## 🧠 Conceito Intuitivo: O que são Estados Emaranhados em GHZ?

Imagine **3 *walkie-talkies* sincronizados** enviando uma mensagem em "trinca" no espaço-tempo:

* Em uma ligação comum entre dois pontos, se um lado falha, o outro ainda guarda seu estado isolado.
* Em um **estado GHZ** (*Greenberger–Horne–Zeilinger*), os **3 qubits** formam um pacto coletivo de "tudo ou nada". Se você medir ou perturbar uma das esferas, toda a trinca responde instantaneamente.

### Como o Qubit é lido no SPHY?

Uma onda contínua se propagando no espaço possui cristas e vales (como um seno e um cosseno defasados). Quando o sistema faz um **"recorte"** dessa onda, ele captura a relação de fase entre crista e vale — esse recorte é o **estado quântico** transportado pelo qubit.

Na abordagem tradicional (formalismo de Dirac e Schrödinger discretizado), os vetores $\vert{}0\rangle$ e $\vert{}1\rangle$ são usados para projetar e colapsar o estado por medição externa. Na proposta **SPHY**, o silício físico atua como uma régua que conecta fenômenos quânticos, termodinâmica e relatividade geral: a leitura preserva a dinâmica contínua da malha por meio de **ressonância** e análise de curvatura topológica (**Matrizes Hessianas**).

## 📐 Formulação Matemática Geral (Visão Simplificada)

Para facilitar o entendimento sem entrar em formalismos pesados de matrizes gigantes, o modelo é estruturado em **4 pilares matemáticos**:

### 1. O Estado Coletivo da Trinca ($\vert{}\text{GHZ}_3\rangle$)

Os três nós quânticos compartilham uma superposição global modulada por uma fase relativa $\Phi(x,y,t)$ acumulada no espaço-tempo:

$$
\vert{}\text{GHZ}_3\rangle = \frac{1}{\sqrt{2}} \left( \vert{}000\rangle + e^{i\Phi(x,y,t)} \vert{}111\rangle \right)
$$

* Quando $\Phi$ oscila, a coerência global entre os três qubits é medida pelo observável de paridade $\langle X^{\otimes 3} \rangle = \cos(\Phi)$.

### 2. Topologia do Toro de Clifford ($T^2 \subset S^3$)

Os 3 qubits são posicionados simetricamente a $120^\circ$ sobre uma superfície toroidal fechada (Toro de Clifford), onde a distância entre o campo e cada qubit depende apenas das diferenças angulares $(\Delta\theta, \Delta\phi)$:

$$
d_{T^2} = \frac{1}{\sqrt{2}} \sqrt{(\Delta\theta)^2 + (\Delta\phi)^2}
$$

### 3. Curvatura da Malha Espaço-Tempo ($Z$)

A deformação da grade $50 \times 50$ combina três efeitos físicos:

1. **Poços de Curvatura ($Z_{\text{warp}}$):** Atração gerada pelos 3 nós triangulares.
2. **Onda Mensageira ($Z_{\text{msg}}$):** Pulso oscilatório que viaja ciclicamente de um qubit para o próximo ao longo do tempo.
3. **Sincronismo Global ($Z_{\text{sync}}$):** Respiração harmônica de fundo que mantém a trinca em fase.

$$
Z_{\text{total}}(x, y, t) = \left( Z_{\text{warp}} + Z_{\text{msg}} + Z_{\text{sync}} \right) \cdot \cos(\Phi)
$$

### 4. Analisadores Físicos e Quânticos

A cada *frame* gerado pelo kernel proprietário, três indicadores fundamentais são registrados na telemetria:

* **Desigualdade de Bell-CHSH ($S = 2.80$):** Mede o grau de correlação não-local entre os qubits. Qualquer valor acima de $2.0$ comprova que o comportamento ultrapassa o limite da física clássica local (aproximando-se do limite quântico de Tsirelson, $2\sqrt{2} \approx 2.828$).
* **Entropia de Von Neumann ($S(\rho_A) = 0.00\text{ bits}$):** Mede a perda de informação ou mistura estatística. O valor zero indica que o estado global da trinca permaneceu **puro e coerente** durante a propagação.
* **Carga de Noether ($Q = 1.00$):** Pelo Teorema de Noether, toda simetria contínua gera uma grandeza conservada. Aqui, $Q = 1.00$ confirma a **conservação de simetria de fase** do campo ao longo de toda a evolução temporal.

## 📦 Arquivos Disponíveis neste Repositório

1. **Dataset de Telemetria (`sphy_message3_3q_adjusted.csv`):**
   * Gerado diretamente em silício físico (C99 Bare-Metal) e selado criptograficamente frame a frame.
   * Contém os parâmetros temporais, métricas dos analisadores (`bell_chsh_S`, `von_neumann_S_bits`, `noether_charge_Q`), os 2.500 pontos da malha $50 \times 50$ (`z_data`) e o hash `sha256` correspondente.

2. **Visualizador & Auditor WebGL (`sphy_ghz_visualizer.html`):**
   * Aplicação web *single-file* (basta abrir no navegador, sem necessidade de servidor ou instalação).
   * Valida o hash **SHA-256** de todos os frames do CSV em tempo real via Web Crypto API.
   * Renderiza em 3D a deformação da malha espaço-tempo $50 \times 50$, as **3 esferas dos qubits GHZ** e o **pacote luminoso de mensagem** trafegando entre elas.

## 🚀 Como Reproduzir e Auditar o Experimento em Casa

1. Baixe o arquivo do dataset (`sphy_message3_3q_adjusted.csv`) e o visualizador (`sphy_ghz_visualizer.html`).
2. Abra o arquivo `sphy_ghz_visualizer.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Brave).
3. Clique no botão **Inserir CSV** e selecione o dataset baixado.
4. Acompanhe a auditoria criptográfica SHA-256 em tempo real, o log dos analisadores e a comunicação da trinca GHZ no espaço-tempo.

## ✍️ Autoria e Pesquisa

**Deywe Okabe**  
*Harpia Quantum Black Swan Research*

`#ComputacaoQuantica #EstadoGHZ #EmaranhamentoQuantico #FisicaQuantica #RelatividadeGeral #Termodinamica #BareMetal #C99 #WebGL #SPHY`
