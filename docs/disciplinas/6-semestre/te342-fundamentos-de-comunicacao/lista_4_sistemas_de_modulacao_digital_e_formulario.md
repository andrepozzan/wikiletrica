---
title: "Lista 4 — Sistemas de Modulação Digital em Banda Passante"
---

# Lista $4$ — Sistemas de Modulação Digital em Banda Passante

---

## Questão $1$

**Enunciado:**
Um sistema BPSK transmite a $R_b = 10\text{ kbits/s}$ com $s_{1,2}(t) = \pm A\cos(2\pi f_c t)$, $0 \le t \le T_b$, onde $A = 2\text{ mV}$ e $f_c = 1\text{ MHz}$. A densidade espectral de potência do ruído é $N_0/2 = 10^{-11}\text{ W/Hz}$.

* **(a)** Escreva a função base $\phi_1(t)$, as coordenadas dos dois sinais no espaço de sinais e a distância euclidiana $d_{12}$ entre eles.
* **(b)** Calcule $E_b/N_0$ (em $\text{dB}$) e a $\text{BER}$. Qual o número esperado de bits errados em uma hora de operação contínua?
* **(c)** Repita o item (b) supondo que o sistema seja substituído por DPSK. Que acréscimo de $E_b/N_0$ (em $\text{dB}$) o DPSK precisaria para atingir a mesma $\text{BER}$ do BPSK coerente?
* **(d)** Suponha agora que a portadora local do receptor coerente apresente um erro de fase fixo $\theta = 30^\circ$. Mostre que a $\text{BER}$ passa a ser $\frac{1}{2}\text{erfc}\left(\sqrt{E_b/N_0}\cos\theta\right)$ e calcule seu valor. Comente a relação desse resultado com a motivação do DPSK.

### Resolução

#### (a) Função base, coordenadas e distância euclidiana
* **Período de bit ($T_b$):**
  $$T_b = \frac{1}{R_b} = \frac{1}{10 \times 10^3} = 10^{-4}\text{ s} = 100\,\mu\text{s}$$
* **Energia por bit ($E_b$):**
  $$E_b = \int_0^{T_b} s_1^2(t)\,dt = \frac{A^2 T_b}{2} = \frac{(2 \times 10^{-3})^2 \cdot 10^{-4}}{2} = 2 \times 10^{-10}\text{ J} = 200\text{ pJ}$$
* **Função base $\phi_1(t)$:**
  $$\phi_1(t) = \frac{s_1(t)}{\sqrt{E_b}} = \frac{A\cos(2\pi f_c t)}{\sqrt{A^2 T_b / 2}} = \sqrt{\frac{2}{T_b}}\cos(2\pi f_c t), \quad 0 \le t \le T_b$$
* **Coordenadas no espaço de sinais ($1\text{D}$):**
  $$s_{11} = \int_0^{T_b} s_1(t)\phi_1(t)\,dt = +\sqrt{E_b}, \qquad s_{21} = \int_0^{T_b} s_2(t)\phi_1(t)\,dt = -\sqrt{E_b}$$
* **Distância euclidiana ($d_{12}$):**
  $$d_{12} = |s_{11} - s_{21}| = \left|\sqrt{E_b} - \left(-\sqrt{E_b}\right)\right| = 2\sqrt{E_b} \approx 2{,}83 \times 10^{-5}\sqrt{\text{J}}$$

#### (b) Relação $E_b/N_0$, $\text{BER}$ e bits errados em $1\text{ hora}$
* **Densidade unilateral de ruído ($N_0$):**
  $$\frac{N_0}{2} = 10^{-11}\text{ W/Hz} \implies N_0 = 2 \times 10^{-11}\text{ W/Hz}$$
* **Relação $E_b/N_0$:**
  $$\frac{E_b}{N_0} = \frac{200 \times 10^{-12}}{2 \times 10^{-11}} = 10 \implies \left(\frac{E_b}{N_0}\right)_{\text{dB}} = 10\log_{10}(10) = \mathbf{10\text{ dB}}$$
* **Taxa de erro de bits ($\text{BER}$):**
  $$\text{BER}_{\text{BPSK}} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) = \frac{1}{2}\text{erfc}\left(\sqrt{10}\right) = \frac{1}{2}\text{erfc}(3{,}1623) \approx \frac{1}{2}(7{,}74 \times 10^{-6}) = \mathbf{3{,}87 \times 10^{-6}}$$
* **Número esperado de bits errados em $\Delta t = 1\text{ h} = 3600\text{ s}$:**
  $$N_{\text{bits}} = R_b \cdot \Delta t = (10 \times 10^3) \cdot 3600 = 3{,}6 \times 10^7\text{ bits}$$
  $$N_{\text{err}} = N_{\text{bits}} \cdot \text{BER}_{\text{BPSK}} = (3{,}6 \times 10^7) \cdot (3{,}87 \times 10^{-6}) \approx \mathbf{140\text{ bits}}$$

#### (c) Desempenho com DPSK e acréscimo necessário de $E_b/N_0$
* **$\text{BER}$ e bits errados para $E_b/N_0 = 10$ ($10\text{ dB}$):**
  $$\text{BER}_{\text{DPSK}} = \frac{1}{2}e^{-E_b/N_0} = \frac{1}{2}e^{-10} \approx \frac{1}{2}(4{,}54 \times 10^{-5}) = \mathbf{2{,}27 \times 10^{-5}}$$
  $$N_{\text{err, DPSK}} = (3{,}6 \times 10^7) \cdot (2{,}27 \times 10^{-5}) \approx \mathbf{817\text{ bits}}$$
* **Acréscimo de $E_b/N_0$ para igualar a $\text{BER}_{\text{BPSK}} = 3{,}87 \times 10^{-6}$:**
  $$\frac{1}{2}e^{-(E_b/N_0)_{\text{DPSK}}} = 3{,}87 \times 10^{-6} \implies \left(\frac{E_b}{N_0}\right)_{\text{DPSK}} = -\ln\left(2 \cdot 3{,}87 \times 10^{-6}\right) \approx 11{,}77 \implies 10{,}71\text{ dB}$$
  $$\Delta\left(\frac{E_b}{N_0}\right)_{\text{dB}} = 10{,}71\text{ dB} - 10{,}00\text{ dB} = \mathbf{+0{,}71\text{ dB}}$$

#### (d) Erro de fase $\theta = 30^\circ$ no receptor coerente
* **Demonstração:**
  Com erro de fase $\theta$, a função base local é $\phi_1'(t) = \sqrt{\frac{2}{T_b}}\cos(2\pi f_c t + \theta)$ (ainda unitária, pois $\int_0^{T_b}[\phi_1'(t)]^2\,dt = 1$). A variável de decisão na saída do correlator para $r(t) = s_i(t) + w(t)$ é $y = y_{\text{sinal}} + n$:
  $$y_{\text{sinal}} = \pm A\sqrt{\frac{2}{T_b}}\int_0^{T_b}\cos(2\pi f_c t)\cos(2\pi f_c t + \theta)\,dt = \pm A\sqrt{\frac{2}{T_b}} \cdot \frac{1}{2}\int_0^{T_b}\left[\cos\theta + \cos(4\pi f_c t + \theta)\right]dt$$
  Como $f_c T_b = 100$ é inteiro, a integral do termo em $2f_c$ anula-se, resultando em:
  $$y_{\text{sinal}} = \pm A\sqrt{\frac{2}{T_b}} \cdot \frac{T_b}{2}\cos\theta = \pm \sqrt{\frac{A^2 T_b}{2}}\cos\theta = \pm\sqrt{E_b}\cos\theta$$
  O ruído projetado tem média nula e variância $\sigma_n^2 = \frac{N_0}{2}\int_0^{T_b}[\phi_1'(t)]^2\,dt = \frac{N_0}{2}$. Supondo envio de $s_1(t)$ ($+\sqrt{E_b}\cos\theta$), ocorre erro se $y < 0$:
  $$\text{BER} = P\left(\sqrt{E_b}\cos\theta + n < 0\right) = \frac{1}{2}\text{erfc}\left(\frac{\sqrt{E_b}\cos\theta}{\sqrt{2\sigma_n^2}}\right) = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\cos\theta\right)$$
* **Cálculo para $\theta = 30^\circ$ ($\cos 30^\circ = \sqrt{3}/2 \approx 0{,}8660$):**
  $$\left(\frac{E_b}{N_0}\right)_{\text{ef}} = 10\cos^2(30^\circ) = 10 \cdot 0{,}75 = 7{,}5 \quad (8{,}75\text{ dB, perda de } 1{,}25\text{ dB})$$
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{7{,}5}\right) = \frac{1}{2}\text{erfc}(2{,}7386) \approx \frac{1}{2}(1{,}09 \times 10^{-4}) = \mathbf{5{,}46 \times 10^{-5}}$$
* **Comentário:** Um erro de fase de apenas $30^\circ$ degrada a $\text{BER}$ do BPSK coerente em mais de uma ordem de grandeza ($3{,}87 \times 10^{-6} \to 5{,}46 \times 10^{-5}$), tornando-o pior que o DPSK ($2{,}27 \times 10^{-5}$). Isso motiva o uso do DPSK em canais onde a recuperação precisa da fase da portadora é complexa, cara ou instável.

---

## Questão $2$

**Enunciado:**
Deseja-se operar um enlace binário com $\text{BER} = 10^{-5}$.

* **(a)** Determine a $E_b/N_0$ necessária (em $\text{dB}$) para: BPSK coerente, DPSK, FSK binário coerente, FSK binário não coerente e OOK coerente. Para o OOK, considere energia média por bit $E_b$, isto é, $s_1(t) = \sqrt{2E_b}\phi_1(t)$ e $s_2(t) = 0$.
* **(b)** Justifique por que OOK e FSK coerente apresentam exatamente o mesmo desempenho.
* **(c)** Qual a penalidade (em $\text{dB}$) paga pela detecção não coerente em cada família ($\text{PSK} \to \text{DPSK}$ e $\text{FSK coerente} \to \text{FSK não coerente}$)? Que vantagem prática justifica essa penalidade?

### Resolução

#### (a) Relação $E_b/N_0$ necessária para $\text{BER} = 10^{-5}$
1. **BPSK coerente:**
   $$\frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) = 10^{-5} \implies \text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) = 2 \times 10^{-5} \implies \sqrt{\frac{E_b}{N_0}} \approx 3{,}016$$
   $$\frac{E_b}{N_0} \approx 9{,}10 \implies \mathbf{9{,}59\text{ dB}}$$
2. **DPSK:**
   $$\frac{1}{2}e^{-E_b/N_0} = 10^{-5} \implies \frac{E_b}{N_0} = -\ln(2 \times 10^{-5}) \approx 10{,}82 \implies \mathbf{10{,}34\text{ dB}}$$
3. **FSK binário coerente (ortogonal):**
   $$\frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{2N_0}}\right) = 10^{-5} \implies \frac{E_b}{2N_0} \approx 9{,}10 \implies \frac{E_b}{N_0} \approx 18{,}20 \implies \mathbf{12{,}60\text{ dB}}$$
4. **FSK binário não coerente:**
   $$\frac{1}{2}e^{-E_b/(2N_0)} = 10^{-5} \implies \frac{E_b}{N_0} = -2\ln(2 \times 10^{-5}) \approx 21{,}64 \implies \mathbf{13{,}35\text{ dB}}$$
5. **OOK coerente:**
   Com $s_{11} = \sqrt{2E_b}$ e $s_{21} = 0$, tem-se $d_{12} = \sqrt{2E_b}$:
   $$\text{BER} = \frac{1}{2}\text{erfc}\left(\frac{d_{12}}{2\sqrt{N_0}}\right) = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{2N_0}}\right) = 10^{-5} \implies \frac{E_b}{N_0} \approx 18{,}20 \implies \mathbf{12{,}60\text{ dB}}$$

#### (b) Equivalência entre OOK coerente e FSK binário coerente
Em canal AWGN, a probabilidade de erro depende apenas da distância euclidiana $d_{12}$ entre os pontos da constelação para uma mesma energia média por bit $E_b$:
* **OOK coerente:** $d_{12} = |\sqrt{2E_b} - 0| = \sqrt{2E_b}$.
* **FSK coerente ortogonal:** $s_1 = (\sqrt{E_b}, 0)$ e $s_2 = (0, \sqrt{E_b}) \implies d_{12} = \sqrt{E_b + E_b} = \sqrt{2E_b}$.

Como a constelação OOK corresponde apenas a uma rotação e translação da constelação FSK ortogonal, ambas possuem exatamente a mesma distância euclidiana e, portanto, idêntico desempenho de $\text{BER}$.

#### (c) Penalidade pela detecção não coerente e vantagem prática
* **Penalidade PSK ($\text{BPSK} \to \text{DPSK}$):** $10{,}34\text{ dB} - 9{,}59\text{ dB} = \mathbf{0{,}75\text{ dB}}$.
* **Penalidade FSK ($\text{FSK coerente} \to \text{FSK não coerente}$):** $13{,}35\text{ dB} - 12{,}60\text{ dB} = \mathbf{0{,}75\text{ dB}}$.
* **Vantagem prática:** Elimina a necessidade de recuperação da fase absoluta da portadora no receptor (dispensa circuitos de sincronismo de fase como PLLs), tornando o hardware mais simples, barato e robusto a variações rápidas de fase do canal.

---

## Questão $3$

**Enunciado:**
Um sistema FSK binário opera a $R_b = 100\text{ kbits/s}$.

* **(a)** Para FSK coerente com $f_i = (n_c + i)/T_b$, $i \in \{1, 2\}$ e $n_c = 20$, determine $f_1$, $f_2$, o número de ciclos de portadora por bit em cada frequência, a largura de banda mínima $B_{\min}$ e a largura de banda que contém $95\%$ da potência.
* **(b)** Para MSK centrado em $f_c = 2{,}15\text{ MHz}$, determine $f_1$, $f_2$, a separação $\Delta f$, o índice de modulação $h$ e $B_{\min}$.
* **(c)** Qual a separação mínima de frequências e a $B_{\min}$ para FSK binário não coerente à mesma taxa?
* **(d)** Com $\theta(0) = 0$, esboce a trajetória de fase $\theta(t)$ para a sequência de bits `1101` (bit $1 \to b(t) = +1$, bit $0 \to b(t) = -1$) nos casos $h = 1$ e $h = 0{,}5$. Indique os valores de $\theta$ ao final de cada bit.
* **(e)** Para $E_b/N_0 = 9\text{ dB}$, calcule a $\text{BER}$ do FSK coerente, do FSK não coerente e do MSK. Explique por que o MSK, apesar de ser um FSK, tem o desempenho do BPSK.

### Resolução

#### (a) FSK coerente ($n_c = 20$)
* **Período de bit:** $T_b = \frac{1}{R_b} = \frac{1}{100 \times 10^3} = 10\,\mu\text{s}$.
* **Frequências das portadoras:**
  $$f_1 = \frac{20 + 1}{10\,\mu\text{s}} = \mathbf{2{,}1\text{ MHz}}, \qquad f_2 = \frac{20 + 2}{10\,\mu\text{s}} = \mathbf{2{,}2\text{ MHz}}$$
* **Número de ciclos por bit ($N_i = f_i T_b$):**
  $$N_1 = 2{,}1 \times 10^6 \cdot 10^{-5} = \mathbf{21\text{ ciclos}}, \qquad N_2 = 2{,}2 \times 10^6 \cdot 10^{-5} = \mathbf{22\text{ ciclos}}$$
* **Largura de banda mínima ($B_{\min}$, critério de Nyquist passa-faixa com $\Delta f = f_2 - f_1 = 100\text{ kHz}$):**
  $$B_{\min} = \Delta f + R_b = 100\text{ kHz} + 100\text{ kHz} = \mathbf{200\text{ kHz}}$$
* **Largura de banda contendo $95\%$ da potência (incluindo os primeiros lóbulos laterais):**
  $$B_{95\%} = \Delta f + 4R_b = 100\text{ kHz} + 400\text{ kHz} = \mathbf{500\text{ kHz}}$$

#### (b) Parâmetros do MSK ($f_c = 2{,}15\text{ MHz}$)
* **Índice de modulação:** $h = \mathbf{0{,}5}$
* **Separação de frequências:**
  $$\Delta f = h \cdot R_b = 0{,}5 \cdot 100\text{ kHz} = \mathbf{50\text{ kHz}}$$
* **Frequências $f_1$ e $f_2$:**
  $$f_1 = f_c - \frac{\Delta f}{2} = 2{,}15\text{ MHz} - 0{,}025\text{ MHz} = \mathbf{2{,}125\text{ MHz}}$$
  $$f_2 = f_c + \frac{\Delta f}{2} = 2{,}15\text{ MHz} + 0{,}025\text{ MHz} = \mathbf{2{,}175\text{ MHz}}$$
* **Largura de banda mínima ($B_{\min}$, primeiro nulo):**
  $$B_{\min} = \Delta f + R_b = 50\text{ kHz} + 100\text{ kHz} = \mathbf{150\text{ kHz}}$$

#### (c) FSK binário não coerente
* **Separação mínima de frequências (ortogonalidade não coerente):**
  $$\Delta f_{\min} = \frac{1}{T_b} = R_b = \mathbf{100\text{ kHz}} \quad (h = 1)$$
* **Largura de banda mínima:**
  $$B_{\min} = \Delta f_{\min} + R_b = 2R_b = \mathbf{200\text{ kHz}}$$

#### (d) Trajetória de fase $\theta(t)$ para `1101` ($\theta(0) = 0$)
A fase varia linearmente durante cada bit com variação total $\Delta\theta = b_k \cdot \pi h$:

* **Caso 1: $h = 1$ ($\Delta\theta = \pm\pi = \pm 180^\circ$ por bit)**
  * $t = 0$: $\theta(0) = 0^\circ$
  * $t = T_b$ (bit `1`, $+180^\circ$): $\theta(T_b) = \mathbf{180^\circ}$ ($\pi\text{ rad}$)
  * $t = 2T_b$ (bit `1`, $+180^\circ$): $\theta(2T_b) = \mathbf{360^\circ}$ ($2\pi\text{ rad}$, equiv. a $0^\circ$)
  * $t = 3T_b$ (bit `0`, $-180^\circ$): $\theta(3T_b) = \mathbf{180^\circ}$ ($\pi\text{ rad}$)
  * $t = 4T_b$ (bit `1`, $+180^\circ$): $\theta(4T_b) = \mathbf{360^\circ}$ ($2\pi\text{ rad}$, equiv. a $0^\circ$)

* **Caso 2: $h = 0{,}5$ — MSK ($\Delta\theta = \pm\pi/2 = \pm 90^\circ$ por bit)**
  * $t = 0$: $\theta(0) = 0^\circ$
  * $t = T_b$ (bit `1`, $+90^\circ$): $\theta(T_b) = \mathbf{90^\circ}$ ($\pi/2\text{ rad}$)
  * $t = 2T_b$ (bit `1`, $+90^\circ$): $\theta(2T_b) = \mathbf{180^\circ}$ ($\pi\text{ rad}$)
  * $t = 3T_b$ (bit `0`, $-90^\circ$): $\theta(3T_b) = \mathbf{90^\circ}$ ($\pi/2\text{ rad}$)
  * $t = 4T_b$ (bit `1`, $+90^\circ$): $\theta(4T_b) = \mathbf{180^\circ}$ ($\pi\text{ rad}$)

#### (e) Cálculo de $\text{BER}$ para $E_b/N_0 = 9\text{ dB}$ ($E_b/N_0 = 10^{0{,}9} \approx 7{,}943$)
* **FSK binário coerente:**
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{7{,}943}{2}}\right) = \frac{1}{2}\text{erfc}(1{,}993) \approx \frac{1}{2}(4{,}83 \times 10^{-3}) = \mathbf{2{,}41 \times 10^{-3}}$$
* **FSK binário não coerente:**
  $$\text{BER} = \frac{1}{2}e^{-7{,}943/2} = \frac{1}{2}e^{-3{,}972} = \mathbf{9{,}42 \times 10^{-3}}$$
* **MSK:**
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{7{,}943}\right) = \frac{1}{2}\text{erfc}(2{,}818) \approx \frac{1}{2}(6{,}73 \times 10^{-5}) = \mathbf{3{,}36 \times 10^{-5}}$$
* **Por que o MSK tem o desempenho do BPSK:** No MSK ($h = 0{,}5$), a fase muda de $\pm\pi/2$ a cada bit e permanece contínua, criando memória de fase entre intervalos adjacentes. Assim, a informação de cada bit propaga-se por dois períodos de bit ($2T_b$). O receptor coerente ótimo integra sobre $2T_b$, dobrando a energia efetiva de decisão ($2E_b$) para formas de onda ortogonais (equivalente a um OQPSK com pulsos senoidais), o que resulta em $d_{\min} = 2\sqrt{E_b}$ e ganho de $3\text{ dB}$ sobre o FSK coerente convencional.

---

## Questão $4$

**Enunciado:**
Um modulador QPSK transmite $R_b = 2\text{ Mbits/s}$ utilizando pulsos cosseno elevado com $\alpha = 0{,}25$. O mapeamento Gray utilizado é:

| Dibit | `10` | `00` | `01` | `11` |
| :--- | :---: | :---: | :---: | :---: |
| **Fase $\theta_i$** | $\pi/4$ | $3\pi/4$ | $5\pi/4$ | $7\pi/4$ |

com $s_i(t) = \sqrt{2E/T}\cos(2\pi f_c t + \theta_i)$, $0 \le t \le T$.

* **(a)** Determine a taxa de símbolos, a largura de banda de transmissão e a eficiência espectral.
* **(b)** Usando $\phi_1(t) = \sqrt{2/T}\cos(2\pi f_c t)$ e $\phi_2(t) = \sqrt{2/T}\sin(2\pi f_c t)$, determine as coordenadas dos quatro pontos em função de $E_b$ e desenhe a constelação. Verifique que pontos vizinhos diferem em um único bit.
* **(c)** Para a sequência de bits `10011100`, liste as fases transmitidas e os saltos de fase entre símbolos consecutivos.
* **(d)** Para $E_b/N_0 = 8\text{ dB}$, calcule a $\text{BER}$. Por que a $\text{BER}$ do QPSK é igual à do BPSK, embora o QPSK ocupe metade da banda?
* **(e)** Quais seriam os saltos de fase máximos se fossem usados OQPSK e $\pi/4$-QPSK? Explique por que isso é relevante quando o sinal passa por um amplificador não linear ($\text{PAPR}$).

### Resolução

#### (a) Taxa de símbolos, largura de banda e eficiência espectral ($M = 4$, $k = 2$)
* **Taxa de símbolos ($R_s$):**
  $$R_s = \frac{R_b}{\log_2(4)} = \frac{2\text{ Mbit/s}}{2} = \mathbf{1\text{ Mbaud}}$$
* **Largura de banda de transmissão ($B_t$):**
  $$B_t = R_s(1 + \alpha) = 1\text{ M} \cdot (1 + 0{,}25) = \mathbf{1{,}25\text{ MHz}}$$
* **Eficiência espectral ($\eta$):**
  $$\eta = \frac{R_b}{B_t} = \frac{2\text{ Mbit/s}}{1{,}25\text{ MHz}} = \mathbf{1{,}6\text{ bit/s/Hz}}$$

#### (b) Coordenadas dos pontos da constelação ($E = E_s = 2E_b$)
Expandindo $s_i(t) = \sqrt{2E_b}\cos\theta_i\,\phi_1(t) - \sqrt{2E_b}\sin\theta_i\,\phi_2(t)$, temos $s_{i1} = \sqrt{2E_b}\cos\theta_i$ e $s_{i2} = -\sqrt{2E_b}\sin\theta_i$:

* **Dibit `10` ($\theta = \pi/4$):** $\left(+\sqrt{E_b},\; -\sqrt{E_b}\right)$
* **Dibit `00` ($\theta = 3\pi/4$):** $\left(-\sqrt{E_b},\; -\sqrt{E_b}\right)$
* **Dibit `01` ($\theta = 5\pi/4$):** $\left(-\sqrt{E_b},\; +\sqrt{E_b}\right)$
* **Dibit `11` ($\theta = 7\pi/4$):** $\left(+\sqrt{E_b},\; +\sqrt{E_b}\right)$

```text
                phi_2(t)
                   ^
  01 (-sqrt(Eb),   |   11 (+sqrt(Eb), +sqrt(Eb))
      +sqrt(Eb)) * | *
                   |
  -----------------+-----------------> phi_1(t)
                   |
  00 (-sqrt(Eb), * | * 10 (+sqrt(Eb), -sqrt(Eb))
      -sqrt(Eb))   |
```

**Verificação do mapeamento Gray:** Ao percorrer os vizinhos no sentido horário (`11` $\to$ `10` $\to$ `00` $\to$ `01` $\to$ `11`), apenas $1\text{ bit}$ muda em cada transição adjacente.

#### (c) Sequência `10011100` (dibits: `10`, `01`, `11`, `00`)
* **1º símbolo (`10`):** $\theta_1 = \mathbf{\pi/4}$ ($45^\circ$)
* **2º símbolo (`01`):** $\theta_2 = \mathbf{5\pi/4}$ ($225^\circ$) $\implies$ salto $\Delta\theta = \mathbf{+\pi}$ ou $\mathbf{\pm 180^\circ}$
* **3º símbolo (`11`):** $\theta_3 = \mathbf{7\pi/4}$ ($315^\circ$) $\implies$ salto $\Delta\theta = \mathbf{+\pi/2}$ ($+90^\circ$)
* **4º símbolo (`00`):** $\theta_4 = \mathbf{3\pi/4}$ ($135^\circ$) $\implies$ salto $\Delta\theta = \mathbf{-\pi}$ ou $\mathbf{\pm 180^\circ}$

#### (d) $\text{BER}$ para $E_b/N_0 = 8\text{ dB}$ ($E_b/N_0 = 10^{0{,}8} \approx 6{,}310$)
$$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{6{,}310}\right) = \frac{1}{2}\text{erfc}(2{,}512) \approx \frac{1}{2}(3{,}82 \times 10^{-4}) = \mathbf{1{,}91 \times 10^{-4}}$$
**Por que a $\text{BER}$ é igual à do BPSK:** O QPSK equivale a dois sinais BPSK independentes modulados em portadoras ortogonais ($\cos$ e $\sin$). Como $\phi_1(t)$ e $\phi_2(t)$ são ortogonais, os ramos $I$ e $Q$ não interferem entre si no receptor coerente, permitindo dobrar a eficiência espectral sem degradar a energia por bit $E_b$ necessária.

#### (e) Saltos de fase máximos e impacto em amplificadores não lineares ($\text{PAPR}$)
* **Saltos de fase máximos:**
  * **QPSK:** $\pm 180^\circ$ (cruza a origem).
  * **OQPSK:** $\mathbf{\pm 90^\circ}$ (atraso de $T_b = T_s/2$ no ramo $Q$ impede transições simultâneas em $I$ e $Q$).
  * **$\pi/4$-QPSK:** $\mathbf{\pm 135^\circ}$ (alternância de $\pi/4$ entre duas constelações QPSK a cada símbolo).
* **Relevância para o amplificador de potência (PA):** Saltos de $180^\circ$ fazem a envoltória do sinal filtrado cair a zero na origem e depois subir ao pico, gerando alta $\text{PAPR}$ (*Peak-to-Average Power Ratio*). Em um PA não linear (operando próximo à saturação para maximizar eficiência energética), grandes variações de envoltória causam distorção AM-AM/AM-PM e recrescimento espectral (*spectral regrowth*). Ao evitar o cruzamento pela origem, OQPSK e $\pi/4$-QPSK reduzem a $\text{PAPR}$ e as distorções não lineares.

---

## Questão $5$

**Enunciado:**
Deseja-se transmitir $R_b = 3\text{ Mbits/s}$ com $\text{BER} \le 10^{-6}$ usando pulsos cosseno elevado com $\alpha = 0{,}35$.

* **(a)** Calcule a largura de banda de transmissão para QPSK, $8$-PSK e $16$-PSK.
* **(b)** Determine a $E_b/N_0$ necessária para cada um dos três esquemas.
* **(c)** Expresse a distância mínima $d_{\min}$ de QPSK e de $8$-PSK em função de $E_b$ e estime, a partir dela, a penalidade assintótica do $8$-PSK em relação ao QPSK. Compare com o valor obtido em (b).
* **(d)** Comente o compromisso entre eficiência espectral e eficiência energética ao aumentar $M$.

### Resolução

#### (a) Largura de banda de transmissão ($B_t = \frac{R_b}{\log_2 M}(1 + \alpha)$)
* **QPSK ($M = 4$):** $R_s = \frac{3\text{ M}}{2} = 1{,}5\text{ Mbaud} \implies B_t = 1{,}5\text{ M} \cdot 1{,}35 = \mathbf{2{,}025\text{ MHz}}$
* **$8$-PSK ($M = 8$):** $R_s = \frac{3\text{ M}}{3} = 1{,}0\text{ Mbaud} \implies B_t = 1{,}0\text{ M} \cdot 1{,}35 = \mathbf{1{,}35\text{ MHz}}$
* **$16$-PSK ($M = 16$):** $R_s = \frac{3\text{ M}}{4} = 0{,}75\text{ Mbaud} \implies B_t = 0{,}75\text{ M} \cdot 1{,}35 = \mathbf{1{,}0125\text{ MHz}}$

#### (b) Relação $E_b/N_0$ necessária para $\text{BER} \le 10^{-6}$
* **QPSK:**
  $$\frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) \le 10^{-6} \implies \sqrt{\frac{E_b}{N_0}} \ge 3{,}361 \implies \frac{E_b}{N_0} \ge 11{,}30 \implies \mathbf{10{,}53\text{ dB}}$$
* **$8$-PSK ($E_s = 3E_b$):**
  $$\frac{1}{3}\text{erfc}\left(\sqrt{\frac{3E_b}{N_0}}\sin\frac{\pi}{8}\right) \le 10^{-6} \implies \sqrt{\frac{3E_b}{N_0}}\sin\frac{\pi}{8} \ge 3{,}305 \implies \frac{E_b}{N_0} \ge \frac{(3{,}305)^2}{3\sin^2(\pi/8)} \approx 24{,}87 \implies \mathbf{13{,}96\text{ dB}}$$
* **$16$-PSK ($E_s = 4E_b$):**
  $$\frac{1}{4}\text{erfc}\left(\sqrt{\frac{4E_b}{N_0}}\sin\frac{\pi}{16}\right) \le 10^{-6} \implies \sqrt{\frac{4E_b}{N_0}}\sin\frac{\pi}{16} \ge 3{,}264 \implies \frac{E_b}{N_0} \ge \frac{(3{,}264)^2}{4\sin^2(\pi/16)} \approx 69{,}97 \implies \mathbf{18{,}45\text{ dB}}$$

#### (c) Distância mínima e penalidade assintótica ($8$-PSK vs. QPSK)
Usando $d_{\min} = 2\sqrt{E_b \log_2 M}\sin(\pi/M)$:
* **QPSK:** $d_{\min,\text{QPSK}} = 2\sqrt{2E_b}\sin\left(\frac{\pi}{4}\right) = \mathbf{2\sqrt{E_b}}$
* **$8$-PSK:** $d_{\min,\text{8-PSK}} = 2\sqrt{3E_b}\sin\left(\frac{\pi}{8}\right) \approx \mathbf{1{,}326\sqrt{E_b}}$
* **Penalidade assintótica:**
  $$\text{Penalidade} = \frac{(d_{\min}^2/E_b)_{\text{QPSK}}}{(d_{\min}^2/E_b)_{\text{8-PSK}}} = \frac{4}{12\sin^2(\pi/8)} \approx 2{,}276 \implies 10\log_{10}(2{,}276) = \mathbf{3{,}57\text{ dB}}$$
* **Comparação:** O valor obtido em (b) foi $13{,}96 - 10{,}53 = \mathbf{3{,}43\text{ dB}}$. A estimativa assintótica ($3{,}57\text{ dB}$) é ligeiramente maior porque ignora a diferença nos fatores multiplicativos frontais da $\text{BER}$ ($1/3$ vs. $1/2$), convergindo exatamente à medida que $\text{BER} \to 0$.

#### (d) Compromisso observado ao aumentar $M$
Aumentar $M$ eleva a **eficiência espectral** ($\eta = \frac{\log_2 M}{1+\alpha}$, reduzindo a banda ocupada $B_t$), mas reduz a **eficiência energética**, exigindo acréscimos cada vez maiores de $E_b/N_0$ para manter a mesma $\text{BER}$, pois os pontos da constelação aproximam-se sobre a circunferência de energia constante.

---

## Questão $6$

**Enunciado:**
Considere a constelação $16$-QAM quadrada com coordenadas $(a_i\sqrt{E_0},\; b_i\sqrt{E_0})$, $a_i, b_i \in \{-3, -1, 1, 3\}$.

* **(a)** Determine a distância mínima, a energia de pico e a energia média de símbolo $E_s$. Confira com $E_s = 2(M - 1)E_0/3$.
* **(b)** Calcule a relação entre energia de pico e energia média (em $\text{dB}$). Por que essa grandeza é relevante para o projeto do amplificador de potência?
* **(c)** Para a mesma energia média $E_s$, compare a distância mínima do $16$-QAM com a do $16$-PSK. Qual a vantagem do $16$-QAM em $\text{dB}$?
* **(d)** Calcule a $\text{BER}$ para $E_b/N_0 = 14\text{ dB}$.

### Resolução

#### (a) Distância mínima, energia de pico e energia média
* **Distância mínima:**
  $$d_{\min} = \left\|(3\sqrt{E_0},\; 3\sqrt{E_0}) - (3\sqrt{E_0},\; \sqrt{E_0})\right\| = \mathbf{2\sqrt{E_0}}$$
* **Energia de pico (nos $4$ cantos $(\pm 3\sqrt{E_0}, \pm 3\sqrt{E_0})$):**
  $$E_{\text{pico}} = (3\sqrt{E_0})^2 + (3\sqrt{E_0})^2 = 9E_0 + 9E_0 = \mathbf{18E_0}$$
* **Energia média por símbolo ($E_s$, pela simetria dos $4$ pontos do $1^\circ$ quadrante):**
  $$E_s = \frac{(1^2+1^2)E_0 + (1^2+3^2)E_0 + (3^2+1^2)E_0 + (3^2+3^2)E_0}{4} = \frac{2E_0 + 10E_0 + 10E_0 + 18E_0}{4} = \mathbf{10E_0}$$
* **Conferência com a fórmula geral ($M = 16$):**
  $$E_s = \frac{2(16 - 1)E_0}{3} = \frac{30E_0}{3} = 10E_0 \quad (\text{Confere})$$

#### (b) Relação energia de pico / energia média ($\text{PAPR}$)
$$\text{PAPR} = \frac{E_{\text{pico}}}{E_s} = \frac{18E_0}{10E_0} = \mathbf{1{,}8} \implies \text{PAPR}_{\text{dB}} = 10\log_{10}(1{,}8) = \mathbf{2{,}55\text{ dB}}$$
**Relevância para o PA:** Quanto maior a $\text{PAPR}$, maior deve ser a faixa linear (e o recuo de potência média, ou *back-off*) do amplificador de potência para evitar que os símbolos de maior amplitude sofram compressão de ganho (saturação), o que distorceria a constelação e causaria espalhamento espectral.

#### (c) Comparação entre $16$-QAM e $16$-PSK para mesma energia média $E_s = 10E_0$
* **$16$-QAM:** $d_{\min,\text{16-QAM}} = 2\sqrt{E_0} = \sqrt{0{,}4\,E_s} \approx 0{,}6325\sqrt{E_s}$
* **$16$-PSK:** $d_{\min,\text{16-PSK}} = 2\sqrt{E_s}\sin\left(\frac{\pi}{16}\right) = 2\sqrt{10E_0}\sin\left(\frac{\pi}{16}\right) \approx 1{,}234\sqrt{E_0} \approx 0{,}3902\sqrt{E_s}$
* **Vantagem assintótica do $16$-QAM em $\text{dB}$:**
  $$\text{Vantagem}_{\text{dB}} = 10\log_{10}\left(\frac{d_{\min,\text{16-QAM}}^2}{d_{\min,\text{16-PSK}}^2}\right) = 10\log_{10}\left(\frac{4E_0}{40E_0\sin^2(\pi/16)}\right) \approx 10\log_{10}(2{,}627) = \mathbf{4{,}20\text{ dB}}$$

#### (d) $\text{BER}$ para $E_b/N_0 = 14\text{ dB}$ ($E_b/N_0 = 10^{1{,}4} \approx 25{,}119$)
Para $16$-QAM ($\overline{E_s} = 4E_b$):
$$\text{BER} \approx \frac{1}{\log_2(16)} \cdot 2\left(1 - \frac{1}{\sqrt{16}}\right)\text{erfc}\left(\sqrt{\frac{3(4E_b)}{2(16 - 1)N_0}}\right) = \frac{3}{8}\text{erfc}\left(\sqrt{\frac{2}{5}\frac{E_b}{N_0}}\right)$$
$$\text{BER} = \frac{3}{8}\text{erfc}\left(\sqrt{0{,}4 \cdot 25{,}119}\right) = \frac{3}{8}\text{erfc}(3{,}170) \approx \frac{3}{8}(7{,}36 \times 10^{-6}) = \mathbf{2{,}76 \times 10^{-6}}$$

---

## Questão $7$

**Enunciado:**
Um enlace deve transmitir $R_b = 960\text{ kbits/s}$ em um canal com $200\text{ kHz}$ de largura de banda, com $\text{BER} \le 10^{-6}$ e pulsos cosseno elevado com $\alpha = 0{,}25$.

* **(a)** Se o canal for passa-faixa, determine a eficiência espectral exigida e a menor ordem de modulação $M$-QAM capaz de atendê-la.
* **(b)** Repita o item (a) para um canal passa-baixas ($M$-PAM em banda base).
* **(c)** Para a modulação escolhida em (a), determine a $E_b/N_0$ necessária e a relação sinal-ruído $P_r/N$ correspondente na banda do canal.
* **(d)** Por que, para esse valor de $M$, prefere-se QAM a PSK? (Dado: o $64$-PSK exige $E_b/N_0 \approx 28{,}5\text{ dB}$ para $\text{BER} = 10^{-6}$.)
* **(e)** Qual seria a máxima taxa de bits atingível nesse canal com $M$-FSK, para $M = 2, 4, 8, 16$? Em que situação o $M$-FSK seria a escolha adequada?

### Resolução

#### (a) Canal passa-faixa ($M$-QAM)
* **Eficiência espectral exigida:**
  $$\eta_{\text{exigida}} = \frac{R_b}{B} = \frac{960\text{ kbit/s}}{200\text{ kHz}} = \mathbf{4{,}8\text{ bit/s/Hz}}$$
* **Menor ordem $M$-QAM:**
  $$\eta_{\text{QAM}} = \frac{\log_2 M}{1 + \alpha} \ge 4{,}8 \implies \log_2 M \ge 4{,}8 \cdot 1{,}25 = 6 \implies M = 2^6 = \mathbf{64} \quad (\mathbf{64\text{-QAM}})$$

#### (b) Canal passa-baixas ($M$-PAM em banda base)
* **Eficiência espectral exigida:** $\eta_{\text{exigida}} = \mathbf{4{,}8\text{ bit/s/Hz}}$
* **Menor ordem $M$-PAM:**
  $$\eta_{\text{PAM}} = \frac{2\log_2 M}{1 + \alpha} \ge 4{,}8 \implies \log_2 M \ge \frac{4{,}8 \cdot 1{,}25}{2} = 3 \implies M = 2^3 = \mathbf{8} \quad (\mathbf{8\text{-PAM}})$$

#### (c) Relação $E_b/N_0$ e $\text{SNR}$ ($P_r/N$) para $64$-QAM ($\overline{E_s} = 6E_b$)
* **Relação $E_b/N_0$ mínima ($\text{BER} \le 10^{-6}$):**
  $$\frac{1}{6} \cdot 2\left(1 - \frac{1}{\sqrt{64}}\right)\text{erfc}\left(\sqrt{\frac{3(6E_b)}{2(64 - 1)N_0}}\right) \le 10^{-6} \implies \frac{7}{24}\text{erfc}\left(\sqrt{\frac{1}{7}\frac{E_b}{N_0}}\right) \le 10^{-6}$$
  $$\text{erfc}\left(\sqrt{\frac{E_b}{7N_0}}\right) \le \frac{24}{7} \times 10^{-6} \approx 3{,}429 \times 10^{-6} \implies \sqrt{\frac{E_b}{7N_0}} \ge 3{,}285$$
  $$\frac{E_b}{N_0} \ge 7 \cdot (3{,}285)^2 \approx \mathbf{75{,}54} \implies \mathbf{18{,}78\text{ dB}}$$
* **Relação sinal-ruído na banda do canal ($P_r/N$):**
  $$\frac{P_r}{N} = \frac{E_b R_b}{N_0 B} = \left(\frac{E_b}{N_0}\right)\eta = 75{,}54 \cdot 4{,}8 \approx \mathbf{362{,}6} \implies \mathbf{25{,}59\text{ dB}}$$

#### (d) Por que preferir $64$-QAM a $64$-PSK?
O $64$-QAM requer $E_b/N_0 \approx 18{,}78\text{ dB}$, enquanto o $64$-PSK exige $28{,}5\text{ dB}$ — uma economia de **$9{,}72\text{ dB}$** (quase $10$ vezes menos potência). Como o QAM modula tanto amplitude quanto fase numa grade bidimensional, mantém uma distância mínima muito maior entre símbolos vizinhos para a mesma energia média do que o PSK, que confina todos os $64$ pontos sobre uma única circunferência.

#### (e) Máxima taxa de bits com $M$-FSK em $B = 200\text{ kHz}$
Para detecção **não coerente**, a largura de banda mínima é $B = M \cdot R_s$, logo $\eta = \frac{\log_2 M}{M}$ e $R_{b,\max} = \eta \cdot B$. (Para detecção **coerente**, com $B = \frac{M+1}{2}R_s$, $\eta = \frac{2\log_2 M}{M+1}$):

| Ordem $M$ | $\eta$ (Não Coerente) | $R_{b,\max}$ (Não Coerente) | $\eta$ (Coerente, $B = \frac{M+1}{2}R_s$) | $R_{b,\max}$ (Coerente) |
| :---: | :---: | :---: | :---: | :---: |
| **$2$** | $1/2 = 0{,}500\text{ bit/s/Hz}$ | $\mathbf{100\text{ kbit/s}}$ | $2/3 \approx 0{,}667\text{ bit/s/Hz}$ | $\mathbf{133{,}3\text{ kbit/s}}$ |
| **$4$** | $2/4 = 0{,}500\text{ bit/s/Hz}$ | $\mathbf{100\text{ kbit/s}}$ | $4/5 = 0{,}800\text{ bit/s/Hz}$ | $\mathbf{160\text{ kbit/s}}$ |
| **$8$** | $3/8 = 0{,}375\text{ bit/s/Hz}$ | $\mathbf{75\text{ kbit/s}}$ | $6/9 \approx 0{,}667\text{ bit/s/Hz}$ | $\mathbf{133{,}3\text{ kbit/s}}$ |
| **$16$** | $4/16 = 0{,}250\text{ bit/s/Hz}$ | $\mathbf{50\text{ kbit/s}}$ | $8/17 \approx 0{,}471\text{ bit/s/Hz}$ | $\mathbf{94{,}1\text{ kbit/s}}$ |

**Situação adequada:** O $M$-FSK é ideal para sistemas **limitados em potência** com abundância de largura de banda (como comunicações espaciais, telemetria e redes de sensores de longo alcance), pois permite reduzir a $E_b/N_0$ necessária ao aumentar $M$, possui envoltória constante ($\text{PAPR} = 1$, compatível com amplificadores não lineares de alta eficiência) e dispensa sincronismo de fase na recepção não coerente.

---

## Questão $8$

**Enunciado:**
Um enlace de micro-ondas transmite $R_b = 20\text{ Mbits/s}$ em $16$-QAM, com pulsos cosseno elevado de $\alpha = 0{,}2$. A atenuação total do canal é de $110\text{ dB}$ e a densidade espectral de potência de ruído é $N_0 = 4 \times 10^{-21}\text{ W/Hz}$. Requer-se $\text{BER} \le 10^{-6}$.

* **(a)** Determine a largura de banda de transmissão e a eficiência espectral.
* **(b)** Determine a potência mínima recebida (em $\text{dBm}$) e a potência mínima transmitida (em $\text{W}$).
* **(c)** Calcule a relação sinal-ruído $P_r/N$ na banda do sinal.
* **(d)** Repita os itens (a) e (b) para QPSK e discuta o compromisso observado.

### Resolução

#### (a) Largura de banda e eficiência espectral ($16$-QAM, $k = 4$)
* **Taxa de símbolos:** $R_s = \frac{20\text{ Mbit/s}}{4} = 5\text{ Mbaud}$
* **Largura de banda:** $B_t = R_s(1 + \alpha) = 5\text{ M} \cdot 1{,}2 = \mathbf{6\text{ MHz}}$
* **Eficiência espectral:** $\eta = \frac{R_b}{B_t} = \frac{20\text{ Mbit/s}}{6\text{ MHz}} = \frac{10}{3} \approx \mathbf{3{,}33\text{ bit/s/Hz}}$

#### (b) Potência mínima recebida e transmitida ($16$-QAM)
* **Relação $E_b/N_0$ mínima ($\text{BER} \le 10^{-6}$):**
  $$\frac{3}{8}\text{erfc}\left(\sqrt{\frac{2}{5}\frac{E_b}{N_0}}\right) \le 10^{-6} \implies \text{erfc}\left(\sqrt{\frac{2}{5}\frac{E_b}{N_0}}\right) \le \frac{8}{3} \times 10^{-6} \implies \sqrt{\frac{2}{5}\frac{E_b}{N_0}} \ge 3{,}33$$
  $$\frac{E_b}{N_0} \ge (3{,}33)^2 \cdot \frac{5}{2} \approx 27{,}72 \quad (14{,}43\text{ dB})$$
* **Potência mínima recebida ($P_{r,\min}$):**
  $$P_{r,\min} = E_b R_b = 27{,}72 \cdot N_0 \cdot R_b = 27{,}72 \cdot (4 \times 10^{-21}) \cdot (20 \times 10^6) \approx 2{,}22 \times 10^{-12}\text{ W}$$
  $$P_{r,\min}[\text{dBm}] = 10\log_{10}\left(2{,}22 \times 10^{-12} \cdot 10^3\right) = \mathbf{-86{,}54\text{ dBm}}$$
* **Potência mínima transmitida ($P_{t,\min}$, com $L = 110\text{ dB}$):**
  $$P_{t,\min}[\text{dBm}] = -86{,}54\text{ dBm} + 110\text{ dB} = 23{,}46\text{ dBm} \implies P_{t,\min} = 10^{(23{,}46 - 30)/10} \approx \mathbf{0{,}222\text{ W}} \quad (222\text{ mW})$$

#### (c) Relação sinal-ruído $P_r/N$ na banda do sinal
$$\frac{P_r}{N} = \frac{27{,}72\,N_0 R_b}{N_0 B_t} = \frac{27{,}72 \cdot 20\text{ MHz}}{6\text{ MHz}} = 27{,}72 \cdot \frac{10}{3} = \mathbf{92{,}4} \implies \mathbf{19{,}66\text{ dB}}$$

#### (d) Repetição dos itens (a) e (b) para QPSK ($M = 4$, $k = 2$) e compromisso
* **Item (a) para QPSK:**
  * $R_s = \frac{20\text{ Mbit/s}}{2} = 10\text{ Mbaud}$
  * $B_t = 10\text{ M} \cdot 1{,}2 = \mathbf{12\text{ MHz}}$
  * $\eta = \frac{20\text{ Mbit/s}}{12\text{ MHz}} = \frac{5}{3} \approx \mathbf{1{,}67\text{ bit/s/Hz}}$
* **Item (b) para QPSK:**
  * $\frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) \le 10^{-6} \implies \sqrt{\frac{E_b}{N_0}} \ge 3{,}361 \implies \frac{E_b}{N_0} \ge 11{,}30 \quad (10{,}53\text{ dB})$
  * $P_{r,\min} = 11{,}30 \cdot (4 \times 10^{-21}) \cdot (20 \times 10^6) \approx 9{,}04 \times 10^{-13}\text{ W} = \mathbf{-90{,}44\text{ dBm}}$
  * $P_{t,\min}[\text{dBm}] = -90{,}44\text{ dBm} + 110\text{ dB} = 19{,}56\text{ dBm} \implies P_{t,\min} = \mathbf{0{,}0904\text{ W}} \quad (90{,}4\text{ mW})$
* **Compromisso observado:** O $16$-QAM economiza metade da largura de banda ($6\text{ MHz}$ contra $12\text{ MHz}$) e dobra a eficiência espectral, mas exige $+3{,}90\text{ dB}$ a mais de potência (cerca de $2{,}45$ vezes mais potência transmitida) para atingir a mesma $\text{BER} \le 10^{-6}$. Portanto, o $16$-QAM é indicado para enlaces **limitados em banda**, enquanto o QPSK é mais adequado para enlaces **limitados em potência**.

---
---

# Formulário para Prova — Sistemas de Modulação Digital

## 1. Relações Fundamentais de Taxa, Tempo, Energia e Potência

* **Períodos e Taxas:**
  $$T_b = \frac{1}{R_b}, \qquad T_s = \frac{1}{R_s} = T_b \log_2(M), \qquad R_s = \frac{R_b}{\log_2(M)}$$
* **Energia por Bit e por Símbolo:**
  $$E_s = E_b \log_2(M), \qquad E_b = \int_0^{T_b} s^2(t)\,dt = \frac{A^2 T_b}{2} = \frac{A^2}{2R_b} \quad (\text{senoide de amplitude } A)$$
* **Potência do Sinal, Potência de Ruído e $\text{SNR}$ ($P_r/N$):**
  $$P_r = E_b R_b = E_s R_s, \qquad N = N_0 B \quad \left(\text{com DEP bilateral } S_w(f) = \frac{N_0}{2}\right)$$
  $$\frac{P_r}{N} = \left(\frac{E_b}{N_0}\right)\frac{R_b}{B} = \left(\frac{E_b}{N_0}\right)\eta \quad \Longleftrightarrow \quad \left(\frac{P_r}{N}\right)_{\text{dB}} = \left(\frac{E_b}{N_0}\right)_{\text{dB}} + 10\log_{10}(\eta)$$
* **Balanço de Enlace (*Link Budget*) e Escala Logarítmica:**
  $$P_t = P_r \cdot L \quad \Longleftrightarrow \quad P_t[\text{dBm}] = P_r[\text{dBm}] + L[\text{dB}]$$
  $$P[\text{dBm}] = 10\log_{10}\left(\frac{P[\text{W}]}{10^{-3}}\right) = P[\text{dBW}] + 30$$
* **Relação Potência de Pico / Potência Média ($\text{PAPR}$):**
  $$\text{PAPR} = \frac{E_{\text{pico}}}{E_s} = \frac{P_{\text{pico}}}{P_{\text{méd}}}, \qquad \text{PAPR}_{\text{dB}} = 10\log_{10}(\text{PAPR})$$

---

## 2. Espaço de Sinais e Geometria de Constelações

* **Bases Ortonormais e Coordenadas:**
  $$\phi_1(t) = \sqrt{\frac{2}{T}}\cos(2\pi f_c t), \qquad \phi_2(t) = \sqrt{\frac{2}{T}}\sin(2\pi f_c t), \qquad s_{ij} = \int_0^T s_i(t)\phi_j(t)\,dt$$
* **Energia e Distância Euclidiana:**
  $$E_i = \sum_{j=1}^{N} s_{ij}^2, \qquad d_{ij} = \sqrt{\sum_{k=1}^{N} (s_{ik} - s_{jk})^2}$$
* **Distância Mínima — $M$-PSK:**
  $$d_{\min} = 2\sqrt{E_s}\sin\left(\frac{\pi}{M}\right) = 2\sqrt{E_b \log_2(M)}\sin\left(\frac{\pi}{M}\right)$$
* **Parâmetros — $M$-QAM Quadrada ($a_i, b_i \in \{\pm 1, \pm 3, \dots, \pm(\sqrt{M}-1)\}$):**
  $$d_{\min} = 2\sqrt{E_0} = \sqrt{\frac{6E_s}{M - 1}}, \qquad E_s = \frac{2(M - 1)}{3}E_0, \qquad E_{\text{pico}} = 2(\sqrt{M}-1)^2 E_0$$

---

## 3. Largura de Banda ($B$) e Eficiência Espectral ($\eta = R_b/B$)

* **Pulsos Cosseno Elevado (fator de *roll-off* $\alpha \in [0, 1]$):**
  * **Passa-faixa ($M$-PSK, $M$-QAM):**
    $$B_t = R_s(1 + \alpha) \implies \eta = \frac{\log_2(M)}{1 + \alpha}$$
  * **Passa-baixas ($M$-PAM em banda base):**
    $$B_t = \frac{R_s(1 + \alpha)}{2} \implies \eta = \frac{2\log_2(M)}{1 + \alpha}$$
* **Modulação $M$-FSK:**
  * **Não coerente ($\Delta f_{\min} = R_s$):**
    $$B_{\min} = M \cdot R_s \implies \eta = \frac{\log_2(M)}{M}$$
  * **Coerente ($\Delta f_{\min} = R_s/2$):**
    $$B_{\min} = \frac{M + 1}{2}R_s \implies \eta = \frac{2\log_2(M)}{M + 1}$$
* **FSK Binário e MSK ($h = \frac{\Delta f}{R_b} = \frac{|f_2 - f_1|}{R_b}$):**
  $$B_{\min} = \Delta f + R_b, \qquad B_{95\%\text{ (FSK Sunde)}} \approx \Delta f + 4R_b, \qquad \Delta\theta_{\text{bit}} = \pm\pi h$$
  $$\text{MSK } (h = 0{,}5): \quad \Delta f = 0{,}5 R_b, \qquad f_{1,2} = f_c \mp \frac{\Delta f}{2}, \qquad B_{\min} = 1{,}5 R_b, \qquad \Delta\theta_{\text{bit}} = \pm\frac{\pi}{2}$$

---

## 4. Probabilidade de Erro de Bit ($\text{BER}$ em Canal AWGN)

* **BPSK, QPSK, OQPSK e MSK (coerentes, mapeamento Gray):**
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right)$$
* **BPSK coerente com erro de fase $\theta$:**
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\cos\theta\right)$$
* **DPSK binário:**
  $$\text{BER} = \frac{1}{2}e^{-E_b/N_0}$$
* **FSK binário coerente e OOK coerente:**
  $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{2N_0}}\right)$$
* **FSK binário não coerente:**
  $$\text{BER} = \frac{1}{2}e^{-E_b/(2N_0)}$$
* **$M$-PSK coerente ($M \ge 8$, mapeamento Gray):**
  $$\text{BER} \approx \frac{1}{\log_2(M)}\text{erfc}\left(\sqrt{\frac{E_b \log_2(M)}{N_0}}\sin\left(\frac{\pi}{M}\right)\right)$$
* **$M$-QAM quadrada ($M \ge 16$, mapeamento Gray):**
  $$\text{BER} \approx \frac{2}{\log_2(M)}\left(1 - \frac{1}{\sqrt{M}}\right)\text{erfc}\left(\sqrt{\frac{3 E_b \log_2(M)}{2(M - 1)N_0}}\right)$$
* **$M$-PAM em banda base (mapeamento Gray):**
  $$\text{BER} \approx \frac{2(M - 1)}{M \log_2(M)}\text{erfc}\left(\sqrt{\frac{3 E_b \log_2(M)}{(M^2 - 1)N_0}}\right)$$
* **Número esperado de bits errados em um intervalo $\Delta t$:**
  $$N_{\text{err}} = N_{\text{bits}} \cdot \text{BER} = (R_b \cdot \Delta t) \cdot \text{BER}$$

### Valores de Referência Rápida da Função $\text{erfc}(u)$

| Argumento $u$ | $\text{erfc}(u)$ | Aplicação Típica |
| :---: | :---: | :--- |
| $3{,}016$ | $2{,}00 \times 10^{-5}$ | $\text{BER} = 10^{-5}$ (BPSK / QPSK) |
| $3{,}264$ | $4{,}00 \times 10^{-6}$ | $\text{BER} = 10^{-6}$ ($16$-PSK) |
| $3{,}285$ | $3{,}43 \times 10^{-6}$ | $\text{BER} = 10^{-6}$ ($64$-QAM) |
| $3{,}305$ | $3{,}00 \times 10^{-6}$ | $\text{BER} = 10^{-6}$ ($8$-PSK) |
| $3{,}330$ | $2{,}67 \times 10^{-6}$ | $\text{BER} = 10^{-6}$ ($16$-QAM) |
| $3{,}361$ | $2{,}00 \times 10^{-6}$ | $\text{BER} = 10^{-6}$ (BPSK / QPSK) |