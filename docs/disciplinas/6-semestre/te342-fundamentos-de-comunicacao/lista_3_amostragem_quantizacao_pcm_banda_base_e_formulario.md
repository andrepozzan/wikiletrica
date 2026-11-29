---
title: "Lista 3 — Amostragem, Quantização, PCM e Transmissão em Banda Base"
---

# Lista $3$ — Amostragem, Quantização, PCM e Transmissão em Banda Base

## Questão $1$

**Enunciado:**
O sinal $x(t) = \text{sinc}^2(t)$ é amostrado idealmente com um trem de impulsos. Esboce $X_\delta(f)$, o espectro do sinal amostrado, para os intervalos de amostragem dados abaixo. Para aqueles valores de $T_s$ em que a reconstrução perfeita do sinal original é possível, especifique o intervalo de frequências em que a largura de banda, $W$, do filtro ideal de reconstrução pode estar contida.

* **(a)** $T_s = 2/3\text{ s}$;
* **(b)** $T_s = 1\text{ s}$;
* **(c)** $T_s = 1/4\text{ s}$.

### Resolução

A transformada de Fourier de $x(t) = \text{sinc}^2(t)$ (com $\text{sinc}(u) = \frac{\sin(\pi u)}{\pi u}$) é uma função triangular de largura de banda $B = 1\text{ Hz}$:

$$X(f) = \Lambda(f) = \begin{cases} 1 - |f|, & |f| \le 1\text{ Hz} \\ 0, & |f| > 1\text{ Hz} \end{cases}$$

A taxa mínima de amostragem de Nyquist é $f_{\text{Nyquist}} = 2B = 2\text{ Hz}$ (o que exige $T_s \le 0{,}5\text{ s}$). O espectro do sinal amostrado idealmente é dado por:

$$X_\delta(f) = f_s \sum_{n=-\infty}^{\infty} X(f - n f_s), \qquad f_s = \frac{1}{T_s}$$

#### (a) $T_s = 2/3\text{ s}$

* **Frequência de amostragem:** $f_s = \frac{1}{2/3} = 1{,}5\text{ Hz}$.
* **Análise espectral:** Como $f_s = 1{,}5\text{ Hz} < 2B = 2\text{ Hz}$, ocorre sobreposição espectral (*aliasing*) nas faixas $[0{,}5;\; 1{,}0]\text{ Hz}$ e $[-1{,}0;\; -0{,}5]\text{ Hz}$, pois a réplica centrada em $f_s = 1{,}5\text{ Hz}$ começa em $1{,}5 - 1 = 0{,}5\text{ Hz}$. Os picos dos triângulos têm altura $f_s = 1{,}5$ (e nas zonas de sobreposição as retas somam-se formando patamares planos de altura $0{,}75$).

```
      X_delta(f)
   1.5 |      /\          /\          /\
       |     /  \        /  \        /  \
  0.75 |    /    \______/    \______/    \
       |   /      |    |      |    |      \
     0 +--+-------+----+------+----+-------+--> f (Hz)
       -2.0     -1.0 -0.5    0.5  1.0     2.0  (aliasing)
```

* **Reconstrução perfeita:** **Não é possível** devido ao *aliasing*.

#### (b) $T_s = 1\text{ s}$

* **Frequência de amostragem:** $f_s = \frac{1}{1} = 1\text{ Hz}$.
* **Análise espectral:** Como $f_s = 1\text{ Hz} < 2B = 2\text{ Hz}$, ocorre *aliasing* severo. As réplicas triangulares centradas em $n\text{ Hz}$ sobrepõem-se completamente, somando-se a uma constante unitária ($X_\delta(f) = 1$) para todo $f$.

```
      X_delta(f)
   1.0 |---------------------------------------
       |  :   /\   :   /\   :   /\   :   /\
       |  :  /  \  :  /  \  :  /  \  :  /  \
     0 +--+--+--+--+--+--+--+--+--+--+--+--+--> f (Hz)
         -2    -1     0     1     2     3      (soma constante = 1)
```

* **Reconstrução perfeita:** **Não é possível** devido ao *aliasing*.

#### (c) $T_s = 1/4\text{ s}$

* **Frequência de amostragem:** $f_s = \frac{1}{1/4} = 4\text{ Hz}$.
* **Análise espectral:** Como $f_s = 4\text{ Hz} > 2B = 2\text{ Hz}$, **não há sobreposição espectral**. As réplicas triangulares têm altura $f_s = 4$ e ocupam $[-1, 1]\text{ Hz}$, $[3, 5]\text{ Hz}$, $[-5, -3]\text{ Hz}$, etc., deixando bandas de guarda vazias entre $1\text{ Hz}$ e $3\text{ Hz}$.

```
      X_delta(f)
   4.0 |      /\              /\              /\
       |     /  \            /  \            /  \
       |    /    \          /    \          /    \
     0 +---+------+--------+------+--------+------+---> f (Hz)
          -5     -3       -1  0   1        3      5
```

* **Reconstrução perfeita:** **É possível**.
* **Largura de banda $W$ do filtro passa-baixas ideal de reconstrução:**
  $$1\text{ Hz} < W < 3\text{ Hz} \quad (\text{ou } B \le W \le f_s - B \implies \mathbf{1\text{ Hz} \le W \le 3\text{ Hz}})$$
  *(com ganho na banda passante igual a $T_s = 0{,}25$)*.

---

## Questão $2$

**Enunciado:**
Um sinal em banda base $x(t)$ com largura de banda de $50\text{ Hz}$ é amostrado idealmente à taxa de Nyquist sendo os valores das amostras resultantes dados por:

$$x(nT_s) = \begin{cases} -1, & -4 \le n < 0, \\ 1, & 0 < n \le 4, \\ 0, & \text{fora.} \end{cases}$$

Seja $\hat{x}(t)$ o sinal contínuo reconstruído passando-se as amostras $x(nT_s)$ por um filtro passa-baixas ideal.

* **(a)** Determine o valor de $\hat{x}(0{,}005)$;
* **(b)** Classifique o sinal reconstruído $\hat{x}(t)$ como sinal de energia ou sinal de potência.

### Resolução

#### (a) Valor de $\hat{x}(0{,}005)$

* **Taxa e período de amostragem de Nyquist ($W = 50\text{ Hz}$):**
  $$f_s = 2W = 2 \cdot 50 = 100\text{ Hz} \implies T_s = \frac{1}{f_s} = \frac{1}{100} = 0{,}01\text{ s} = 10\text{ ms}$$
* **Fórmula de reconstrução ideal (interpolação $\text{sinc}$):**
  $$\hat{x}(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\text{sinc}\left(\frac{t - nT_s}{T_s}\right) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\text{sinc}\left(\frac{t}{T_s} - n\right)$$
* **Avaliação em $t = 0{,}005\text{ s}$ ($\frac{t}{T_s} = \frac{0{,}005}{0{,}01} = 0{,}5$):**
  $$\hat{x}(0{,}005) = \sum_{n=-4}^{-1} (-1)\,\text{sinc}(0{,}5 - n) + \sum_{n=1}^{4} (+1)\,\text{sinc}(0{,}5 - n)$$
  Usando $\text{sinc}(u) = \frac{\sin(\pi u)}{\pi u}$:
  * $n = -4$: $-\text{sinc}(4{,}5) = -\frac{\sin(9\pi/2)}{9\pi/2} = -\frac{2}{9\pi}$
  * $n = -3$: $-\text{sinc}(3{,}5) = -\frac{\sin(7\pi/2)}{7\pi/2} = +\frac{2}{7\pi}$
  * $n = -2$: $-\text{sinc}(2{,}5) = -\frac{\sin(5\pi/2)}{5\pi/2} = -\frac{2}{5\pi}$
  * $n = -1$: $-\text{sinc}(1{,}5) = -\frac{\sin(3\pi/2)}{3\pi/2} = +\frac{2}{3\pi}$
  * $n = 1$: $+\text{sinc}(-0{,}5) = \frac{\sin(-\pi/2)}{-\pi/2} = +\frac{2}{\pi}$
  * $n = 2$: $+\text{sinc}(-1{,}5) = -\frac{2}{3\pi}$
  * $n = 3$: $+\text{sinc}(-2{,}5) = +\frac{2}{5\pi}$
  * $n = 4$: $+\text{sinc}(-3{,}5) = -\frac{2}{7\pi}$

  Somando todos os termos (os termos em $3\pi$, $5\pi$ e $7\pi$ cancelam-se):
  $$\hat{x}(0{,}005) = \frac{2}{\pi} - \frac{2}{9\pi} = \frac{16}{9\pi} \approx \mathbf{0{,}5659}$$

#### (b) Classificação de $\hat{x}(t)$

Como existem apenas $8$ amostras não nulas de amplitude finita e as funções $\text{sinc}\left(\frac{t - nT_s}{T_s}\right)$ são ortogonais entre si, a energia total de $\hat{x}(t)$ é finita e não nula:

$$E_{\hat{x}} = \int_{-\infty}^{\infty} |\hat{x}(t)|^2\,dt = T_s \sum_{n=-\infty}^{\infty} |x(nT_s)|^2 = 0{,}01 \cdot 8 = 0{,}08\text{ J} \quad (0 < E_{\hat{x}} < \infty)$$

Consequentemente, sua potência média é nula ($P_{\hat{x}} = 0$). Logo, $\hat{x}(t)$ é um **sinal de energia**.

---

## Questão $3$

**Enunciado:**
O sinal $x(t) = \frac{1}{3}\cos(10^3\pi t) + \frac{1}{2}\sin(10^2\pi t)$ Volts, é amostrado e processado por um quantizador uniforme de $7\text{ bits}$, funcionando no intervalo $[-1, 1]\text{ V}$.

* **(a)** Determine a relação sinal-ruído de quantização, em $\text{dB}$.
* **(b)** Qual a taxa de transmissão em $\text{bits/s}$ mínima do sinal PCM resultante do processo de amostragem e quantização?

### Resolução

#### (a) Relação sinal-ruído de quantização ($\text{SNR}_Q$)

* **Potência média do sinal ($P_x$):**
  Como as frequências são distintas ($f_1 = 500\text{ Hz}$ e $f_2 = 50\text{ Hz}$), as componentes são ortogonais:
  $$P_x = \frac{A_1^2}{2} + \frac{A_2^2}{2} = \frac{(1/3)^2}{2} + \frac{(1/2)^2}{2} = \frac{1}{18} + \frac{1}{8} = \frac{13}{72}\text{ W} \approx 0{,}1806\text{ W}$$
* **Parâmetros do quantizador uniforme ($n = 7\text{ bits}$, $m_{\max} = 1\text{ V}$):**
  $$L = 2^n = 2^7 = 128\text{ níveis}, \qquad \Delta = \frac{2m_{\max}}{L} = \frac{2 \cdot 1}{128} = \frac{1}{64}\text{ V}$$
* **Potência média do ruído de quantização ($\sigma_q^2$):**
  $$\sigma_q^2 = \frac{\Delta^2}{12} = \frac{(1/64)^2}{12} = \frac{1}{4096 \cdot 12} = \frac{1}{49\,152}\text{ W}$$
* **Relação sinal-ruído de quantização:**
  $$\text{SNR}_Q = \frac{P_x}{\sigma_q^2} = \frac{13/72}{1/49\,152} = \frac{26\,624}{3} \approx 8874{,}67$$
  $$\text{SNR}_{Q,\text{dB}} = 10\log_{10}\left(\frac{26\,624}{3}\right) \approx \mathbf{39{,}48\text{ dB}}$$

#### (b) Taxa de transmissão mínima do sinal PCM ($R_{b,\min}$)

* **Largura de banda do sinal ($W$):**
  $$2\pi f_1 = 10^3\pi \implies f_1 = 500\text{ Hz}, \qquad 2\pi f_2 = 10^2\pi \implies f_2 = 50\text{ Hz}$$
  $$W = \max(f_1, f_2) = 500\text{ Hz}$$
* **Taxa de amostragem mínima (Nyquist):**
  $$f_{s,\min} = 2W = 2 \cdot 500 = 1000\text{ amostras/s}$$
* **Taxa de transmissão mínima:**
  $$R_{b,\min} = n \cdot f_{s,\min} = 7 \cdot 1000 = \mathbf{7000\text{ bits/s}} \quad (\mathbf{7\text{ kbps}})$$

---

## Questão $4$

**Enunciado:**
Considere a quantização uniforme de um sinal analógico que pode ser caracterizado como uma função amostra, $x(t)$, de processo aleatório estacionário cuja PDF em qualquer instante de tempo é mostrada na Figura 1, onde $k$ é uma constante.

* **(a)** Calcule a potência média de $x(t)$.
* **(b)** Calcule o número mínimo de bits por amostra que garanta uma relação sinal-ruído de quantização de pelo menos $23\text{ dB}$. Desenhe a característica entrada-saída do quantizador indicando os níveis de quantização e de decisão.
* **(c)** Esboce a característica entrada-saída de um quantizador não uniforme de $3\text{ bits}$ que melhorasse a relação sinal-ruído de quantização relativamente a um quantizador uniforme, também de $3\text{ bits}$. Justifique.

### Resolução

#### (a) Potência média de $x(t)$

* **Determinação de $k$ pela condição de normalização da PDF ($\int_{-\infty}^{\infty} f_X(x)\,dx = 1$):**
  Pela Figura 1, $f_X(x) = k|x|$ para $x \in [-1, 1]\text{ V}$ e $0$ fora:
  $$\int_{-1}^{1} k|x|\,dx = 2\int_{0}^{1} kx\,dx = 2k\left[\frac{x^2}{2}\right]_0^1 = k = 1 \implies f_X(x) = |x|, \quad x \in [-1, 1]$$
* **Potência média ($P_x = E[X^2]$):**
  $$P_x = \int_{-1}^{1} x^2 |x|\,dx = 2\int_{0}^{1} x^3\,dx = 2\left[\frac{x^4}{4}\right]_0^1 = \frac{1}{2} = \mathbf{0{,}5\text{ W}}$$

#### (b) Número mínimo de bits por amostra ($\text{SNR}_{Q,\text{dB}} \ge 23\text{ dB}$)

* **Passo e potência de ruído para $n$ bits ($L = 2^n$, $m_{\max} = 1\text{ V}$):**
  $$\Delta = \frac{2m_{\max}}{2^n} = \frac{2}{2^n} = 2^{1-n}\text{ V} \implies \sigma_q^2 = \frac{\Delta^2}{12} = \frac{2^{2-2n}}{12} = \frac{1}{3 \cdot 2^{2n}}$$
* **Cálculo de $n$:**
  $$\text{SNR}_Q = \frac{P_x}{\sigma_q^2} = \frac{0{,}5}{1/(3 \cdot 2^{2n})} = 1{,}5 \cdot 2^{2n}$$
  $$10\log_{10}\left(1{,}5 \cdot 2^{2n}\right) \ge 23 \implies 1{,}7609 + 6{,}0206\,n \ge 23 \implies n \ge \frac{21{,}2391}{6{,}0206} \approx 3{,}53$$
  Como $n$ deve ser inteiro, exige-se $n = \mathbf{4\text{ bits/amostra}}$ ($L = 16$ níveis, passo constante $\Delta = \frac{2}{16} = 0{,}125\text{ V}$).

* **Característica entrada-saída ($n = 4\text{ bits}$, $L = 16$, *mid-riser*):**
  * **Níveis de decisão ($m_k$):** $-1{,}000;\; -0{,}875;\; -0{,}750;\; -0{,}625;\; -0{,}500;\; -0{,}375;\; -0{,}250;\; -0{,}125;\; 0;\; 0{,}125;\; 0{,}250;\; 0{,}375;\; 0{,}500;\; 0{,}625;\; 0{,}750;\; 0{,}875;\; 1{,}000\text{ V}$.
  * **Níveis de quantização ($v_k$, pontos médios):** $\pm 0{,}0625;\; \pm 0{,}1875;\; \pm 0{,}3125;\; \pm 0{,}4375;\; \pm 0{,}5625;\; \pm 0{,}6875;\; \pm 0{,}8125;\; \pm 0{,}9375\text{ V}$.

#### (c) Quantizador não uniforme de $3\text{ bits}$ ($L = 8$) e justificativa

* **Esboço da característica:** Como a PDF $f_X(x) = |x|$ tem densidade nula em $x = 0\text{ V}$ e máxima nos extremos $x = \pm 1\text{ V}$, a escada entrada-saída deve ter **degraus largos próximos à origem ($x \approx 0$)** e **degraus estreitos próximos aos extremos ($x \approx \pm 1\text{ V}$)**:

```
       Saída v (V)
      1.0 |                      ___-- (degraus estreitos perto de +1 V)
          |                  ___|
          |              ___|
          |          ___|   (degraus largos perto de 0 V)
        0 +---------+--------- Entrada x (V)
         -1    ___| 0         +1
           ___|
       ___|   (degraus estreitos perto de -1 V)
     -1.0 |
```

* **Justificativa:** A variância total do erro de quantização é ponderada pela PDF do sinal: $\sigma_q^2 = \int_{-1}^{1} e^2(x) f_X(x)\,dx$. Ao concentrar mais níveis de quantização (passos $\Delta_i$ menores) nas regiões de alta probabilidade ($|x|$ próximo de $1$) e espaçar os níveis onde a probabilidade é muito baixa ($x$ próximo de $0$), reduz-se a potência média do erro de quantização e aumenta-se a $\text{SNR}_Q$ em comparação ao quantizador uniforme de $3\text{ bits}$.

---

## Questão $5$

**Enunciado:**
Em um sistema de rádio digital via satélite, $128$ estações são multiplexadas através de um sistema TDM. Cada estação transmite dois sinais (estéreo direito e esquerdo) de $15\text{ kHz}$ de largura de banda cada. Estes sinais são amostrados, quantizados e codificados em sequências PCM binárias que serão então multiplexadas em um único stream de dados para ser transmitidos usando TDM.

* **(a)** Sabendo que o erro de quantização não deve exceder $\pm 0{,}25\%$ do valor pico dos sinais analógicos, determine o número de bits necessários para codificar as amostras quantizadas de cada sinal;
* **(b)** Se a taxa de amostragem dos sinais das $128$ estações tem que ser $20\%$ maior que a taxa de Nyquist, determine a mínima taxa de transmissão (em $\text{bits/seg}$) da sequência PCM resultante do processo de multiplexação.

### Resolução

#### (a) Número de bits por amostra ($n$)

O erro máximo de quantização em módulo é $|e_{\max}| = \frac{\Delta}{2} = \frac{2m_p}{2L} = \frac{m_p}{2^n}$:

$$\frac{m_p}{2^n} \le 0{,}0025\,m_p \implies 2^n \ge \frac{1}{0{,}0025} = 400$$

$$n \ge \log_2(400) = \frac{\log_{10}(400)}{\log_{10}(2)} \approx 8{,}644 \implies n = \mathbf{9\text{ bits}}$$

#### (b) Mínima taxa de transmissão da sequência TDM ($R_{b,\min}$)

* **Número total de sinais de áudio:** $N_{\text{sinais}} = 128\text{ estações} \times 2\text{ canais/estação} = 256\text{ sinais}$.
* **Taxa de amostragem de cada sinal ($W = 15\text{ kHz}$, excesso de $20\%$):**
  $$f_N = 2W = 2 \cdot 15\text{ kHz} = 30\,000\text{ amostras/s}$$
  $$f_s = f_N(1 + 0{,}20) = 30\,000 \cdot 1{,}2 = 36\,000\text{ amostras/s}$$
* **Taxa de transmissão total:**
  $$R_{b,\min} = N_{\text{sinais}} \cdot f_s \cdot n = 256 \cdot 36\,000 \cdot 9 = 82\,944\,000\text{ bits/s} = \mathbf{82{,}944\text{ Mbps}}$$

---

## Questão $6$

**Enunciado:**
Considere um sistema PCM utilizando o código de linha NRZ unipolar. O símbolo `"1"` é representado por um pulso retangular de amplitude $A$ e duração $T_b$. O ruído introduzido pelo canal é Gaussiano, com média zero e densidade espectral de potência $N_0/2$. Assumindo que os bits `"1"`s e `"0"`s transmitidos são equiprováveis, determine a expressão da probabilidade média de erro de bit na saída do receptor baseado em filtro casado.

### Resolução

As formas de onda no intervalo $0 \le t \le T_b$ são $s_1(t) = A$ (bit `"1"`) e $s_2(t) = 0$ (bit `"0"`).

1. **Distância euclidiana entre os dois símbolos ($d_{12}$):**
   $$d_{12}^2 = \int_0^{T_b} \left[s_1(t) - s_2(t)\right]^2 dt = \int_0^{T_b} A^2\,dt = A^2 T_b \implies d_{12} = A\sqrt{T_b}$$

2. **Probabilidade média de erro de bit ($\text{BER}$):**
   Em canal AWGN com filtro casado e símbolos equiprováveis:
   $$\text{BER} = Q\left(\frac{d_{12}}{\sqrt{2N_0}}\right) = \frac{1}{2}\text{erfc}\left(\frac{d_{12}}{2\sqrt{N_0}}\right) = \frac{1}{2}\text{erfc}\left(\frac{A\sqrt{T_b}}{2\sqrt{N_0}}\right)$$

   * **Expressando em função da energia do pulso `"1"` ($E_b = A^2 T_b$, convenção do gabarito):**
     $$\text{BER} = \mathbf{\frac{1}{2}\text{erfc}\left(\frac{1}{2}\sqrt{\frac{E_b}{N_0}}\right)}$$
   * *(Nota: se definida em função da energia **média** por bit equiprovável $\overline{E_b} = \frac{1}{2}A^2 T_b = E_b/2$, a expressão equivalente é $\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{\overline{E_b}}{2N_0}}\right)$).*

---

## Questão $7$

**Enunciado:**
Considere a transmissão de pulsos binários do tipo bipolar NRZ a uma taxa de $100\text{ Mbits/s}$ através de um cabo que atenua a potência do sinal em $80\text{ dB}$ entre o transmissor e o receptor. Os pulsos são detectados por um receptor baseado em filtro casado. Suponha o canal como sendo Gaussiano com $N_0 = 10^{-18}\text{ W/Hz}$. Qual a mínima potência média (em $\text{dBm}$) que deve ser transmitida para manter a probabilidade de erro de bit no receptor abaixo de $10^{-6}$?

### Resolução

Para sinalização polar/antipodal ($\pm A$) com filtro casado em canal AWGN:

1. **Relação $E_b/N_0$ mínima para $\text{BER} \le 10^{-6}$:**
   $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) \le 10^{-6} \implies \text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right) \le 2 \times 10^{-6}$$
   $$\sqrt{\frac{E_b}{N_0}} \ge 3{,}361 \implies \frac{E_b}{N_0} \ge (3{,}361)^2 \approx 11{,}30 \quad (10{,}53\text{ dB})$$

2. **Potência média mínima recebida ($P_{r,\min}$):**
   $$E_b = 11{,}30 \cdot N_0 = 11{,}30 \cdot 10^{-18}\text{ J}$$
   $$P_{r,\min} = E_b \cdot R_b = \left(11{,}30 \cdot 10^{-18}\right) \cdot \left(100 \cdot 10^6\right) = 1{,}13 \cdot 10^{-9}\text{ W}$$
   $$P_{r,\min}[\text{dBm}] = 10\log_{10}\left(\frac{1{,}13 \cdot 10^{-9}}{10^{-3}}\right) = 10\log_{10}\left(1{,}13 \cdot 10^{-6}\right) \approx -59{,}47\text{ dBm}$$

3. **Potência média mínima transmitida ($P_{t,\min}$, com atenuação $L = 80\text{ dB}$):**
   $$P_{t,\min}[\text{dBm}] = P_{r,\min}[\text{dBm}] + L[\text{dB}] = -59{,}47 + 80 = \mathbf{20{,}53\text{ dBm}}$$
   *(Em escala linear: $P_{t,\min} = 1{,}13 \cdot 10^{-9} \cdot 10^{80/10} = 0{,}113\text{ W} = 113\text{ mW}$).*

---

## Questão $8$

**Enunciado:**
Um sinal de vídeo analógico de $500\text{ kHz}$ de largura de banda é digitalizado e transmitido através de um sistema $2$-PAM de transmissão digital em banda base com resposta em frequência do tipo cosseno elevado como mostrado na Figura 2. Determine:

* **(a)** O fator de *roll-off* da resposta do sistema.
* **(b)** A máxima taxa de transmissão, em $\text{bits/s}$, que pode ser usada pelo sistema sem que haja interferência intersimbólica na recepção.
* **(c)** A máxima relação sinal-ruído de quantização que pode ser conseguida na digitalização do sinal analógico.

### Resolução

#### (a) Fator de *roll-off* ($\alpha$)

Da Figura 2 (espectro em banda base do cosseno elevado):
* Frequência de corte de meia amplitude ($P(f) = T/2$, frequência de Nyquist): $f_0 = \frac{1}{2T} = 2{,}5\text{ MHz}$.
* Largura de banda absoluta onde $P(f)$ vai a zero: $B = f_0(1 + \alpha) = 3{,}75\text{ MHz}$ (e fim da banda plana em $f_0(1 - \alpha) = 1{,}25\text{ MHz}$).

$$\alpha = \frac{B - f_0}{f_0} = \frac{3{,}75 - 2{,}5}{2{,}5} = \frac{1{,}25}{2{,}5} = \mathbf{0{,}5}$$

#### (b) Máxima taxa de transmissão sem interferência intersimbólica ($R_{b,\max}$)

* **Máxima taxa de símbolos ($R_{s,\max}$):**
  $$R_{s,\max} = \frac{1}{T} = 2f_0 = \frac{2B}{1 + \alpha} = \frac{2 \cdot 3{,}75\text{ MHz}}{1 + 0{,}5} = 5\text{ Mbaud}$$
* **Máxima taxa de bits ($2$-PAM $\implies \log_2(2) = 1\text{ bit/símbolo}$):**
  $$R_{b,\max} = R_{s,\max} \cdot \log_2(2) = 5 \cdot 10^6 \cdot 1 = \mathbf{5\text{ Mbps}}$$

#### (c) Máxima relação sinal-ruído de quantização ($\text{SNR}_{Q,\max}$)

* **Taxa de amostragem mínima do sinal de vídeo ($W = 500\text{ kHz}$):**
  $$f_{s,\min} = 2W = 2 \cdot 500\text{ kHz} = 10^6\text{ amostras/s}$$
* **Número máximo de bits por amostra ($n_{\max}$):**
  $$n_{\max} = \frac{R_{b,\max}}{f_{s,\min}} = \frac{5 \cdot 10^6}{10^6} = 5\text{ bits/amostra}$$
* **Relação sinal-ruído de quantização máxima (sinal senoidal de plena escala):**
  $$\text{SNR}_{Q,\max} = \frac{3}{2} \cdot 2^{2n_{\max}} = 1{,}5 \cdot 2^{10} = 1536 \implies \text{SNR}_{Q,\text{dB}} = 10\log_{10}(1536) \approx \mathbf{31{,}86\text{ dB}}$$

---

## Questão $9$

**Enunciado:**
Um sinal de áudio limitado em banda a $15\text{ kHz}$ será digitalizado utilizando um quantizador uniforme e transmitido através de um sistema de transmissão digital em banda base. A relação sinal-ruído de quantização deve ser superior a $95\text{ dB}$. O sistema de transmissão digital tem resposta de frequência do tipo cosseno elevado com fator de *roll-off* $\alpha = 0{,}2$ para eliminar a interferência intersimbólica.

* **(a)** Determine o diagrama de espaço de sinal a ser utilizado considerando que o canal de comunicação tem $100\text{ kHz}$ de largura de banda e visando maximizar a eficiência de potência do sistema de comunicação.
* **(b)** Determine a potência média que deve ter o sinal na entrada do receptor para se obter uma taxa de erro de bits ($\text{BER}$) de pelo menos $10^{-6}$. Considere um canal Gaussiano com $N_0 = 10^{-12}\text{ W/Hz}$.

### Resolução

#### (a) Diagrama de espaço de sinal ($M$-PAM)

1. **Número de bits por amostra para $\text{SNR}_{Q,\text{dB}} > 95\text{ dB}$:**
   $$1{,}76 + 6{,}02\,n > 95 \implies n > \frac{93{,}24}{6{,}02} \approx 15{,}49 \implies n = 16\text{ bits/amostra}$$
2. **Taxa de bits mínima ($W = 15\text{ kHz} \implies f_{s,\min} = 2W = 30\text{ kHz}$):**
   $$R_b = n \cdot f_{s,\min} = 16 \cdot 30\,000 = 480\,000\text{ bits/s} = 480\text{ kbps}$$
3. **Ordem de modulação $M$-PAM em canal passa-baixas de $B = 100\text{ kHz}$ com $\alpha = 0{,}2$:**
   $$\eta_{\text{exigida}} = \frac{R_b}{B} = \frac{480\text{ kbps}}{100\text{ kHz}} = 4{,}8\text{ bit/s/Hz}$$
   $$\eta_{\text{PAM}} = \frac{2\log_2 M}{1 + \alpha} \ge 4{,}8 \implies \log_2 M \ge \frac{4{,}8 \cdot 1{,}2}{2} = 2{,}88 \implies \log_2 M = 3 \implies M = 2^3 = \mathbf{8}$$
   Para maximizar a eficiência de potência, escolhe-se a menor ordem admissível: **$8$-PAM** (constelação $1\text{D}$ simétrica com $8$ níveis espaçados de $d$: $\left\{\pm\frac{d}{2},\; \pm\frac{3d}{2},\; \pm\frac{5d}{2},\; \pm\frac{7d}{2}\right\}$).

#### (b) Potência média mínima na entrada do receptor ($P_r$) para $\text{BER} \le 10^{-6}$

1. **Relação $E_b/N_0$ mínima para $8$-PAM ($M = 8$, mapeamento Gray):**
   $$\text{BER} \approx \frac{M - 1}{M\log_2 M}\text{erfc}\left(\sqrt{\frac{3\log_2 M}{M^2 - 1}\frac{E_b}{N_0}}\right) = \frac{7}{8 \cdot 3}\text{erfc}\left(\sqrt{\frac{3 \cdot 3}{63}\frac{E_b}{N_0}}\right) = \frac{7}{24}\text{erfc}\left(\sqrt{\frac{E_b}{7N_0}}\right) \le 10^{-6}$$
   $$\text{erfc}\left(\sqrt{\frac{E_b}{7N_0}}\right) \le \frac{24}{7} \times 10^{-6} \approx 3{,}429 \times 10^{-6} \implies \sqrt{\frac{E_b}{7N_0}} \ge 3{,}280$$
   $$\frac{E_b}{N_0} \ge 7 \cdot (3{,}280)^2 \approx 75{,}31 \quad (18{,}77\text{ dB})$$

2. **Potência média recebida ($P_r$):**
   $$P_r = E_b \cdot R_b = \left(\frac{E_b}{N_0}\right) \cdot N_0 \cdot R_b = 75{,}31 \cdot 10^{-12} \cdot 480 \cdot 10^3 \approx \mathbf{36{,}15\text{ mW}}$$

---

## Questão $10$

**Enunciado:**
Deseja-se projetar modems discados. Assuma, para isso, que você dispõe de um canal passa-baixas ideal com $3\text{ kHz}$ de largura de banda, e que você vai usar uma modulação $M$-PAM. Você vai precisar das curvas de probabilidade de erro de modulações $M$-PAM, mostradas na Figura 3.

* **(a)** Você dispõe de uma relação sinal-ruído na recepção, $E_b/N_0 = 10\text{ dB}$, e você deseja uma taxa de erro de bits menor que $0{,}004$. Que constelação você usaria para maximizar a taxa de bits dadas estas restrições?
* **(b)** Qual a maior taxa de bits que pode ser transmitida neste canal usando esta constelação, em termos de bits por segundo?
* **(c)** Qual pulso formatador atinge esta taxa, eliminando a interferência intersimbólica?
* **(d)** Agora, você precisa transmitir $18\text{ kbps}$ com uma probabilidade de erro menor que $10^{-5}$. Qual valor de $E_b/N_0$ é necessário visando maximizar a eficiência de potência?
* **(e)** Supondo agora uma $E_b/N_0 = 15\text{ dB}$ e uma probabilidade de erro inferior a $10^{-6}$, qual é a maior taxa de bits que podemos atingir se usarmos um cosseno elevado com *roll-off* $\alpha = 0{,}25$?

### Resolução

#### (a) Constelação para $E_b/N_0 = 10\text{ dB}$ e $\text{BER} < 0{,}004$ ($4 \times 10^{-3}$)

Consultando a Figura 3 em $E_b/N_0 = 10\text{ dB}$:
* **$2$-PAM:** $\text{BER} \approx 3{,}9 \times 10^{-6} < 4 \times 10^{-3}$ (atende).
* **$4$-PAM:** $\text{BER} \approx 1{,}8 \times 10^{-3} < 4 \times 10^{-3}$ (atende).
* **$8$-PAM:** $\text{BER} \approx 2{,}5 \times 10^{-2} > 4 \times 10^{-3}$ (não atende).

Para maximizar a taxa de bits, utiliza-se a constelação **$4$-PAM**.

#### (b) Maior taxa de bits neste canal ($B = 3\text{ kHz}$, $4$-PAM)

Em um canal passa-baixas ideal de banda $B = 3\text{ kHz}$, a máxima taxa de símbolos sem IIS é $R_{s,\max} = 2B = 6\text{ kbaud}$:

$$R_{b,\max} = R_{s,\max} \cdot \log_2(4) = 6000 \cdot 2 = \mathbf{12\,000\text{ bits/s}} \quad (\mathbf{12\text{ kbps}})$$

#### (c) Pulso formatador ideal

Pulso **cosseno elevado com fator de *roll-off* $\alpha = 0$** (pulso ideal de Nyquist, $p(t) = \text{sinc}(t/T_s)$).

#### (d) $E_b/N_0$ necessário para $R_b = 18\text{ kbps}$ e $\text{BER} < 10^{-5}$

* **Eficiência espectral exigida:**
  $$\eta_{\text{exigida}} = \frac{R_b}{B} = \frac{18\text{ kbps}}{3\text{ kHz}} = 6\text{ bit/s/Hz}$$
* **Menor ordem $M$-PAM ($\alpha = 0$):**
  $$\eta_{\text{PAM}} = 2\log_2 M \ge 6 \implies \log_2 M \ge 3 \implies M = 2^3 = 8 \quad (\mathbf{8\text{-PAM}})$$
* **Leitura na Figura 3 ($8$-PAM em $\text{BER} = 10^{-5}$):**
  $$\frac{E_b}{N_0} \approx \mathbf{17{,}5\text{ dB}}$$

#### (e) Maior taxa de bits para $E_b/N_0 = 15\text{ dB}$, $\text{BER} < 10^{-6}$ e $\alpha = 0{,}25$

1. **Constelação escolhida (Figura 3 em $E_b/N_0 = 15\text{ dB}$):**
   * **$4$-PAM:** $\text{BER} \approx 1{,}8 \times 10^{-7} < 10^{-6}$ (atende).
   * **$8$-PAM:** $\text{BER} \approx 7{,}5 \times 10^{-4} > 10^{-6}$ (não atende).
   Logo, a maior ordem admissível é **$4$-PAM** ($\log_2(4) = 2\text{ bits/símbolo}$).

2. **Máxima taxa de bits com $B = 3\text{ kHz}$ e $\alpha = 0{,}25$:**
   $$R_s = \frac{2B}{1 + \alpha} = \frac{2 \cdot 3000}{1 + 0{,}25} = 4800\text{ símbolos/s}$$
   $$R_b = R_s \cdot \log_2(4) = 4800 \cdot 2 = \mathbf{9600\text{ bits/s}}$$

---
---

# Formulário para Prova — Amostragem, Quantização, PCM e Banda Base

## 1. Amostragem Ideal e Reconstrução de Sinais

* **Pares de Fourier Fundamentais:**
  $$\text{sinc}(u) = \frac{\sin(\pi u)}{\pi u}, \qquad \text{rect}\left(\frac{t}{T}\right) \leftrightarrow T\,\text{sinc}(fT), \qquad \text{sinc}^2(Bt) \leftrightarrow \frac{1}{B}\Lambda\left(\frac{f}{B}\right)$$
* **Espectro do Sinal Amostrado Idealmente ($f_s = 1/T_s$):**
  $$x_\delta(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\delta(t - nT_s) \quad \longleftrightarrow \quad X_\delta(f) = f_s \sum_{n=-\infty}^{\infty} X(f - n f_s)$$
* **Teorema da Amostragem de Nyquist (sinal passa-baixas de banda $B$ ou $W$):**
  $$f_s \ge 2W \quad (\text{Taxa de Nyquist: } f_N = 2W), \qquad \text{Banda do filtro de reconstrução: } W \le B_{\text{filtro}} \le f_s - W$$
* **Fórmula de Interpolação Ideal (Whittaker–Shannon):**
  $$\hat{x}(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\text{sinc}\left(\frac{t - nT_s}{T_s}\right) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\text{sinc}\left(\frac{t}{T_s} - n\right)$$
* **Energia e Potência de Sinais:**
  $$E_x = \int_{-\infty}^{\infty} |x(t)|^2\,dt = T_s \sum_{n=-\infty}^{\infty} |x(nT_s)|^2 \quad (\text{sinal de energia se } 0 < E_x < \infty)$$
  $$P_x = E[X^2] = \int_{-\infty}^{\infty} x^2 f_X(x)\,dx \quad (\text{processo aleatório}), \qquad P_x = \sum_i \frac{A_i^2}{2} \quad (\text{soma de senoides ortogonais})$$

## 2. Quantização Uniforme e Sistemas PCM / TDM

* **Níveis de Quantização ($L$), Passo ($\Delta$) e Erro Máximo ($|e_{\max}|$):**
  $$L = 2^n, \qquad \Delta = \frac{V_{pp}}{L} = \frac{2m_{\max}}{2^n}, \qquad |e_{\max}| = \frac{\Delta}{2} = \frac{m_{\max}}{2^n}$$
* **Variância (Potência Média) do Erro de Quantização Uniforme:**
  $$\sigma_q^2 = \frac{\Delta^2}{12} = \frac{V_{pp}^2}{12 \cdot 2^{2n}} = \frac{m_{\max}^2}{3 \cdot 2^{2n}}$$
* **Relação Sinal-Ruído de Quantização ($\text{SNR}_Q$):**
  $$\text{SNR}_Q = \frac{P_x}{\sigma_q^2} = \frac{3 P_x}{m_{\max}^2} \cdot 2^{2n}, \qquad \text{SNR}_{Q,\text{dB}} = 10\log_{10}(\text{SNR}_Q)$$
  * **Caso particular — Sinal senoidal de plena escala ($A = m_{\max} \implies P_x = m_{\max}^2/2$):**
    $$\text{SNR}_Q = \frac{3}{2} \cdot 2^{2n} \quad \Longleftrightarrow \quad \text{SNR}_{Q,\text{dB}} = 1{,}76 + 6{,}02\,n \quad [\text{dB}]$$
* **Taxa de Transmissão PCM e Multiplexação TDM ($N_{\text{canais}}$):**
  $$R_b = n \cdot f_s \quad [\text{bits/s}], \qquad R_{b,\text{TDM}} = N_{\text{canais}} \cdot n \cdot f_s \quad [\text{bits/s}]$$

## 3. Transmissão Digital em Banda Base (Critério de Nyquist e Cosseno Elevado)

* **Taxas de Símbolos ($R_s$) e de Bits ($R_b$):**
  $$R_s = \frac{1}{T_s} = \frac{R_b}{\log_2(M)}, \qquad R_b = R_s \log_2(M)$$
* **Largura de Banda ($B$) e Eficiência Espectral ($\eta = R_b/B$) — Cosseno Elevado ($\alpha \in [0, 1]$):**
  * **Frequência de Nyquist ($6\text{ dB}$):** $f_0 = \frac{1}{2T_s} = \frac{R_s}{2}$
  * **Canal Passa-Baixas ($M$-PAM em banda base):**
    $$B = f_0(1 + \alpha) = \frac{R_s(1 + \alpha)}{2} \implies R_{s,\max} = \frac{2B}{1 + \alpha}, \qquad \eta_{\text{PAM}} = \frac{2\log_2(M)}{1 + \alpha}$$
  * **Canal Passa-Faixa ($M$-PSK, $M$-QAM):**
    $$B = R_s(1 + \alpha) \implies R_{s,\max} = \frac{B}{1 + \alpha}, \qquad \eta = \frac{\log_2(M)}{1 + \alpha}$$
* **Condição de Filtro Casado e Raiz de Cosseno Elevado (RRC):**
  $$P(f) = G(f)H(f)C(f) \quad \xrightarrow{|H(f)| = 1,\; C(f) = G^*(f)} \quad |G(f)| = |C(f)| = \sqrt{|P(f)|}$$

## 4. Desempenho de Erro ($\text{BER}$) em Banda Base e Balanço de Enlace

* **Fórmula Geral Binária com Filtro Casado em Canal AWGN ($S_w(f) = N_0/2$):**
  $$\text{BER} = Q\left(\frac{d_{12}}{\sqrt{2N_0}}\right) = \frac{1}{2}\text{erfc}\left(\frac{d_{12}}{2\sqrt{N_0}}\right), \qquad d_{12}^2 = \int_0^{T_b} \left[s_1(t) - s_2(t)\right]^2 dt$$
* **Códigos de Linha Binários NRZ (pulso de amplitude $A$ e duração $T_b$):**
  * **NRZ Polar / Antipodal ($\pm A$, $E_b = A^2 T_b$, $d_{12} = 2\sqrt{E_b}$):**
    $$\text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{E_b}{N_0}}\right)$$
  * **NRZ Unipolar ($s_1 = A,\; s_2 = 0$, $d_{12} = A\sqrt{T_b}$):**
    $$\text{BER} = \frac{1}{2}\text{erfc}\left(\frac{1}{2}\sqrt{\frac{E_b}{N_0}}\right) \quad (\text{com } E_b = A^2 T_b) \quad \Longleftrightarrow \quad \text{BER} = \frac{1}{2}\text{erfc}\left(\sqrt{\frac{\overline{E_b}}{2N_0}}\right) \quad (\text{com } \overline{E_b} = E_b/2)$$
* **Modulação $M$-PAM em Banda Base (mapeamento Gray):**
  $$d_{\min} = \sqrt{\frac{12 E_s}{M^2 - 1}} = \sqrt{\frac{12 E_b \log_2(M)}{M^2 - 1}}$$
  $$\text{BER} \approx \frac{M - 1}{M\log_2(M)}\text{erfc}\left(\sqrt{\frac{3\log_2(M)}{M^2 - 1}\frac{E_b}{N_0}}\right)$$
* **Potência Recebida ($P_r$) e Potência Transmitida ($P_t$):**
  $$P_r = E_b R_b = \left(\frac{E_b}{N_0}\right) N_0 R_b, \qquad P_t[\text{dBm}] = P_r[\text{dBm}] + L[\text{dB}], \qquad P[\text{dBm}] = 10\log_{10}\left(\frac{P[\text{W}]}{10^{-3}}\right)$$