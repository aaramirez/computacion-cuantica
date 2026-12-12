---
titulo: "La transformada cuántica de Fourier y la estimación de fase"
curso: "Computación cuántica"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La transformada cuántica de Fourier y la estimación de fase

*Casi todos los algoritmos cuánticos que dan una ventaja exponencial esconden la misma herramienta: la transformada cuántica de Fourier, que convierte un período escondido en una amplitud que se puede medir. En este capítulo recuerdas la transformada discreta de Fourier, demuestras que un circuito de unas n² compuertas la implementa sobre las amplitudes de n qubits, entiendes por qué eso no sirve para calcular la transformada de una hoja de datos, y la usas para leer el autovalor de una compuerta unitaria con la estimación de fase. El simulador gana la transformada cuántica de Fourier y su inversa, y la estimación de fase queda lista para ser el motor del algoritmo de Shor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: el simulador ya tiene qubits, compuertas, medición y las cajas de Grover. En este capítulo gana el bloque que más se reutiliza después: la transformada cuántica de Fourier (QFT, del inglés Quantum Fourier Transform) y su inversa, con un laboratorio que muestra los picos que salen de un estado periódico y otro que lee una fase escondida. Todo lo que sigue, el [algoritmo de Shor](https://aaramirez.github.io/computacion-cuantica/09-shor.html) incluido, es estas dos piezas bien conectadas.*

## La transformada discreta de Fourier en una línea

Una analogía: tocas un acorde en una guitarra y grabas el sonido. La grabación es una lista de números (la presión del aire en cada instante) y, a simple vista, no se ve qué notas suenan. La **transformada de Fourier** convierte esa lista en otra: cuánto hay de cada frecuencia. Una nota pura que se repite cada $r$ muestras aparece como un pico en la frecuencia $1/r$. Pasar del tiempo a la frecuencia es leer los períodos escondidos.

La versión para $N$ datos es la **transformada discreta de Fourier** (*discrete Fourier transform*, DFT). Con $\omega = e^{2\pi i/N}$, una raíz $N$-ésima de la unidad ($\omega^N = 1$; para $N = 8$, las ocho de la figura), la DFT lleva el vector $(x_0, \ldots, x_{N-1})$ al vector $(y_0, \ldots, y_{N-1})$ con

$$
y_k = \frac{1}{\sqrt{N}} \sum_{j=0}^{N-1} \omega^{jk}\, x_j .
$$

Es la matriz $F$ con entrada $F_{kj} = \omega^{jk}/\sqrt{N}$. Con $N = 4$ y $\omega = i$ son los números $1, i, -1, -i$ de la figura. Dos propiedades hacen que sirva para esto:

- **Es unitaria.** Las columnas de $F$ son ortonormales: el producto interno de las columnas $j$ y $j'$ es $\frac1N \sum_k \omega^{-jk}\omega^{j'k} = \frac1N \sum_k \omega^{(j'-j)k}$, que vale $1$ si $j = j'$ y $0$ si no (una suma geométrica de raíces de la unidad que da vuelta completa). Así que $F^\dagger F = I$ y es una compuerta cuántica legítima.
- **Convierte un período en un pico.** Si $x$ es periódico con período $r$ (y $r$ divide a $N$), $y$ tiene picos en los múltiplos de $N/r$ y es cero en el resto. Es el ejemplo de la guitarra: un período $r$ en el tiempo es una frecuencia $N/r$ en el espectro. Lo comprobarás con números en el laboratorio de abajo.

*Diagrama: **La DFT en una línea.** A la izquierda, las ocho raíces octavas de la unidad $\omega^k$ con $\omega = e^{2\pi i/8}$, equiespaciadas en el círculo unitario. A la derecha, la matriz de la DFT para $N = 4$: la entrada de la fila $j$ y la columna $k$ es $\omega^{jk}$ (con $\omega = i$), dividida entre $\sqrt{4} = 2$. Las entradas de la primera fila y la primera columna son 1; las demás recorren $i$, $-1$ y $-i$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-diagrama-1))

Clásicamente, la transformada rápida (**FFT**, *fast Fourier transform*) calcula la DFT de $N$ datos en unas $N \log N$ operaciones. Con $N = 2^n$ son unas $n\,2^n$. La pregunta de la sección siguiente es si un circuito cuántico puede hacer algo parecido sobre las **amplitudes**. El repaso de álgebra lineal necesario (matrices unitarias, bases ortonormales) está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

## La QFT como circuito: Hadamard, rotaciones controladas e intercambios

La **QFT**, la transformada cuántica de Fourier, es esa misma matriz $F$ aplicada a las amplitudes de $n$ qubits, con $N = 2^n$:

$$
\mathrm{QFT}\,|j\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} e^{2\pi i\, jk/N}\, |k\rangle, \qquad \text{y por linealidad}\quad \sum_j x_j|j\rangle \mapsto \sum_k y_k|k\rangle .
$$

Las amplitudes de entrada son $x_j$ y las de salida, los $y_k$ de la DFT. La sorpresa es que hay un circuito con del orden de $n^2$ compuertas, exponencialmente menos que los $n\,2^n$ pasos de la FFT. Para verlo hay que escribir $j$ y $k$ en binario. Con la convención del curso, el qubit 0 es el bit más significativo: $j = j_1 j_2 \ldots j_n$ vale $\sum_{l=1}^{n} j_l\,2^{n-l}$. Usaremos también la **fracción binaria** $0.j_l j_{l+1}\ldots j_n = \sum_{m=1}^{n-l+1} j_{l+m-1}\,2^{-m}$.

**Teorema 8.1** (Fórmula del producto de la QFT). Para $j = j_1 \ldots j_n$ en binario,

$$
\mathrm{QFT}\,|j_1 \ldots j_n\rangle = \frac{1}{\sqrt{2^n}}\;\big(|0\rangle + e^{2\pi i\,0.j_n}|1\rangle\big)\otimes\big(|0\rangle + e^{2\pi i\,0.j_{n-1}j_n}|1\rangle\big)\otimes\cdots\otimes\big(|0\rangle + e^{2\pi i\,0.j_1 j_2\ldots j_n}|1\rangle\big),
$$

y el resultado es un estado **producto**: cada qubit queda solo, sin entrelazamiento con los demás.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#c8-producto).** Escribe $k = k_1\ldots k_n$ en binario, así que $\frac{k}{2^n} = \sum_{m=1}^{n} k_m\,2^{-m}$. Entonces

$$
e^{2\pi i\,jk/2^n} = \prod_{m=1}^{n} e^{2\pi i\, j\,k_m\,2^{-m}},
$$

y la suma sobre todos los $k$ se **factoriza**, porque cada $k_m$ aparece solo en su factor:

$$
\mathrm{QFT}\,|j\rangle = \frac{1}{\sqrt{2^n}} \sum_{k_1,\ldots,k_n \in \{0,1\}} \ \bigotimes_{m=1}^{n} e^{2\pi i\,j\,k_m\,2^{-m}}\,|k_m\rangle = \bigotimes_{m=1}^{n} \frac{|0\rangle + e^{2\pi i\, j/2^m}\,|1\rangle}{\sqrt{2}} .
$$

Falta ver cuánto vale $e^{2\pi i\,j/2^m}$. Como $e^{2\pi i} = 1$, solo importa la parte fraccionaria de $j/2^m$, y esa depende solo de los últimos $m$ bits de $j$: $j/2^m \bmod 1 = 0.j_{n-m+1}\ldots j_n$. Así el factor $m$ es $\big(|0\rangle + e^{2\pi i\,0.j_{n-m+1}\ldots j_n}|1\rangle\big)/\sqrt2$, que son exactamente los factores del enunciado (el primero, con $m = 1$, depende solo de $j_n$; el último, con $m = n$, de todos los bits). $\blacksquare$

∎

De esa fórmula sale el circuito, en una línea por qubit. Toma el qubit $q_0$ (que tiene $j_1$):

1. Una **Hadamard** lo lleva a $(|0\rangle + e^{2\pi i\,0.j_1}|1\rangle)/\sqrt2$, porque $e^{2\pi i\, 0.j_1} = e^{i\pi j_1} = (-1)^{j_1}$ y $H|j_1\rangle = (|0\rangle + (-1)^{j_1}|1\rangle)/\sqrt2$.
2. Una **rotación de fase controlada** por $q_1$ (que tiene $j_2$) le suma la fase $e^{2\pi i\,j_2/4}$ cuando $j_2 = 1$: el exponente pasa de $0.j_1$ a $0.j_1 j_2$. Esa compuerta es $R_2 = \mathrm{diag}(1, e^{2\pi i/2^2}) = S$.
3. Lo mismo con $q_2$ y $R_3 = \mathrm{diag}(1, e^{2\pi i/2^3}) = T$, y así hasta $q_{n-1}$ con $R_n$: al final el exponente es $0.j_1 j_2\ldots j_n$, el factor $m = n$ de la fórmula.

Luego se repite con $q_1$ (una Hadamard y las rotaciones $R_2, \ldots, R_{n-1}$ controladas por los qubits siguientes, que deja el factor $m = n-1$), después con $q_2$, y así hasta el último, que solo recibe una Hadamard (factor $m = 1$). El resultado tiene los factores en el orden **inverso**: el qubit de arriba lleva el factor $m = n$ y el de abajo, el $m = 1$. Se corrige con $\lfloor n/2 \rfloor$ compuertas de **intercambio** (*SWAP*) al final.

*Diagrama: **La QFT de 4 qubits.** Para cada qubit, de arriba abajo: una Hadamard y las rotaciones $R_k = \mathrm{diag}(1, e^{2\pi i/2^k})$ controladas por los qubits de más abajo ($R_2, R_3, R_4$ sobre $q_0$; $R_2, R_3$ sobre $q_1$; $R_2$ sobre $q_2$; solo una Hadamard en $q_3$). Al final, dos intercambios invierten el orden de los qubits. En total son 4 Hadamard, 6 rotaciones controladas y 2 intercambios: del orden de $n^2$ compuertas.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-diagrama-2))

La cuenta general: $n$ Hadamard, $n(n-1)/2$ rotaciones y $\lfloor n/2 \rfloor$ intercambios, es decir $O(n^2)$ compuertas, contra $O(n\,2^n)$ de la FFT. Con 20 qubits ($N = 10^6$ amplitudes) son unas 220 compuertas. En la práctica se pueden **omitir** las rotaciones de ángulo muy pequeño (las $R_k$ con $k$ grande) sin perder casi nada: es la QFT aproximada de Coppersmith ([artículo](https://arxiv.org/abs/quant-ph/0201067)), que baja el costo a unas $O(n \log n)$ compuertas y es la que se usa en máquinas reales. Aviso de ordenación: Qiskit usa el orden de qubits inverso al de este curso (explicado en el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html)); su `QFTGate` equivale a la misma matriz $F$ y sirve igual, porque la matriz de la QFT se define sobre el índice entero $j$.

> **Laboratorio interactivo: La QFT de un estado periódico: elige el período y mira los picos en el histograma de salida**
>
> Elige el período r de la entrada (picos de amplitud igual separados r lugares en un registro de 4 qubits) y mira la salida del circuito de la QFT: con r = 4 salen picos exactos en 0, 4, 8 y 12, cada uno con probabilidad 1/4; con r = 2, dos picos en 0 y 8; con r = 8, ocho picos en los pares. Si r no divide a 16 (por ejemplo r = 3 o 5), los picos se reparten alrededor de los múltiplos de 16/r. Cambia el desplazamiento s y mira que solo cambian las fases (los colores), no el histograma.
>
> La entrada es la superposición uniforme de los x = s, s + r, s + 2r… menores que 16. El circuito de la QFT (H, rotaciones controladas e intercambios, sobre 4 qubits) la convierte en picos en múltiplos de 16/r. Si r divide a 16 (1, 2, 4, 8, 16) los picos son exactos; si no, la energía se reparte alrededor de los múltiplos de 16/r. El desplazamiento s cambia solo la **fase** de la salida (los colores), no el histograma: por eso la QFT sirve para leer un período sin saber dónde empieza.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-lab-1

*Diagrama: **Cada período de la entrada da picos separados $16/r$ en la salida.** Con $N = 16$: período $r = 2$ (entrada con ocho picos, los pares) da dos picos en 0 y 8, de probabilidad $1/2$; $r = 4$ da cuatro picos en 0, 4, 8 y 12, de $1/4$; $r = 8$ (entrada con dos picos, en 0 y 8) da ocho picos en los pares, de $1/8$. Cuanto más corto el período de la entrada, más separados quedan los picos de la salida.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-diagrama-3))

## Por qué la QFT no acelera calcular la DFT de un vector de datos

La comparación $O(n^2)$ contra $O(n\,2^n)$ tienta a decir que la QFT calcula la DFT exponencialmente más rápido. **No es cierto**, y la razón enseña dónde está la ventaja cuántica.

- **Entrada.** Para usarla sobre datos $x_0, \ldots, x_{N-1}$ hay que **preparar** el estado $\sum_j x_j|j\rangle$ (normalizado). En general, cargar $N$ números arbitrarios en las amplitudes cuesta del orden de $N$ operaciones: tanto como leer los datos. Si el estado lo prepara un algoritmo con una fórmula corta (como el peine periódico de Shor), no hay ese costo.
- **Salida.** El resultado es el estado $\sum_k y_k|k\rangle$, pero las amplitudes **no se pueden leer**: medir da un solo $k$, con probabilidad $|y_k|^2$ (el [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html): medir destruye la superposición). Para estimar todos los $y_k$ habría que repetir el cálculo del orden de $N$ veces.

Entonces la QFT **no** es un sustituto de la FFT para analizar una grabación o una imagen. Sirve cuando la entrada se prepara de manera eficiente y de la salida solo se necesita **una muestra**: justo los problemas de «¿cuál es el período?» o «¿cuál es el autovalor?», que son las dos secciones siguientes. Ese es el patrón de los algoritmos con ventaja, y también de sus límites: la rapidez está en lo que se hace con las amplitudes por dentro, no en el costo de entrarlas o sacarlas.

## Autovectores y autovalores de un unitario

Para la estimación de fase hace falta recordar un concepto de álgebra lineal (completo en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Un **autovector** (*eigenvector*) $|u\rangle$ de una matriz $U$ es uno que $U$ solo multiplica por un número, el **autovalor** (*eigenvalue*):

$$
U|u\rangle = \lambda\,|u\rangle .
$$

Si $U$ es unitaria, el autovalor tiene módulo 1: $|\lambda|^2\langle u|u\rangle = \langle u|U^\dagger U|u\rangle = \langle u|u\rangle$. Así que siempre se puede escribir

$$
\lambda = e^{2\pi i\,\varphi}, \qquad \varphi \in [0, 1),
$$

y el número que importa es la **fase** $\varphi$, una fracción de vuelta. Ejemplos: la compuerta $T = \mathrm{diag}(1, e^{i\pi/4})$ tiene el autovector $|1\rangle$ con autovalor $e^{i\pi/4} = e^{2\pi i \cdot 1/8}$, es decir $\varphi = 1/8$; $Z$ tiene $|1\rangle$ con $\varphi = 1/2$; $S$, con $\varphi = 1/4$.

> **Imagínalo así.** Piensa en una manecilla de reloj que cada vez que aplicas $U$ gira una fracción $\varphi$ de vuelta. Aplicar $U$ dos veces la gira $2\varphi$, $U^x$ la gira $x\varphi$. Si no sabes cuánto gira por vez, basta con ver dónde queda después de 1, 2, 4, 8 aplicaciones, ya que cada una duplica el ángulo y da un bit más de $\varphi$. Eso es la estimación de fase: medir esa fracción de vuelta con tantos bits de precisión como relojes tengas.

El retroceso de fase del [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html) da el ladrillo: una compuerta $U$ **controlada** por un qubit de control, aplicada a un autovector $|u\rangle$, no cambia a $|u\rangle$ (ya es autovector) y le «patea» la fase al control:

$$
(|0\rangle + |1\rangle)|u\rangle\ \longmapsto\ (|0\rangle + e^{2\pi i\,\varphi}|1\rangle)|u\rangle .
$$

El control aprende $\varphi$ como una fase relativa. Lo que falta es leerla.

## Estimación de fase cuántica (QPE)

La **estimación de fase cuántica** (*Quantum Phase Estimation*, QPE; Kitaev, 1995, [artículo](https://arxiv.org/abs/quant-ph/9511026)) lee $\varphi$ con $t$ qubits de lectura. Se tiene la compuerta $U$ (de la que se sabe aplicar $U^{2^j}$ controlada), un autovector $|u\rangle$ y un registro de $t$ qubits en $|0\rangle$:

1. **Hadamard** en los $t$ qubits de lectura: $\frac{1}{\sqrt{2^t}}\sum_{x=0}^{2^t-1}|x\rangle|u\rangle$.
2. **Controlled-$U^{2^j}$**: el qubit de lectura $j$ controla $U^{2^{t-1-j}}$ sobre $|u\rangle$. Cada término $|x\rangle$ recibe el factor $e^{2\pi i\,\varphi x}$ (la suma de los pesos $2^{t-1-j}$ de los bits de $x$ en 1 es $x$). Queda $\frac{1}{\sqrt{2^t}}\sum_x e^{2\pi i\,\varphi x}|x\rangle\,|u\rangle$.
3. **QFT inversa** sobre los $t$ qubits de lectura.
4. **Medir** esos $t$ qubits: sale un entero $y$ y la estimación es $\varphi \approx y/2^t$.

El paso 3 funciona porque el estado de la lectura es una QFT de algo simple. Si $\varphi = y_0/2^t$ para un entero $y_0$ (**fase exacta**), el estado es $\frac{1}{\sqrt{2^t}}\sum_x e^{2\pi i\,y_0 x/2^t}|x\rangle = \mathrm{QFT}|y_0\rangle$, y la inversa lo deja en $|y_0\rangle$ con probabilidad 1.

Con el ejemplo del curso, la compuerta $T$ (autovector $|1\rangle$, $\varphi = 1/8$) y $t = 3$ qubits de lectura: $2^3 \varphi = 1$, un entero, así que la lectura es $y = 001$ con **probabilidad 1**. Las compuertas controladas son $T^4 = Z$, $T^2 = S$ y $T$.

*Diagrama: **Estimación de fase para la compuerta $T$ con tres qubits de lectura.** Los qubits $q_0, q_1, q_2$ empiezan en $|0\rangle$ y reciben una Hadamard; el último cable guarda el autovector $|1\rangle$. $q_0$ controla $T^4 = Z$, $q_1$ controla $T^2 = S$ y $q_2$ controla $T$. Después, la QFT inversa y la medición de los tres qubits. Como $T$ tiene autovalor $e^{2\pi i \cdot 1/8}$, la lectura es $001$ con probabilidad 1.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-diagrama-4))

¿Y si el estado de entrada no es un autovector? Por linealidad, si $|\psi\rangle = \sum_u c_u|u\rangle$ es una combinación de autovectores, la QPE mide el autovalor de **uno** de ellos, elegido con probabilidad $|c_u|^2$. Eso es justo lo que aprovechará Shor: no necesita conocer los autovectores, solo partir de un estado que sea una mezcla de todos.

> **Laboratorio interactivo: Estimación de fase: mueve la fase oculta y el número de qubits de lectura y mira la precisión**
>
> Mueve la fase φ y los qubits de lectura t. El circuito se simula entero (H, controladas, QFT inversa) y el histograma muestra la probabilidad de cada lectura y. Con φ = 1/8 y t = 3 el pico es exacto y vale 1; con φ = 1/3, que no es una fracción binaria exacta, la probabilidad se reparte entre los vecinos y el mejor resultado ronda 0,68. Agrega qubits de lectura: la estimación gana un bit de precisión por cada uno.
>
> El circuito está simulado entero con el núcleo del curso: t qubits de lectura (arriba) y un qubit con el autovector |1⟩ de la fase P(2πφ) (abajo). El qubit de lectura j controla U elevada a 2^(t−1−j); la «patada de fase» deja en la lectura Σ e^(2πiφx)|x⟩ y la QFT inversa la convierte en un pico en y ≈ φ·2ᵗ. Si φ·2ᵗ es entero (φ = 1/8 con t ≥ 3) el pico es exacto y vale probabilidad 1; si no, la probabilidad queda repartida y la estimación y/2ᵗ tiene un error de hasta 1/2ᵗ⁺¹. Cada qubit de lectura que agregas duplica la resolución.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-lab-2

## Precisión y probabilidad de éxito

Casi ninguna fase es una fracción binaria exacta. Con $\varphi = 1/3$, por ejemplo, $2^t\varphi$ nunca es entero. La amplitud de medir $y$ es

$$
\alpha_y = \frac{1}{2^t}\sum_{x=0}^{2^t-1} e^{2\pi i\,(\varphi - y/2^t)\,x} = \frac{1}{2^t}\cdot\frac{1 - e^{2\pi i\,2^t\delta}}{1 - e^{2\pi i\,\delta}}, \qquad \delta = \varphi - \frac{y}{2^t},
$$

una suma geométrica, y su módulo es $|\alpha_y| = \dfrac{|\sin(\pi\,2^t\delta)|}{2^t\,|\sin(\pi\delta)|}$.

**Teorema 8.2** (Probabilidad de la mejor estimación). Sea $y$ el entero con $|\delta| = |\varphi - y/2^t| \le 2^{-(t+1)}$ (la mejor aproximación de $\varphi$ con $t$ bits). Entonces la QPE da ese $y$ con probabilidad

$$
P(y) = |\alpha_y|^2 \;\ge\; \frac{4}{\pi^2} \approx 0{,}405 .
$$

**Demostración · [Teorema 8.2](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#c8-qpe).** Para $x \in [0, \pi/2]$ se cumple $\sin x \ge \frac{2}{\pi}x$ (la cuerda de $\sin$ entre $0$ y $\pi/2$ queda por debajo de la curva, que es cóncava). Con $|\delta| \le 2^{-(t+1)}$, el argumento $\pi\,2^t|\delta|$ está en $[0, \pi/2]$, y entonces $|\sin(\pi\,2^t\delta)| \ge \frac{2}{\pi}\cdot \pi\,2^t|\delta| = 2^{t+1}|\delta|$. Por otro lado $|\sin(\pi\delta)| \le \pi|\delta|$. Dividiendo,

$$
|\alpha_y| \ge \frac{2^{t+1}|\delta|}{2^t\cdot \pi|\delta|} = \frac{2}{\pi},
$$

y elevando al cuadrado, $P(y) \ge 4/\pi^2$. $\blacksquare$

∎

Es una cota de peor caso: los valores reales son bastante mejores. Los dos enteros que rodean a $2^t\varphi$ juntan al menos $8/\pi^2 \approx 0{,}81$ de la probabilidad (el mismo argumento, con los dos vecinos) y el error de la estimación $y/2^t$ es, con esa probabilidad, de a lo más $2^{-t}$. Con $\varphi = 1/3$:

| Qubits de lectura $t$ | Resultado más probable $y$ | Estimación $y/2^t$ | $P(y)$ | Los dos vecinos suman |
|---|---|---|---|---|
| 3 | 3 | 0,375 | 0,6878 | 0,8628 |
| 4 | 5 | 0,3125 | 0,6849 | 0,8569 |
| 5 | 11 | 0,34375 | 0,6842 | 0,8554 |

La probabilidad del mejor resultado **no sube** al agregar qubits (queda cerca de $0{,}68$): lo que mejora es la resolución, con un bit más por cada qubit de lectura. Para tener $b$ bits correctos de $\varphi$ con probabilidad de al menos $1-\varepsilon$ se usan $t = b + \big\lceil \log_2\!\big(2 + \frac{1}{2\varepsilon}\big) \big\rceil$ qubits de lectura (Nielsen y Chuang, sección 5.2.1): algunos qubits extra compran confianza.

*Diagrama: **Cuando la fase no es exacta: $\varphi = 1/3$.** Probabilidad de cada resultado $y$ con $t = 3$, $4$ y $5$ qubits de lectura (la línea verde marca $\varphi\cdot 2^t$). El más probable (azul) es $y = 3$ con $0{,}6878$, $y = 5$ con $0{,}6849$ y $y = 11$ con $0{,}6842$; los dos vecinos de $\varphi\cdot 2^t$ suman $0{,}8628$, $0{,}8569$ y $0{,}8554$. Más qubits dan un pico más angosto, no más alto.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html#08-diagrama-5))

### Práctica (en la terminal): Verifica en Qiskit que su QFT es la matriz de la DFT

Con la carpeta `cuantica` y su entorno virtual con Qiskit (como en el [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html)), crea `qft.py`. Comprueba tres cosas: que la matriz $F$ es unitaria, que el circuito de Qiskit es exactamente esa matriz y que un estado periódico de período 4 da los picos del laboratorio.

```
import numpy as np
from qiskit import QuantumCircuit
from qiskit.circuit.library import QFTGate
from qiskit.quantum_info import Operator, Statevector

n = 4
N = 2 ** n

# 1. La matriz de la DFT: F[j, k] = exp(2*pi*i*j*k/N) / sqrt(N)
F = np.array([[np.exp(2j * np.pi * j * k / N) for k in range(N)] for j in range(N)]) / np.sqrt(N)
print("F es unitaria:", np.allclose(F.conj().T @ F, np.eye(N)))

# 2. El circuito de Qiskit (H, rotaciones controladas e intercambios) implementa esa matriz
U = Operator(QFTGate(n)).data
print("el circuito QFT de Qiskit = F:", np.allclose(U, F))

# 3. Un estado periódico (período 4) pasa por la QFT: picos en 0, 4, 8 y 12
v = np.zeros(N)
v[::4] = 1
v /= np.linalg.norm(v)
qc = QuantumCircuit(n)
qc.initialize(v, range(n))
qc.append(QFTGate(n), range(n))
probs = Statevector(qc).probabilities()
print("probabilidades distintas de cero:", {i: round(float(p), 4) for i, p in enumerate(probs) if p > 1e-9})
```

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
python qft.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 qft.py
```

**Qué observar:** las dos primeras líneas dicen `True` (el circuito de $H$, rotaciones controladas e intercambios del capítulo **es** la matriz $F$) y la tercera da `{0: 0.25, 4: 0.25, 8: 0.25, 12: 0.25}`, las cifras del laboratorio. Cambia el 4 de `v[::4]` por 2 u 8 y compara con la figura de períodos. Si cambias `QFTGate(n)` por `QFTGate(n).inverse()`, la matriz es $F^\dagger$ y los picos se mantienen (su módulo no cambia).

### Práctica (en la terminal): Mide con estimación de fase la compuerta T (fase exacta) y una fase que no lo es

En la misma carpeta, crea `qpe.py`. Usa $t$ qubits de lectura (los qubits $0$ a $t-1$ de Qiskit, con el menos significativo primero) y el qubit $t$ como autovector $|1\rangle$ de una fase $P(2\pi\varphi)$, con $\varphi$ y $t$ como argumentos.

```
import math
import sys
from fractions import Fraction

from qiskit import QuantumCircuit, transpile
from qiskit.circuit.library import QFTGate
from qiskit_aer import AerSimulator

def qpe(fase, t):
    """Estimación de fase de P(2*pi*fase) con t qubits de lectura.
    Qiskit: los qubits 0..t-1 son la lectura (el qubit 0 es el menos significativo) y el qubit t guarda el autovector |1>."""
    qc = QuantumCircuit(t + 1, t)
    qc.x(t)                          # |1> es autovector de P(lambda) con autovalor e^{i lambda}
    qc.h(range(t))
    for j in range(t):               # U^(2^j) controlada por el qubit j
        qc.cp(2 * math.pi * fase * 2 ** j, j, t)
    qc.append(QFTGate(t).inverse(), range(t))
    qc.measure(range(t), range(t))
    return qc

if __name__ == "__main__":
    fase = float(Fraction(sys.argv[1])) if len(sys.argv) > 1 else 1 / 8   # acepta 1/3
    t = int(sys.argv[2]) if len(sys.argv) > 2 else 3
    sim = AerSimulator(seed_simulator=42)
    conteos = sim.run(transpile(qpe(fase, t), sim), shots=1000).result().get_counts()
    print(f"fase = {fase:.6f}, t = {t}")
    for bits, c in sorted(conteos.items(), key=lambda kv: -kv[1])[:4]:
        y = int(bits, 2)
        print(f"  y = {bits} ({y})  estimación y/2^t = {y / 2 ** t:.5f}  conteos {c}")
```

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
python qpe.py 1/8 3
python qpe.py 1/3 3
python qpe.py 1/3 5

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 qpe.py 1/8 3
python3 qpe.py 1/3 3
python3 qpe.py 1/3 5
```

**Qué observar:** con `1/8` y 3 qubits sale `001` los 1000 tiros (probabilidad 1: la fase de la compuerta $T$). Con `1/3` y 3 qubits el más frecuente es `011` (y = 3, estimación 0,375) con unos 700 de 1000, y le siguen `010` y `100`; con 5 qubits, `01011` (y = 11, estimación 0,34375), también con unos 700: las probabilidades del capítulo, $0{,}6878$ y $0{,}6842$. El resto de los conteos se reparte entre los vecinos. Con `t` mayor, la estimación se acerca a $1/3$ y sigue siendo la mejor, pero no más probable.

## La idea clave

La transformada cuántica de Fourier aplica la matriz $F$ de la DFT a las amplitudes de $n$ qubits con unas $n^2$ compuertas, porque su resultado es un producto de $n$ qubits con fases $e^{2\pi i\,0.j_l\ldots j_n}$ que Hadamard y rotaciones controladas escriben de un tirón. No acelera la DFT de un vector de datos, porque cargar las amplitudes y leerlas cuesta tanto como la FFT; pero sí **convierte un período escondido en un pico** que se mide con unas pocas repeticiones. La estimación de fase es la misma idea al revés: el retroceso de fase deja $\varphi$ escrita como $\sum_x e^{2\pi i\,\varphi x}|x\rangle$ y la QFT inversa la lee, con $t$ bits de precisión y una probabilidad de éxito de al menos $4/\pi^2$ en el peor caso. **La QFT convierte un período escondido en amplitudes en un pico que se puede medir**, y eso es el motor del algoritmo de Shor.

## Pruébate

### Pruébate

- **¿Cuántas compuertas de cada tipo tiene la QFT de 4 qubits y cómo crece la cuenta con $n$?**
  Respuesta: 4 Hadamard, 6 rotaciones controladas ($4\cdot 3/2$) y 2 intercambios; en general $n$, $n(n-1)/2$ y $\lfloor n/2\rfloor$: del orden de $n^2$.
- **¿Por qué la QFT de un estado periódico de período 4 sobre 16 estados tiene picos en 0, 4, 8 y 12?**
  Respuesta: Los períodos y las frecuencias son inversos: un período $r$ en el índice es una frecuencia $N/r = 4$ en la salida, así que solo sobreviven los múltiplos de 4, cada uno con probabilidad $1/4$ (la suma de todos tiene que ser 1).
- **¿Por qué el circuito de la QFT termina con intercambios?**
  Respuesta: La fórmula del producto deja el factor que depende solo del último bit $j_n$ en el primer lugar y el que depende de todos los bits en el último; el circuito los produce en el orden contrario y hay que invertirlos.
- **¿Por qué decir «la QFT calcula la FFT exponencialmente más rápido» es engañoso?**
  Respuesta: Porque la comparación omite el costo de cargar los datos en las amplitudes (del orden de $N$) y de leer el resultado (las amplitudes no se pueden leer, solo muestrear).
- **La compuerta $S = \mathrm{diag}(1, i)$ tiene el autovector $|1\rangle$. ¿Cuánto vale su $\varphi$ y qué lectura da la QPE con 2 qubits?**
  Respuesta: $i = e^{2\pi i\cdot 1/4}$, así que $\varphi = 1/4$ y $2^2\varphi = 1$: la lectura es $y = 01$ con probabilidad 1.
- **Con $\varphi = 1/3$ y $t = 3$, ¿cuál es el resultado más probable y por qué no tiene probabilidad 1?**
  Respuesta: $y = 3$ (estimación $0{,}375$) con $0{,}6878$: como $2^3/3 = 2{,}67$ no es entero, la amplitud se reparte entre $y = 2$ y $y = 3$ y un poco en los demás.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el problema del subgrupo oculto y por qué la QFT sobre otros grupos generaliza a Shor y a Simon?
   Pista: busca «hidden subgroup problem quantum Fourier transform abelian».
2. ¿Qué es la estimación de fase iterativa (de Kitaev) y cómo mide $\varphi$ con un solo qubit de lectura reutilizado?
   Pista: busca «iterative phase estimation Kitaev single ancilla».
3. ¿Cómo se estima la energía de una molécula con la QPE (el Hamiltoniano como unitario $e^{-iHt}$)?
   Pista: busca «quantum phase estimation ground state energy Trotter».
4. ¿Cuál es el error de truncar la QFT a las rotaciones con $k \le m$ y cuántas compuertas ahorra?
   Pista: busca «approximate QFT Coppersmith error bound».
5. ¿Qué es la matriz de Hadamard-Walsh y qué relación tiene con la QFT sobre $\mathbb{Z}_2^n$ usada en Bernstein-Vazirani y Simon?
   Pista: busca «Walsh-Hadamard transform quantum Fourier transform over Z_2^n».

## Para saber más

### Para saber más

- [Quantum measurements and the Abelian Stabilizer Problem](https://arxiv.org/abs/quant-ph/9511026) · Kitaev, 1995, el origen de la estimación de fase, en inglés
- [Quantum Algorithms Revisited](https://arxiv.org/abs/quant-ph/9708016) · Cleve, Ekert, Macchiavello y Mosca, 1998, la QPE tal como se enseña hoy
- [An approximate Fourier transform useful in quantum factoring](https://arxiv.org/abs/quant-ph/0201067) · Coppersmith, la QFT aproximada
- [Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms) · curso de IBM Quantum Learning, con la QFT y la estimación de fase en Qiskit
- [QFTGate en la documentación de Qiskit](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.library.QFTGate) · la compuerta usada en las prácticas
- [Quirk](https://algassert.com/quirk) · simulador público en el navegador, sin registro, con una QFT lista en su caja de herramientas
