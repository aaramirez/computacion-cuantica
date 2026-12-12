---
titulo: "El algoritmo de Grover y la amplificación de amplitud"
curso: "Computación cuántica"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/computacion-cuantica/07-grover.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El algoritmo de Grover y la amplificación de amplitud

*Buscar un elemento en una lista sin orden obliga a mirar, en promedio, la mitad. El algoritmo de Grover lo encuentra con unas √N consultas: no por probar muchas respuestas a la vez, sino porque cada iteración gira un poco el estado hacia la respuesta correcta, hasta que medirla es casi seguro. En este capítulo armas el circuito de tres qubits que encuentra |101⟩ con probabilidad 0,9453, demuestras que cada iteración es una rotación en un plano, ves por qué hay que parar a tiempo, demuestras que ningún algoritmo cuántico puede hacerlo mejor y lees qué significa todo eso para una clave de cifrado simétrico. El simulador gana dos piezas: el oráculo de fase y la inversión sobre la media.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/07-grover.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: hasta aquí el simulador sabe preparar superposiciones, entrelazar y usar un oráculo para leer una propiedad global ([capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html)). Este capítulo le agrega las dos cajas de Grover, el oráculo de fase y la difusión, y las barras de amplitud con signo y color de fase que mostrarán qué hace cada una.*

## La búsqueda no estructurada

Imagina un directorio telefónico ordenado por nombre. Si tienes un nombre, lo encuentras en segundos: la lista tiene estructura y la búsqueda binaria la aprovecha. Ahora imagina que tienes solo un **número** y quieres saber de quién es. El directorio no está ordenado por número, y no hay nada que explotar: hay que leer línea por línea, y en promedio llegarás a la mitad antes de encontrarlo. Eso es una **búsqueda no estructurada** (*unstructured search*).

Para estudiarla sin que importe qué se busca, se la reduce a una caja negra. Sea $f : \{0,1\}^n \to \{0,1\}$ una función con $f(w) = 1$ solo para el elemento **marcado** $w$ (o, más adelante, para varios) y $f(x) = 0$ para el resto. Hay $N = 2^n$ candidatos. La función solo se puede **consultar** (*query*): le das $x$ y te dice $f(x)$. Es el modelo de oráculo del [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html). El problema: encontrar $w$.

Cualquier algoritmo clásico, determinista o con azar, necesita del orden de $N$ consultas: con menos, queda sin mirar algún elemento y el marcado podría ser justo ese. En promedio son $N/2$, y en el peor caso $N$. El resultado de Lov Grover (1996, [artículo](https://arxiv.org/abs/quant-ph/9605043)) es que un computador cuántico lo logra con unas $\frac{\pi}{4}\sqrt{N}$ consultas, y que eso es lo mejor posible (lo demostrarás en la sexta sección).

Con el ejemplo que recorre el capítulo: $n = 3$ qubits, $N = 8$ candidatos y el marcado $w = |101\rangle$ (el índice 5; $q_0 = 1$, $q_1 = 0$, $q_2 = 1$, con el orden de qubits del curso). Clásicamente, buscar uno entre 8 cuesta 4,5 consultas en promedio. Con Grover bastan 2 iteraciones, con probabilidad de acierto de 0,9453.

> **Imagínalo así.** Un columpio. Un empujón fuerte hacia arriba lo lanza de golpe, pero si empujas con cuidado, siempre en el momento justo, cada empujón es pequeño y la amplitud del vaivén crece. Grover hace eso con las **amplitudes**: no prueba todas las respuestas a la vez, sino que da empujones pequeños y bien sincronizados que suben la amplitud del elemento marcado y bajan la de los demás. Y como en el columpio, si sigues empujando después del punto justo, el vaivén vuelve a bajar.

La palabra clave es **amplificación de amplitud** (*amplitude amplification*): Grover es el caso más simple de una técnica general que sube la amplitud de lo que un oráculo reconoce como bueno.

## El oráculo de fase y la inversión sobre la media

El algoritmo empieza como casi todos: los $n$ qubits en $|0\rangle^{\otimes n}$ y una Hadamard en cada uno, para tener la **superposición uniforme** (*uniform superposition*)

$$
|s\rangle = H^{\otimes n}|0\ldots0\rangle = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle.
$$

Las $N$ amplitudes valen $1/\sqrt{N}$ y la probabilidad de medir cada elemento es $1/N$ (con $N = 8$: $1/\sqrt{8} = 0{,}3536$ y $0{,}125$). Medir ahora es adivinar. Después se repite un par de pasos.

**Primer paso: el oráculo de fase** (*phase oracle*). Es la versión del oráculo que aprendiste con el retroceso de fase del [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html): una compuerta $U_f$ que cambia el signo de la amplitud de los estados marcados y deja los demás igual,

$$
U_f\,|x\rangle = (-1)^{f(x)}\,|x\rangle, \qquad U_f = I - 2\,|w\rangle\langle w| .
$$

No toca las probabilidades (el cuadrado del módulo no cambia al multiplicar por $-1$), pero sí la **fase relativa**, y de eso vive la interferencia. Para $w = |101\rangle$ se construye con compuertas simples: una $X$ en cada qubit donde $w$ tiene un 0 (aquí solo $q_1$), una $Z$ controlada por los otros dos qubits (que cambia el signo solo de $|111\rangle$) y las mismas $X$ de nuevo. La $Z$ con varios controles equivale a una Toffoli con una Hadamard a cada lado del objetivo.

**Segundo paso: la difusión** (*diffusion operator*), también llamada inversión sobre la media. Es la compuerta

$$
D = 2\,|s\rangle\langle s| - I = H^{\otimes n}\,(2\,|0\ldots0\rangle\langle 0\ldots0| - I)\,H^{\otimes n}.
$$

La segunda igualdad dice cómo se construye: $2|0\rangle\langle 0| - I$ deja igual a $|0\ldots0\rangle$ y cambia el signo de todos los demás (o, salvo un signo global, lo contrario), lo que se logra con una $X$ en cada qubit, la misma $Z$ con $n-1$ controles y otra $X$ en cada qubit; las Hadamard llevan eso a la base de $|s\rangle$.

¿Por qué «inversión sobre la media»? Para un estado con amplitudes $a_x$ reales, la media es $\mu = \frac1N \sum_x a_x$, y $D$ actúa así:

$$
D\,|\psi\rangle = \sum_x (2\mu - a_x)\,|x\rangle .
$$

Cada amplitud se **refleja** respecto de la media, como en un espejo horizontal puesto a la altura $\mu$: lo que estaba $d$ por encima queda $d$ por debajo. Es una compuerta unitaria, aunque promediar no suene reversible.

Una **iteración de Grover** es $G = D\,U_f$: primero el oráculo, luego la difusión. Con los números del curso:

- Al principio las 8 amplitudes valen $0{,}3536$.
- El oráculo deja $|101\rangle$ en $-0{,}3536$. La media de las ocho baja a $\mu = (7 - 1)\cdot 0{,}3536 / 8 = 0{,}2652$.
- La difusión lleva cada amplitud $a$ a $2\mu - a$: la de $|101\rangle$ pasa de $-0{,}3536$ a $2 \cdot 0{,}2652 + 0{,}3536 = 0{,}8839$, y cada una de las otras siete, de $0{,}3536$ a $0{,}1768$.
- La probabilidad de medir $|101\rangle$ pasó de $0{,}125$ a $0{,}8839^2 = 0{,}7812$ con **una** iteración.

*Diagrama: **El circuito de Grover de tres qubits.** Arriba, el circuito entero: Hadamard en los tres qubits, dos veces la pareja oráculo $U_f$ y difusión $D$, y la medición. Abajo, las dos cajas por dentro, con $q_0$ arriba. El oráculo de $|101\rangle$ es una $X$ en $q_1$ (el único bit en 0), una $Z$ con dos controles y otra $X$ en $q_1$. La difusión es $H$ y $X$ en cada qubit, la misma $Z$ con dos controles, y $X$ y $H$ otra vez; su resultado es $2|s\rangle\langle s| - I$ salvo un signo global que no se mide.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-diagrama-1))

*Diagrama: **Una iteración, amplitud por amplitud.** A la izquierda, las ocho amplitudes valen $0{,}3536$ (rojo: fase 0). En el centro, el oráculo cambia a $-0{,}3536$ la del estado $|101\rangle$ (cian: fase $\pi$) y la media, la línea punteada, baja a $\mu = 0{,}2652$. A la derecha, la difusión refleja cada barra respecto de esa línea: $|101\rangle$ sube a $0{,}8839$ y las otras siete bajan a $0{,}1768$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-diagrama-2))

> **Laboratorio interactivo: Grover paso a paso: mira las barras de amplitud invertirse y crecer en cada iteración**
>
> Pulsa «Paso» y mira en el circuito qué pieza se aplica, en las barras cómo cambian las amplitudes (la línea punteada es la media μ) y en el histograma qué saldría al medir mil veces. Después del oráculo, la barra del elemento marcado queda hacia abajo; después de la difusión, sube mucho más de lo que estaba. Con dos iteraciones, |101⟩ tiene probabilidad 0,9453; con tres, la probabilidad baja a 0,3301. Cambia el elemento marcado: el algoritmo se comporta igual.
>
> El laboratorio abre en el paso 5 (dos iteraciones, el óptimo); «Reiniciar» vuelve al paso 0. Cada «Paso» aplica una pieza del circuito. El **oráculo** invierte el signo de la amplitud del elemento marcado; la **difusión** refleja cada amplitud respecto de la media (a → 2μ − a), que es lo que hacen H, X, una Z controlada por dos qubits, X y H. Como la difusión del circuito difiere de 2μ − a solo en un signo global (una fase global que no se mide), el laboratorio lo corrige para que las barras no cambien de lado entre iteraciones. Cambia el elemento marcado: el algoritmo no sabe cuál es, solo que el oráculo lo reconoce. Con más de 2 iteraciones vuelve a bajar: pasarse también es no acertar.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-lab-1

Este circuito es el mismo que corre Qiskit en la práctica de abajo. Una advertencia de ingeniería: la $Z$ con $n-1$ controles no es una compuerta de un solo paso en un chip real; se descompone en del orden de $n$ compuertas de dos qubits (con ayuda de un qubit extra) o más, y por eso el costo de una iteración crece con $n$. Lo que Grover cuenta como «una consulta» es, en la máquina, un circuito entero.

## La geometría de Grover: una rotación en un plano

La razón por la que el algoritmo funciona se ve mejor con un dibujo que con una cuenta. Para $N$ elementos y $M$ marcados, define dos estados normalizados:

$$
|\beta\rangle = \frac{1}{\sqrt{M}} \sum_{x \text{ marcado}} |x\rangle, \qquad |\alpha\rangle = \frac{1}{\sqrt{N - M}} \sum_{x \text{ no marcado}} |x\rangle .
$$

Son ortogonales y, en el ejemplo, $|\beta\rangle = |101\rangle$ y $|\alpha\rangle$ es la superposición uniforme de los otros siete. La superposición inicial vive en el plano que generan:

$$
|s\rangle = \sqrt{\tfrac{N-M}{N}}\,|\alpha\rangle + \sqrt{\tfrac{M}{N}}\,|\beta\rangle = \cos\theta\,|\alpha\rangle + \sin\theta\,|\beta\rangle, \qquad \sin\theta = \sqrt{\tfrac{M}{N}} .
$$

Con $N = 8$ y $M = 1$: $\sin\theta = 1/\sqrt{8}$ y $\theta = 0{,}3614$ rad (unos $20{,}7^\circ$): $|s\rangle$ está casi sobre $|\alpha\rangle$, con un poquito de $|\beta\rangle$.

**Teorema 7.1** (Cada iteración de Grover es una rotación de 2θ). El plano $\mathrm{span}\{|\alpha\rangle, |\beta\rangle\}$ es invariante bajo $U_f$ y bajo $D$, y en la base $(|\alpha\rangle, |\beta\rangle)$ la iteración $G = D\,U_f$ es la rotación

$$
G = \begin{pmatrix} \cos 2\theta & -\sin 2\theta \\ \sin 2\theta & \cos 2\theta \end{pmatrix}.
$$

Por tanto, después de $k$ iteraciones el estado es $G^k|s\rangle = \cos\big((2k+1)\theta\big)\,|\alpha\rangle + \sin\big((2k+1)\theta\big)\,|\beta\rangle$ y la probabilidad de medir un elemento marcado es $\sin^2\big((2k+1)\theta\big)$.

**Demostración · [Teorema 7.1](https://aaramirez.github.io/computacion-cuantica/07-grover.html#c7-rotacion).** *El oráculo.* $U_f$ multiplica por $-1$ cada estado marcado y deja los demás: $U_f|\beta\rangle = -|\beta\rangle$ y $U_f|\alpha\rangle = |\alpha\rangle$. El plano es invariante y, en la base $(|\alpha\rangle, |\beta\rangle)$,

$$
U_f = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix},
$$

una **reflexión** respecto del eje $|\alpha\rangle$.

*La difusión.* $D = 2|s\rangle\langle s| - I$ y $|s\rangle = (\cos\theta,\ \sin\theta)$ en esa base. Entonces $D\,|v\rangle = 2\langle s|v\rangle\,|s\rangle - |v\rangle$ está en el plano si $|v\rangle$ lo está, y

$$
D = \begin{pmatrix} 2\cos^2\theta - 1 & 2\sin\theta\cos\theta \\ 2\sin\theta\cos\theta & 2\sin^2\theta - 1 \end{pmatrix} = \begin{pmatrix} \cos 2\theta & \sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix},
$$

por las fórmulas del ángulo doble. Es una reflexión respecto de la recta de $|s\rangle$ (deja fijo $|s\rangle$ y cambia el signo de su perpendicular).

*El producto.* Multiplicando,

$$
G = D\,U_f = \begin{pmatrix} \cos 2\theta & \sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} \cos 2\theta & -\sin 2\theta \\ \sin 2\theta & \cos 2\theta \end{pmatrix},
$$

la rotación de ángulo $2\theta$ (hacia $|\beta\rangle$, porque $\theta > 0$). Como $|s\rangle$ forma el ángulo $\theta$ con $|\alpha\rangle$, aplicar $G$ $k$ veces la deja en el ángulo $\theta + 2k\theta = (2k+1)\theta$, que es la fórmula del enunciado. La probabilidad de medir un marcado es la parte del estado sobre $|\beta\rangle$, es decir, $\sin^2\big((2k+1)\theta\big)$. $\blacksquare$

∎

Dos reflexiones seguidas son una rotación del doble del ángulo que forman sus ejes: eso es todo el truco. Con $\theta = 0{,}3614$: después de 0, 1 y 2 iteraciones el vector está a $0{,}3614$, $1{,}0841$ y $1{,}8068$ rad del eje $|\alpha\rangle$, y la probabilidad de acertar es $\sin^2$ de cada uno: $0{,}125$, $0{,}7812$ y $0{,}9453$. El ángulo recto ($\pi/2 = 1{,}5708$ rad) es $|\beta\rangle$: con $k = 2$ el vector pasó un poco de largo, pero queda muy cerca.

*Diagrama: **Grover es una rotación de $2\theta$.** En el plano de $|\alpha\rangle$ (los siete no marcados) y $|\beta\rangle = |101\rangle$, el estado uniforme $|s\rangle$ forma el ángulo $\theta = 0{,}3614$ con $|\alpha\rangle$. El oráculo refleja el vector respecto del eje $|\alpha\rangle$ (línea punteada, a $-\theta$) y la difusión lo refleja respecto de $|s\rangle$: el resultado queda a $3\theta$, y después a $5\theta$. A la derecha, la tabla de ángulos y probabilidades para $k = 0$ a $4$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-diagrama-3))

> **Laboratorio interactivo: La rotación en el plano: mueve el número de iteraciones y mira el vector acercarse y alejarse de la solución**
>
> Mueve k y mira el vector girar 2θ por iteración dentro del plano de |α⟩ y |β⟩, y su probabilidad en la curva de la derecha. Con n = 3 y una solución, k = 2 da 0,9453. Sube n: θ se achica (≈ 1/√N) y hacen falta más iteraciones, unas π/4·√N. Sube las soluciones M: θ crece y se necesitan menos. Pasa del óptimo y mira cómo el vector se pasa de |β⟩ y vuelve.
>
> Todo el algoritmo vive en un plano: el estado nunca sale del plano que generan |α⟩ (la superposición uniforme de los no marcados) y |β⟩ (la de los marcados). Cada iteración es una rotación de 2θ hacia |β⟩, con sen θ = √(M/N). Arrastra k más allá del óptimo y mira el vector pasarse de |β⟩ y volver. Con M = N/2 (por ejemplo n = 3 y M = 4) el estado inicial ya está a 45° y cada iteración lo deja a 135°, 225°…: la probabilidad no sube de 0,5. Con n = 3 y M = 2, una sola iteración da probabilidad 1.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-lab-2

## Cuántas iteraciones: π/4 · √N y el peligro de pasarse

Queremos que el vector quede lo más cerca posible de $|\beta\rangle$, es decir, $(2k+1)\theta \approx \pi/2$. Despejando, $k \approx \frac{\pi}{4\theta} - \frac12$. Con una solución, $\theta \approx \sin\theta = 1/\sqrt{N}$ cuando $N$ es grande, así que $k \approx \frac{\pi}{4}\sqrt{N}$. La regla del curso es

$$
k_{\text{óptimo}} = \Big\lfloor \frac{\pi}{4\theta} \Big\rfloor \approx \Big\lfloor \frac{\pi}{4}\sqrt{\frac{N}{M}} \Big\rfloor .
$$

Con $N = 8$ y $M = 1$: $\lfloor \frac{\pi}{4}\sqrt{8} \rfloor = \lfloor 2{,}22 \rfloor = 2$.

¿Cuán cerca de 1 queda la probabilidad? Con $k = \lfloor \pi/(4\theta) \rfloor$ se cumple $2k\theta \le \pi/2 < (2k+2)\theta$, así que $(2k+1)\theta$ está a menos de $\theta$ de $\pi/2$ y

$$
P_{\text{éxito}} = \sin^2\big((2k+1)\theta\big) > \cos^2\theta = 1 - \frac{M}{N}.
$$

Con $N = 8$ eso garantiza más de $0{,}875$; el valor real es $0{,}9453$. Con $N$ grande, la probabilidad de error es del orden de $1/N$.

Lo importante es lo que pasa **después** del óptimo. Grover no se detiene solo: el vector sigue girando $2\theta$ por iteración, se pasa del eje $|\beta\rangle$ y se aleja. Para el ejemplo:

| Iteraciones $k$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P(\lvert 101\rangle)$ | 0,125 | 0,7812 | **0,9453** | 0,3301 | 0,0122 |

Con tres iteraciones, la probabilidad ya bajó a $0{,}3301$; con cuatro, a $0{,}0122$: casi seguro **no** sale el marcado. Es una diferencia fuerte con un algoritmo clásico, donde mirar más nunca empeora. Y hay que conocer $M$ (o estimarlo, como en la sección siguiente) para saber cuándo parar.

Otros casos del curso: con $n = 2$ ($N = 4$, una solución), $\theta = \pi/6$ y **una** iteración da $\sin^2(\pi/2) = 1{,}0$ exacto; con $n = 4$ ($N = 16$), tres iteraciones dan $0{,}9613$.

*Diagrama: **Pasarse también es no acertar.** Probabilidad de medir $|101\rangle$ según el número de iteraciones $k$, con $N = 8$: $0{,}125$, $0{,}7812$, $0{,}9453$, $0{,}3301$ y $0{,}0122$ para $k = 0$ a $4$. El máximo está en $k = 2$; después la curva $\sin^2((2k+1)\theta)$ baja y vuelve a subir, porque el vector sigue girando.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-diagrama-4))

## Varias soluciones y número desconocido de soluciones

Si hay $M > 1$ marcados, todo lo anterior sigue valiendo con $\sin\theta = \sqrt{M/N}$: $\theta$ es mayor y se necesitan menos iteraciones, unas $\frac{\pi}{4}\sqrt{N/M}$. Con $N = 8$ y $M = 2$, $\theta = \pi/6$ y **una** iteración da probabilidad $1{,}0$; con $M = 3$ la fórmula da una iteración, con probabilidad $0{,}8438$. Hay un caso extremo, $M = N/2$: $\theta = \pi/4$, la superposición inicial ya está a $45^\circ$ y cada iteración la deja a $135^\circ$, $225^\circ$…, siempre con probabilidad $0{,}5$. Es lo mismo que adivinar: buscar entre la mitad buenos no necesita ayuda.

Casi siempre **no se sabe cuántos hay**. Si no sabes $M$, no sabes $k$, y ya viste que pasarse cuesta caro. Hay dos salidas:

- **Conteo cuántico** (*quantum counting*): se usa la estimación de fase del [capítulo 8](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html) sobre $G$, cuyos autovalores son $e^{\pm 2i\theta}$, para estimar $\theta$, y de ahí $M$.
- **Iteraciones al azar** (Boyer, Brassard, Høyer y Tapp, [«Tight bounds on quantum searching»](https://arxiv.org/abs/quant-ph/9605034)): se elige $k$ al azar entre $0$ y un tope $m$ y se mide; si no sirve, se agranda $m$ y se repite. El argumento clave es una suma: el promedio de $\sin^2((2j+1)\theta)$ para $j = 0, \ldots, m-1$ es

$$
\frac{1}{m}\sum_{j=0}^{m-1}\sin^2\big((2j+1)\theta\big) = \frac12 - \frac{\sin(4m\theta)}{4m\,\sin 2\theta} \;\ge\; \frac14 \quad\text{si } m \ge \frac{1}{\sin 2\theta},
$$

porque $\sin^2 u = \frac{1 - \cos 2u}{2}$ y $\sum_{j=0}^{m-1}\cos\big((2j+1)\phi\big) = \frac{\sin 2m\phi}{2\sin\phi}$. En cuanto el tope pasa de $1/\sin 2\theta \approx \sqrt{N/M}/2$, cada intento acierta con probabilidad de al menos $1/4$; en promedio hacen falta unas $O(\sqrt{N/M})$ consultas en total, sin conocer $M$.

## La cota de Bennett, Bernstein, Brassard y Vazirani: Grover es óptimo

Las iniciales de los cuatro autores dan la sigla **BBBV**, con la que se conoce la cota. ¿Se puede buscar en menos de $\sqrt{N}$ consultas con otra idea más lista? No. Bennett, Bernstein, Brassard y Vazirani (1997, [«Strengths and Weaknesses of Quantum Computing»](https://arxiv.org/abs/quant-ph/9701001)) demostraron que **cualquier** algoritmo cuántico que encuentre el marcado con probabilidad de al menos $2/3$ necesita $\Omega(\sqrt{N})$ consultas. Zalka (1999, [artículo](https://arxiv.org/abs/quant-ph/9711070)) afinó la constante: la de Grover, $\frac{\pi}{4}\sqrt{N}$, es la mejor posible. La demostración de BBBV usa el **argumento híbrido** (*hybrid argument*) y cabe en un párrafo.

Fija un algoritmo de $T$ consultas: es una sucesión de unitarias arbitrarias $V_1, \ldots, V_T$ entre consultas al oráculo de fase $O_x = I - 2|x\rangle\langle x|$ (la sucesión no sabe cuál es $x$). Sea $|a_t^x\rangle$ el estado después de $t$ consultas cuando el marcado es $x$, y $|b_t\rangle$ el estado cuando el oráculo no marca nada ($O = I$). Ambos empiezan en el mismo estado. Define la **magnitud de consulta** $q_t(x) = \lVert |x\rangle\langle x|\,b_{t-1}\rVert^2$: cuánto «mira» el algoritmo el elemento $x$ en la consulta $t$ de la corrida sin marcado. Como los $|x\rangle$ forman una base, $\sum_x q_t(x) = 1$ para cada $t$.

*Un paso.* $O_x|b\rangle - |b\rangle = -2\,|x\rangle\langle x|\,|b\rangle$, de norma $2\sqrt{q_t(x)}$. Y como las unitarias conservan la norma,

$$
\lVert a_t^x - b_t \rVert \;\le\; \lVert a_{t-1}^x - b_{t-1} \rVert + 2\sqrt{q_t(x)} \;\Longrightarrow\; \lVert a_T^x - b_T \rVert \le 2\sum_{t=1}^{T}\sqrt{q_t(x)} .
$$

*Sumando sobre todos los $x$.* Por Cauchy-Schwarz, $\sum_x \sqrt{q_t(x)} \le \sqrt{N\sum_x q_t(x)} = \sqrt{N}$, de modo que

$$
\sum_{x} \lVert a_T^x - b_T \rVert \;\le\; 2\,T\sqrt{N} .
$$

*Lo que exige acertar.* Si el algoritmo acierta con probabilidad $\ge 2/3$ cuando el marcado es $x$, entonces la parte de $|a_T^x\rangle$ sobre $|x\rangle$ tiene norma $\ge \sqrt{2/3}$, y la de $|b_T\rangle$ sobre $|x\rangle$ tiene norma $\sqrt{p_x}$ con $\sum_x p_x = 1$. Luego $\lVert a_T^x - b_T\rVert \ge \sqrt{2/3} - \sqrt{p_x}$, y sumando (con $\sum_x\sqrt{p_x} \le \sqrt{N}$ por Cauchy-Schwarz otra vez):

$$
\sum_x \lVert a_T^x - b_T \rVert \;\ge\; N\sqrt{2/3} - \sqrt{N}.
$$

Juntando las dos desigualdades, $2T\sqrt{N} \ge N\sqrt{2/3} - \sqrt{N}$, es decir $T \ge \big(\sqrt{2/3}\,\sqrt{N} - 1\big)/2 \approx 0{,}41\sqrt{N}$. $\blacksquare$

Qué dice y qué no. Dice que, **tratando la función como caja negra**, la ganancia cuadrática es el límite: no hay un Grover exponencial. Una consecuencia que conviene recordar: relativo a un oráculo, la clase NP (*nondeterministic polynomial time*, los problemas cuya solución se verifica rápido) no cabe en BQP (BBBV, lo mismo que el [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html) resumió sobre BQP). No dice nada sobre problemas **con estructura**: Shor factoriza en tiempo polinomial porque la función $a^x \bmod N$ tiene un período que la caja negra de BBBV no deja usar. La diferencia entre buscar y factorizar es exactamente esa.

*Diagrama: **La ganancia de Grover es cuadrática.** Consultas necesarias para buscar entre $N = 2^n$ elementos, en escala logarítmica. La búsqueda clásica necesita $N/2$ en promedio; Grover, $\lfloor \frac{\pi}{4}\sqrt{N} \rfloor$: $512$ contra $25$ para $n = 10$, $524.288$ contra $804$ para $n = 20$, $536.870.912$ contra $25.735$ para $n = 30$ y unos $5{,}5 \cdot 10^{11}$ contra $823.549$ para $n = 40$. La brecha crece, pero como la raíz cuadrada de $N$, no como su logaritmo.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/07-grover.html#07-diagrama-5))

## Qué significa para las claves simétricas (detalle en Criptografía)

La aplicación que más se cita es romper claves por fuerza bruta: con una clave de $n$ bits hay $N = 2^n$ candidatos, y el oráculo es «cifrar el texto conocido con esta clave y comparar con el cifrado observado». Grover la encuentra en unas $2^{n/2}$ iteraciones. Para el cifrado **AES** (*Advanced Encryption Standard*, el cifrado simétrico más usado) con clave de 128 bits (AES-128) son del orden de $2^{64}$ iteraciones cuánticas, cada una con un cifrado AES completo dentro del circuito. Para AES-256, $2^{128}$.

Tres razones para no alarmarse más de lo debido, ampliadas en [Criptografía](https://aaramirez.github.io/criptografia/12-poscuantica.html) (y el cifrado AES, en [su capítulo](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html)):

- Las $2^{64}$ iteraciones **se hacen en serie**: Grover se reparte mal entre máquinas (con $S$ máquinas la ganancia es solo de $\sqrt{S}$), así que no basta con comprar más equipos.
- Cada iteración es un circuito con corrección de errores que dura mucho más que una operación clásica.
- Contra una ganancia cuadrática, la defensa es barata: duplicar el tamaño de la clave. De ahí la regla de que lo simétrico y los hashes se quedan, con 256 bits, y que lo que se reemplaza es la clave pública, que cae con el algoritmo de Shor del [capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html).

> **En la práctica.** La cota de BBBV y la lista de arriba dejan un criterio: antes de decir que un problema «se acelera con cuántica», pregúntate si tiene estructura que un algoritmo cuántico pueda usar. Si es una búsqueda a ciegas (una clave, una contraseña, una instancia de un problema NP-completo sin estructura), lo máximo es la raíz cuadrada del trabajo, con un circuito mucho más lento por operación; es casi siempre más barato un ajuste clásico que una máquina cuántica.

### Práctica (en la terminal): Corre Grover de 3 qubits en el simulador de Qiskit y compara los conteos con las probabilidades del capítulo

Esta práctica crea `grover.py` en la carpeta `cuantica` y usa Qiskit, que instaló el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html). El [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html) parte de la misma idea para agregarle ruido, en un programa propio que descompone las compuertas. Primero entra a la carpeta y activa el entorno virtual (si no lo tienes, créalo con `python -m venv .venv` y ejecuta `pip install qiskit qiskit-aer`):

```
# Windows (PowerShell)
Set-Location "$HOME\cuantica"
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
```

Crea `grover.py` con este contenido. Ojo con el orden de bits: Qiskit pone el qubit 0 a la **derecha** de las cadenas de resultados, al revés que este curso, pero `101` es palíndromo y se lee igual de los dos lados.

```
from qiskit import QuantumCircuit, transpile
from qiskit.quantum_info import Statevector
from qiskit_aer import AerSimulator

MARCADO = "101"          # el elemento que busca el oráculo (q0 = 1, q1 = 0, q2 = 1)
N_QUBITS = 3

def ccz(qc, a, b, c):
    """Z controlada por dos qubits (CCZ): H en el objetivo, Toffoli, H."""
    qc.h(c)
    qc.ccx(a, b, c)
    qc.h(c)

def oraculo(qc):
    """Invierte el signo de la amplitud de |101>. Los qubits en 0 del marcado se voltean con X."""
    ceros = [q for q, bit in enumerate(MARCADO) if bit == "0"]
    for q in ceros:
        qc.x(q)
    ccz(qc, 0, 1, 2)
    for q in ceros:
        qc.x(q)

def difusion(qc):
    """Inversión sobre la media: H, X en todos, CCZ, X, H."""
    qc.h(range(N_QUBITS))
    qc.x(range(N_QUBITS))
    ccz(qc, 0, 1, 2)
    qc.x(range(N_QUBITS))
    qc.h(range(N_QUBITS))

def grover(iteraciones):
    qc = QuantumCircuit(N_QUBITS)
    qc.h(range(N_QUBITS))
    for _ in range(iteraciones):
        oraculo(qc)
        difusion(qc)
    return qc

if __name__ == "__main__":
    sim = AerSimulator(seed_simulator=42)
    print("k  P(101) exacta   conteos de 101 en 1000 tiros")
    for k in range(5):
        qc = grover(k)
        p = Statevector(qc).probabilities_dict().get(MARCADO, 0.0)
        medido = qc.copy()
        medido.measure_all()
        conteos = sim.run(transpile(medido, sim), shots=1000).result().get_counts()
        print(f"{k}  {p:.4f}          {conteos.get(MARCADO, 0)}")
    qc = grover(2)
    qc.measure_all()
    conteos = sim.run(transpile(qc, sim), shots=1000).result().get_counts()
    print("Con 2 iteraciones:", dict(sorted(conteos.items(), key=lambda kv: -kv[1])))
```

```
python grover.py
```

**Qué observar:** la columna de la probabilidad exacta debe dar `0.1250`, `0.7812`, `0.9453`, `0.3301` y `0.0122` para $k = 0$ a $4$, las de este capítulo. Los conteos de 1000 tiros bailan alrededor de $1000 \cdot P$ (con la semilla 42 salen unos 963 para $k = 2$, en lugar de 945: el azar de 1000 tiros tiene una desviación de unos 7), y las otras siete cadenas aparecen unas pocas veces cada una. Cambia `MARCADO` a `"011"`: el oráculo y las probabilidades son las mismas, pero el elemento que sube es otro. Cambia el rango de `k` a `range(8)` y mira la oscilación completa.

### Práctica (en la terminal): Generaliza Grover a n qubits y mira cuántas iteraciones pide y cuánto crece el circuito

Con la misma carpeta y el mismo entorno, crea `grover_n.py`: el mismo algoritmo para $n$ qubits y el marcado $|1\ldots1\rangle$, con la $Z$ de $n-1$ controles de Qiskit, y compara la probabilidad con la profundidad del circuito (las capas de compuertas que no se pueden hacer en paralelo) al descomponerlo en compuertas de uno y dos qubits.

```
import math

from qiskit import QuantumCircuit, transpile
from qiskit.circuit.library import ZGate
from qiskit.quantum_info import Statevector

def grover(n, marcado, iteraciones):
    """Grover de n qubits; 'marcado' es un string de n bits con q0 a la izquierda (convención del curso)."""
    qc = QuantumCircuit(n)
    qc.h(range(n))
    ceros = [q for q, b in enumerate(marcado) if b == "0"]
    mcz = ZGate().control(n - 1)          # Z con n-1 controles
    for _ in range(iteraciones):
        for q in ceros:                   # oráculo
            qc.x(q)
        qc.append(mcz, range(n))
        for q in ceros:
            qc.x(q)
        qc.h(range(n))                    # difusión
        qc.x(range(n))
        qc.append(mcz, range(n))
        qc.x(range(n))
        qc.h(range(n))
    return qc

print("n   N    óptimo  P(óptimo)  profundidad tras transpilar")
for n in range(2, 7):
    marcado = "1" * n
    N = 2 ** n
    k = math.floor(math.pi / 4 * math.sqrt(N))
    qc = grover(n, marcado, k)
    p = Statevector(qc).probabilities_dict().get(marcado, 0.0)
    t = transpile(qc, basis_gates=["u", "cx"], optimization_level=1)
    print(f"{n}  {N:3d}  {k:5d}   {p:.4f}     {t.depth()}")
```

```
# Windows (PowerShell)
Set-Location "$HOME\cuantica"
.venv\Scripts\Activate.ps1
python grover_n.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 grover_n.py
```

**Qué observar:** las iteraciones óptimas son 1, 2, 3, 4 y 6 para $n = 2$ a $6$ (crecen como $\sqrt{N}$), con probabilidades $1{,}0000$, $0{,}9453$, $0{,}9613$, $0{,}9992$ y $0{,}9966$: casi siempre cerca de 1, pero nunca exactamente (salvo $n = 2$). La profundidad, en cambio, crece mucho más que el número de iteraciones (de 5 a 1213 con la versión de Qiskit de este curso; el valor exacto puede variar con la versión), porque cada $Z$ con $n-1$ controles se descompone en muchas compuertas de dos qubits. La ganancia $\sqrt{N}$ cuenta consultas; el tiempo real incluye lo que cuesta cada una.

## La idea clave

Grover busca sin estructura invirtiendo, en cada iteración, el signo del elemento marcado (el oráculo) y reflejando todas las amplitudes respecto de su media (la difusión). Esas dos reflexiones son una rotación de $2\theta$ en el plano de los marcados y los no marcados, con $\sin\theta = \sqrt{M/N}$, así que después de $\lfloor \frac{\pi}{4}\sqrt{N/M} \rfloor$ iteraciones el estado queda casi sobre los marcados (para $N = 8$ y $|101\rangle$, $0{,}9453$ con dos). **Amplificar la amplitud buena con rotaciones pequeñas: ganancia cuadrática, no exponencial**, y el argumento híbrido de BBBV demuestra que no se puede hacer mejor. Se debe parar a tiempo: pasarse también es no acertar.

## Pruébate

### Pruébate

- **¿Por qué el oráculo de fase no cambia las probabilidades y, aun así, hace que el algoritmo funcione?**
  Respuesta: Multiplicar por $-1$ no cambia $|a|^2$, pero sí la fase relativa del marcado frente a los demás, y la difusión (que refleja respecto de la media) convierte esa diferencia de signo en una diferencia de módulo: de ahí crece la amplitud.
- **Con $N = 8$ y un marcado, calcula la media tras el oráculo y la amplitud del marcado tras la difusión.**
  Respuesta: $\mu = 6\cdot 0{,}3536/8 = 0{,}2652$; la amplitud pasa a $2\mu - (-0{,}3536) = 0{,}8839$ y la probabilidad a $0{,}7812$.
- **¿Cuántas iteraciones óptimas hay para $N = 2^{20}$ y una solución, y qué pasa si haces el doble?**
  Respuesta: $\lfloor \frac{\pi}{4}\sqrt{2^{20}} \rfloor = \lfloor 804{,}2 \rfloor = 804$; con el doble el vector pasó de $\pi/2$ hacia $\pi$ y la probabilidad cae casi a 0.
- **¿Por qué $\sin^2((2k+1)\theta)$ y no $\sin^2(k\theta)$?**
  Respuesta: El estado inicial ya está a $\theta$ del eje $|\alpha\rangle$ (no empieza en $0$), y cada iteración suma $2\theta$: el ángulo es $\theta + 2k\theta$.
- **Si un amigo dice «con Grover una clave de 128 bits se rompe en un segundo», ¿qué le contestas?**
  Respuesta: Grover necesita unas $2^{64}$ iteraciones en serie, cada una con un AES completo dentro de un circuito con corrección de errores; es mucho mejor que $2^{128}$, pero sigue siendo inalcanzable, y con AES-256 queda $2^{128}$.
- **¿Qué parte del argumento de BBBV usa que el algoritmo no conoce $x$?**
  Respuesta: Que las unitarias $V_t$ son las mismas para todos los $x$: por eso la corrida sin marcado ($b_t$) es común y se puede comparar con cada $a_t^x$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la amplificación de amplitud general y cómo se usa para acelerar un algoritmo probabilístico clásico cualquiera, no solo una búsqueda?
   Pista: busca «Brassard Høyer Mosca Tapp amplitude amplification».
2. ¿Qué es la búsqueda cuántica de punto fijo y cómo evita que el algoritmo se pase del óptimo cuando no se conoce $M$?
   Pista: busca «fixed-point quantum search Yoder Low Chuang».
3. ¿Qué es la caminata cuántica (*quantum walk*) y cómo da un resultado para encontrar un elemento en un grafo?
   Pista: busca «quantum walk search Szegedy».
4. ¿Qué cambia si el oráculo no es una caja negra sino un circuito que podemos mirar por dentro?
   Pista: busca «non-black-box quantum search structure oracle».
5. ¿Cómo se estimaría el costo de un ataque de Grover a AES-128 en compuertas T y en qubits lógicos?
   Pista: busca «Grassl Langenberg Roetteler Steinwandt AES Grover resource estimates».

## Para saber más

### Para saber más

- [A fast quantum mechanical algorithm for database search](https://arxiv.org/abs/quant-ph/9605043) · Grover, 1996, el artículo original, en inglés
- [Strengths and Weaknesses of Quantum Computing](https://arxiv.org/abs/quant-ph/9701001) · Bennett, Bernstein, Brassard y Vazirani, 1997, la cota \Omega(\sqrt{N})
- [Tight bounds on quantum searching](https://arxiv.org/abs/quant-ph/9605034) · Boyer, Brassard, Høyer y Tapp, número desconocido de soluciones
- [Grover's quantum searching algorithm is optimal](https://arxiv.org/abs/quant-ph/9711070) · Zalka, la constante exacta
- [Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms) · curso de IBM Quantum Learning, con la búsqueda de Grover en Qiskit
- [Quirk](https://algassert.com/quirk) · simulador público en el navegador, sin registro, para armar el circuito de Grover a mano
