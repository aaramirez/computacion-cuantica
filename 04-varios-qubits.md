---
titulo: "Varios qubits: producto tensorial y compuertas controladas"
curso: "Computación cuántica"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Varios qubits: producto tensorial y compuertas controladas

*Un qubit cabe en una esfera; dos ya no caben en ninguna figura, porque su estado vive en cuatro amplitudes, y n qubits en 2ⁿ. Este capítulo arma ese espacio con el producto tensorial, mide cuánta memoria pide simularlo, estrena la primera compuerta de dos qubits, la CNOT (controlled NOT, «NO controlado»), y su prima de tres, la de Toffoli (también CCNOT), con la que se construye un sumador reversible, y termina con las dos preguntas prácticas de cualquier circuito: qué compuertas bastan para todo y cuánto cuesta ejecutarlo. En la terminal instalas Qiskit en tu carpeta `cuantica` y corres el primer circuito de Bell.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: hasta ahora el simulador tenía un cable. Desde este capítulo tiene varios, con un vector de estado de 2ⁿ amplitudes, compuertas controladas por otros qubits, y por primera vez puede mostrar un estado que no se puede describir qubit por qubit.*

## El producto tensorial: |0⟩ ⊗ |1⟩ = |01⟩

Un qubit se describe con dos números, $\alpha$ y $\beta$. ¿Cómo se describen dos qubits? Piensa primero en el azar clásico del [capítulo 1](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html): dos monedas que no se influyen tienen cuatro resultados posibles (cara-cara, cara-sello, sello-cara, sello-sello), y la probabilidad de cada pareja es el producto de las probabilidades de cada moneda. Con amplitudes pasa lo mismo, pero lo que se multiplica son amplitudes.

> **Imagínalo así.** Es como un tablero de $2 \times 2$ casillas: cada casilla se identifica con una fila (el valor de $q_0$) y una columna (el valor de $q_1$). El estado de dos qubits es un número por casilla, y cuando los dos qubits no se influyen, el número de cada casilla es el producto del que le toca a su fila por el que le toca a su columna.

El **producto tensorial** (*tensor product*, o **producto de Kronecker**, *Kronecker product*, cuando se escribe con matrices) de dos vectores $(\alpha, \beta)$ y $(\gamma, \delta)$ es el vector de cuatro entradas

$$
\begin{pmatrix}\alpha\\\beta\end{pmatrix} \otimes \begin{pmatrix}\gamma\\\delta\end{pmatrix} = \begin{pmatrix}\alpha\gamma\\\alpha\delta\\\beta\gamma\\\beta\delta\end{pmatrix}.
$$

Para los estados base sale la notación que ya conoces: $|0\rangle \otimes |1\rangle = |0\rangle|1\rangle = |01\rangle$. La **base computacional** (*computational basis*) de dos qubits es $|00\rangle, |01\rangle, |10\rangle, |11\rangle$, que son los cuatro vectores canónicos de $\mathbb{C}^4$. Con la convención del curso, el qubit $q_0$ (el cable de arriba) es el bit de la **izquierda** del ket, así que $|01\rangle$ es el vector $(0, 1, 0, 0)$ y $|10\rangle$ es $(0, 0, 1, 0)$: la posición de un estado base es su número en binario, con $q_0$ como el bit más significativo.

*Diagrama: **El producto tensorial.** El qubit $q_0$ en $|+\rangle$ y el qubit $q_1$ en $|1\rangle$ se combinan en un vector de cuatro amplitudes, que son los cuatro productos posibles de una amplitud de $q_0$ por una de $q_1$. Aquí sobreviven $|01\rangle$ y $|11\rangle$, con amplitud $1/\sqrt{2}$ cada una.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-diagrama-1))

Una compuerta de un qubit que actúa sobre uno solo de los dos se escribe con el mismo producto: aplicar $X$ a $q_0$ y no tocar $q_1$ es la matriz $X \otimes I$,

$$
X \otimes I = \begin{pmatrix}0&0&1&0\\0&0&0&1\\1&0&0&0\\0&1&0&0\end{pmatrix}.
$$

Aplicada a $|00\rangle$ (el primer vector canónico) da su primera columna, $(0, 0, 1, 0)$, que es $|10\rangle$: la convención del curso, $X$ en $q_0$ de dos qubits produce $|10\rangle$. La regla que lo explica es $(A \otimes B)(u \otimes v) = (Au) \otimes (Bv)$: cada factor actúa sobre su propio qubit. Dos compuertas en cables distintos «no se enteran» una de la otra, conmutan y se ejecutan a la vez.

Ahora la advertencia que da sentido a todo el capítulo siguiente. Un producto de dos vectores usa cuatro números ($\alpha, \beta, \gamma, \delta$) pero solo describe una parte pequeña de los vectores de cuatro entradas. Prueba con $(|00\rangle + |11\rangle)/\sqrt{2}$. Si fuera un producto, tendría $\alpha\gamma = 1/\sqrt{2}$ y $\beta\delta = 1/\sqrt{2}$, y a la vez $\alpha\delta = 0$ (la amplitud de $|01\rangle$) y $\beta\gamma = 0$. Pero $\alpha\delta = 0$ obliga a $\alpha = 0$ o $\delta = 0$, y entonces uno de los dos productos que deben valer $1/\sqrt{2}$ se anula. Es una contradicción: **ese estado no es un producto**. Los estados de varios qubits que no se factorizan se llaman **entrelazados** (*entangled*) y son el tema del [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html); la mayoría de los vectores de $\mathbb{C}^{2^n}$ son así.

## 2ⁿ amplitudes: por qué simular 50 qubits ya no cabe en la memoria

Con tres qubits hay $2^3 = 8$ productos de base ($|000\rangle, \ldots, |111\rangle$) y el estado general es una combinación $\sum_{x} c_x |x\rangle$ de las ocho, con $\sum_x |c_x|^2 = 1$. En general, $n$ qubits viven en un espacio de $N = 2^n$ dimensiones. El estado de $n$ qubits no es $n$ copias de un estado de un qubit: es un vector con $2^n$ números complejos.

Eso tiene un costo que se calcula con una línea. Un simulador clásico que guarda el **vector de estado** (*state vector*) necesita una amplitud por cada estado base, y una amplitud compleja son dos `float64` de 8 bytes: 16 bytes. La memoria es $16 \cdot 2^n$ bytes:

- 20 qubits: $2^{20}$ amplitudes, 16 MiB. Cabe en una página web.
- 30 qubits: $2^{30} = 1.073.741.824$ amplitudes, 16 GiB. Es toda la memoria de trabajo (RAM, *random access memory*, memoria de acceso aleatorio) de un portátil grande.
- 40 qubits: 16 TiB. Más que un servidor normal.
- 50 qubits: $2^{50}$ amplitudes, 16 PiB (unos 18 petabytes). No cabe en ninguna máquina que puedas comprar.

(Las unidades **MiB**, **GiB**, **TiB** y **PiB** son múltiplos de 1.024: *mebibyte*, *gibibyte*, *tebibyte* y *pebibyte*.) Cada qubit que se agrega duplica la memoria, y también el trabajo: una compuerta toca las $2^n$ amplitudes. Por eso 30 qubits son cómodos en un simulador y 50 no se pueden simular guardando el estado completo.

*Diagrama: **La memoria crece al doble por qubit.** Cada barra mide $n$, no la memoria: de 10 a 50 qubits la memoria se multiplica por $2^{40}$, un billón de veces, y pasa de 16 KiB a 16 PiB. La línea marca los 30 qubits, que ocupan los 16 GiB de un portátil.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-diagrama-2))

Hay dos matices que conviene decir de una vez. Primero, no significa que un computador cuántico «guarde» $2^{50}$ números: guarda 50 qubits físicos. La cuenta describe lo caro que es *describirlo* con un computador clásico, y por eso es un argumento a favor de la ventaja cuántica. Segundo, ese espacio enorme no se puede leer: al medir, de los 50 qubits salen 50 bits, no $2^{50}$ amplitudes. (Un resultado de Holevo, 1973, dice que $n$ qubits no transportan más de $n$ bits clásicos.) El poder está en lo que se puede hacer con las amplitudes antes de medir, que es el tema de la parte 3. Y tercero, hay circuitos concretos, con poco entrelazamiento o formados solo por compuertas $H$, $S$ y CNOT, que se simulan con muchos más qubits usando otras técnicas; lo que no cabe es el caso general.

> **Laboratorio interactivo: Agrega qubits al simulador y mira crecer el vector de estado y la memoria que necesita**
>
> Mueve el deslizador de 1 a 50 qubits. Hasta 5 el laboratorio guarda el vector completo: aplica $H$, $X$, $T$ y CNOT y mira las amplitudes (largo = módulo, color = fase) y el circuito que vas armando. Con «Preparar Bell» ($H$ en $q_0$ y CNOT de $q_0$ a $q_1$) la pureza de $q_0$ baja a 0,5: $q_0$ ya no tiene un estado propio, está entrelazado con $q_1$. Con n mayor solo se calcula la memoria: 30 qubits son 16 GiB y 50, 16 PiB. «Medir 1000 veces» usa la semilla 42; con $H$ en un qubit da 480 ceros y 520 unos.
>
> Cada amplitud es un número complejo de 16 bytes (dos *float64*), así que n qubits piden 16 · 2ⁿ bytes. Con n ≤ 5 el laboratorio guarda el vector completo y deja aplicar compuertas; con n mayor solo calcula la memoria. «Preparar Bell» aplica H en q0 y CNOT de q0 a q1: la pureza de q0 baja de 1 a 0,5, la marca de un estado que no es un producto.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-lab-1

### Práctica (en la terminal): Mide cuánto tarda y cuánta memoria usa un vector de estado de verdad

Vas a escribir un programa corto con NumPy, el mismo de la carpeta `cuantica` del capítulo 2, que guarda el estado de $n$ qubits, aplica $n$ compuertas $H$ y mide el tiempo. Activa tu entorno virtual (si no lo tienes, créalo como en el capítulo 2: `python -m venv .venv` dentro de la carpeta `cuantica`, e instala NumPy con `pip install numpy`):

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
notepad estado.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
nano estado.py
```

Pega este programa y guárdalo. La función `aplicar` hace lo mismo que el producto $I \otimes \cdots \otimes H \otimes \cdots \otimes I$ sin construir nunca la matriz de $2^n \times 2^n$: reorganiza el vector para que el qubit $q$ sea un eje de tamaño 2.

```
import time
import numpy as np

H = np.array([[1, 1], [1, -1]]) / np.sqrt(2)

def aplicar(psi, g, q, n):
    """Aplica la compuerta g (2x2) al qubit q (q0 = el bit de la izquierda del ket)."""
    v = psi.reshape(2**q, 2, 2**(n - q - 1))
    sal = np.empty_like(v)
    sal[:, 0, :] = g[0, 0] * v[:, 0, :] + g[0, 1] * v[:, 1, :]
    sal[:, 1, :] = g[1, 0] * v[:, 0, :] + g[1, 1] * v[:, 1, :]
    return sal.reshape(-1)

for n in (10, 14, 18, 22):
    psi = np.zeros(2**n, dtype=np.complex128)
    psi[0] = 1
    t = time.perf_counter()
    for q in range(n):
        psi = aplicar(psi, H, q, n)
    seg = time.perf_counter() - t
    print(f"n = {n:2d}: {psi.size:>10,} amplitudes, {psi.nbytes / 2**20:8.2f} MiB, {seg:6.3f} s para n compuertas H")
    assert np.allclose(psi, 1 / np.sqrt(2**n))
```

```
python estado.py
```

**Qué observar:** la memoria sale exacta: 0,02 MiB para $n = 10$, 0,25 para 14, 4,00 para 18 y 64,00 para 22, cada cuatro qubits multiplicada por 16, y es lo que predice $16 \cdot 2^n$ bytes. El tiempo sube todavía más rápido, porque a cada paso se suma que hay más compuertas ($n$) y cada una toca más amplitudes ($2^n$); los segundos exactos dependen de tu equipo. La comprobación final confirma que $n$ compuertas $H$ sobre $|0\cdots0\rangle$ dan todas las amplitudes iguales a $1/\sqrt{2^n}$. Agrega 24 a la lista si tu máquina tiene al menos 1 GiB libre, y piensa qué pasaría con 34.

## CNOT y las compuertas controladas

Hace falta una compuerta que haga que un qubit dependa de otro. Es el equivalente cuántico de un `if`: «si este qubit vale 1, haz esto al otro». La **compuerta NO controlada** (*controlled NOT*, **CNOT**, o *CX*) tiene un qubit de **control** y uno **objetivo** (*target*): si el control vale $|1\rangle$, aplica $X$ al objetivo; si vale $|0\rangle$, no hace nada. En la base computacional es una suma módulo 2, o XOR (*exclusive or*, «o exclusivo»), in situ, $|a, b\rangle \mapsto |a, a \oplus b\rangle$:

$$
|00\rangle \mapsto |00\rangle,\quad |01\rangle \mapsto |01\rangle,\quad |10\rangle \mapsto |11\rangle,\quad |11\rangle \mapsto |10\rangle,
$$

$$
\mathrm{CNOT} = \begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&1\\0&0&1&0\end{pmatrix} = |0\rangle\langle 0| \otimes I + |1\rangle\langle 1| \otimes X.
$$

En los circuitos el control es un punto negro y el objetivo, un círculo con una cruz ($\oplus$). La segunda forma de la fórmula es la que se generaliza: una **compuerta controlada** (*controlled gate*) $C(U) = |0\rangle\langle 0| \otimes I + |1\rangle\langle 1| \otimes U$ aplica cualquier unitaria $U$ al objetivo cuando el control vale 1. Con $U = Z$ sale la compuerta Z controlada (CZ, *controlled Z*), que invierte la fase de $|11\rangle$ y deja todo lo demás: $\mathrm{diag}(1, 1, 1, -1)$. Es simétrica (no hay control ni objetivo, solo «los dos valen 1») y de ahí sale un truco muy usado: como $HZH = X$ (capítulo 3), $\mathrm{CNOT} = (I \otimes H)\, CZ\, (I \otimes H)$.

*Diagrama: **La compuerta CNOT.** A la izquierda, su símbolo (punto en el control, $\oplus$ en el objetivo); en el centro, su tabla de entrada y salida; a la derecha, su matriz $4 \times 4$, que intercambia $|10\rangle$ y $|11\rangle$. Abajo, $H$ y después CNOT fabrican $(|00\rangle + |11\rangle)/\sqrt{2}$, el estado de Bell $|\Phi^+\rangle$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-diagrama-3))

Fíjate en lo que **no** hace. Con control y objetivo en estados base, el CNOT copia: $|a\rangle|0\rangle \mapsto |a\rangle|a\rangle$ para $a = 0, 1$. Pero con el control en superposición, $|+\rangle|0\rangle = (|00\rangle + |10\rangle)/\sqrt{2}$ se transforma en $(|00\rangle + |11\rangle)/\sqrt{2}$, que no es $|+\rangle|+\rangle$ (esa tiene cuatro amplitudes iguales a $1/2$). El CNOT copia los estados base, no las superposiciones; y lo que produce con una superposición es justo el estado entrelazado de la sección anterior. Es el ladrillo con el que se construye el entrelazamiento, y por qué copiar un estado desconocido es imposible lo demuestra el [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html). Otras dos propiedades que vas a usar: tres CNOT encadenados en vaivén intercambian dos qubits (**SWAP**, «intercambio», $\mathrm{CNOT}_{0\to1}\,\mathrm{CNOT}_{1\to0}\,\mathrm{CNOT}_{0\to1}$), y rodeado de $H$ en los dos qubits, un CNOT cambia su dirección: $(H \otimes H)\,\mathrm{CNOT}_{0\to1}\,(H \otimes H) = \mathrm{CNOT}_{1\to0}$. En la base $|+\rangle, |-\rangle$ el «control» es el que recibe la fase, una idea que el [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html) llama retroceso de fase.

### El orden de los bits en Qiskit

Todo el curso escribe $|q_0 q_1 \ldots q_{n-1}\rangle$: el qubit $q_0$, el cable de arriba, es el bit de la **izquierda**. **Qiskit** (*Qiskit*, el kit de desarrollo de IBM para circuitos cuánticos, de código abierto) hace lo contrario: escribe $|q_{n-1} \ldots q_1 q_0\rangle$, con $q_0$ a la **derecha**. Es la convención *little-endian* de los números binarios, donde el índice de un estado base es $\sum_i q_i 2^i$, cómoda para aritmética. El circuito se dibuja igual (con $q_0$ arriba) y la física es la misma; cambia cómo se imprime la cadena. Con un solo qubit no se nota. Con dos o más, `X` en $q_0$ da $|10\rangle$ en el curso y la cadena `'01'` en Qiskit.

*Diagrama: **El mismo estado, escrito al revés.** Con una $X$ solo en $q_0$, el curso lee $|100\rangle$ y Qiskit imprime `'001'`. Para pasar de Qiskit al curso se da vuelta la cadena (`clave[::-1]`); un estado simétrico como 101 engaña porque se lee igual de los dos lados.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-diagrama-5))

### Práctica (en la terminal): Instala Qiskit en tu carpeta `cuantica` y corre el circuito de Bell

La carpeta `cuantica` y su entorno virtual `.venv` salen del capítulo 2 (donde instalaste NumPy). Aquí le agregas Qiskit y su simulador local, `qiskit-aer`, y escribes `bell.py`. Todo corre en tu equipo, sin cuentas ni hardware real:

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
```

```
pip install qiskit qiskit-aer
```

Crea el archivo:

```
# Windows (PowerShell)
notepad bell.py

# macOS y Linux
nano bell.py
```

Pega este contenido y guarda. Es el circuito de la figura de arriba más la medición de mil tiros con semilla fija:

```
from qiskit import QuantumCircuit, transpile
from qiskit.quantum_info import Statevector
from qiskit_aer import AerSimulator

# 1) El circuito de Bell: H en q0 y CNOT de q0 a q1
qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)
print(qc.draw())
print("profundidad:", qc.depth(), "| compuertas:", qc.size())
print("vector de estado:", Statevector(qc).data.round(4))

# 2) Medirlo 1000 veces en el simulador local, con semilla fija
qm = qc.copy()
qm.measure_all()
sim = AerSimulator(seed_simulator=42)
conteos = sim.run(transpile(qm, sim), shots=1000).result().get_counts()
print("conteos:", dict(sorted(conteos.items())))

# 3) El orden de los bits: X solo en q0
qx = QuantumCircuit(2)
qx.x(0)
probs = {str(k): float(v) for k, v in Statevector(qx).probabilities_dict().items()}
print("Qiskit escribe el resultado como", probs)
print("el curso lo escribe como        ", {k[::-1]: v for k, v in probs.items()})
```

```
python bell.py
```

**Qué observar:** el dibujo muestra $q_0$ arriba con $H$ y un punto, y $q_1$ abajo con el $\oplus$ (la «X» de Qiskit). La profundidad es 2 y hay 2 compuertas. El vector de estado es `[0.7071+0.j 0.+0.j 0.+0.j 0.7071+0.j]`: amplitud $1/\sqrt{2} \approx 0{,}7071$ en $|00\rangle$ y $|11\rangle$ y cero en los otros dos. En los mil tiros solo aparecen `00` y `11`, nunca `01` ni `10`, repartidos casi mitad y mitad (con la semilla 42 y Aer 0.18.4 salen `{'00': 510, '11': 490}`; con otra versión pueden variar unas decenas). Y la última línea: Qiskit imprime `'01'` donde el curso escribe `'10'`. Cambia el programa para usar `qx.x(1)` y verifica que ahora Qiskit imprime `'10'`.

## Toffoli y la computación clásica reversible

Una compuerta cuántica siempre se puede deshacer (es unitaria), así que cualquier cálculo clásico que quieras correr en un circuito cuántico debe ser **reversible** (*reversible*): de la salida se tiene que poder recuperar la entrada. Las compuertas clásicas comunes no lo son. La AND (*and*, «y») de dos bits tiene tres entradas distintas ($00$, $01$, $10$) que dan la misma salida, 0, así que de un 0 no sabes de dónde vino.

> **Imagínalo así.** Es como un cuaderno donde no se puede usar goma de borrar: cada cuenta se hace en una hoja nueva que conserva los datos de partida, de modo que siempre se puede volver hacia atrás. A cambio de no borrar, gastas hojas (qubits auxiliares).

La **compuerta de Toffoli** (*Toffoli gate*, también **CCNOT**, NO con dos controles) tiene dos controles y un objetivo: invierte el objetivo solo si los dos controles valen 1, $|a, b, c\rangle \mapsto |a, b, c \oplus ab\rangle$. Es una permutación de los ocho estados base de tres qubits, que intercambia $|110\rangle$ y $|111\rangle$, y se dibuja como el CNOT con dos puntos. Con ella sale todo:

- **AND** con el objetivo en 0: $c \oplus ab = ab$.
- **NAND** (*not and*, «no y») con el objetivo en 1: $1 \oplus ab = \overline{ab}$, y la NAND basta para construir cualquier circuito clásico.
- **Copia** (*fan-out*): un CNOT con el objetivo en 0 copia un bit.
- **NOT**: la compuerta $X$.

Por tanto, **cualquier circuito clásico con $s$ compuertas se vuelve un circuito reversible con $O(s)$ compuertas de Toffoli y CNOT**, a cambio de bits auxiliares y de «basura» que se limpia al final (Bennett, 1973). Es lo que usan los oráculos del capítulo 6 y la exponenciación modular del algoritmo de Shor: un cuántico es *al menos* tan capaz como uno clásico. (Un aparte de la física: borrar un bit disipa al menos $k_B T \ln 2$ de energía, el principio de Landauer, 1961; la computación reversible lo evita. Los computadores comunes aún están lejos de ese límite.)

*Diagrama: **Un sumador completo reversible.** Cuatro qubits ($a$, $b$, $c_{in}$ y un acarreo en cero), cinco compuertas, dos de ellas Toffoli. Al terminar, $a$ y $b$ están como al principio, la suma $s$ queda en la línea de $c_{in}$ y el acarreo de salida, en la cuarta línea. El ejemplo suma $1 + 1 + 1 = 3$, que en binario es 11.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-diagrama-4))

El ejemplo clásico es el **sumador completo** (*full adder*), la celda con la que una ALU (*arithmetic logic unit*, unidad aritmético-lógica) suma bits: entran $a$, $b$ y un acarreo de entrada $c_{in}$ y salen la suma $s = a \oplus b \oplus c_{in}$ y un acarreo de salida $c_{out} = ab \oplus (a \oplus b)c_{in}$, la mayoría de los tres. La figura lo arma con dos Toffoli y tres CNOT sin perder las entradas. Con $a = b = c_{in} = 1$: la primera Toffoli pone $c_{out} = 1$; el CNOT deja $b = 0$; la segunda Toffoli no cambia nada (porque $b = 0$); el cuarto paso deja $s = 1 \oplus 0 = 1$; y el último restaura $b = 1$.

> **Laboratorio interactivo: Arma un sumador reversible con Toffoli y CNOT y pruébalo con todas las entradas**
>
> Agrega compuertas (CNOT o Toffoli, eligiendo control y objetivo) hasta que el circuito suma. La tabla prueba las ocho entradas y marca con ✓ cada una correcta. Hay dos metas: el medio sumador (suma $a \oplus b$ en $q_1$, acarreo en $q_3$) y el sumador completo (suma en $q_2$, acarreo en $q_3$). Los botones «Cargar» ponen una solución; con el medio sumador activo y el circuito completo verás cómo falla la meta porque $b$ se restauró. Abajo, la entrada $a = |+\rangle$, $b = 1$: una sola corrida calcula las dos sumas a la vez, como un estado entrelazado $(|0110\rangle + |1101\rangle)/\sqrt{2}$, aunque medirlo da solo una.
>
> Cada compuerta es una permutación de los estados base: se puede deshacer aplicándola otra vez. Por eso el circuito entero también es reversible, y las entradas que no se necesitan se conservan en las salidas (a, y b o c_in según el diseño). Un Toffoli se descompone en 6 CNOT y 9 compuertas de un qubit (2 H y 7 T o T†), así que se cuenta el costo elemental con ese factor.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html#04-lab-2

Esa última línea es el primer atisbo de lo que el curso ha dicho que no es: con una entrada en superposición, el sumador «suma las dos entradas a la vez», pero el resultado es un estado entrelazado de los dos casos, y al medirlo sale uno solo. Para sacar provecho hace falta que la interferencia ordene las amplitudes antes de medir, y eso es lo que arman los capítulos 6 y 7.

## Conjuntos universales: {H, T, CNOT} y el teorema de Solovay-Kitaev

¿Cuántas compuertas distintas hacen falta? Un **conjunto universal** (*universal gate set*) es un conjunto de compuertas con las que se puede aproximar cualquier unitaria sobre $n$ qubits con tanta precisión como se quiera. Hay dos resultados, y conviene separarlos:

1. **Un qubit más CNOT, exactos.** Cualquier unitaria sobre $n$ qubits es un producto de compuertas de un qubit y CNOT (Barenco y otros, 1995). Pero las compuertas de un qubit son un continuo: infinitas.
2. **Un conjunto finito, aproximado.** Las compuertas $\{H, T, \mathrm{CNOT}\}$ bastan para aproximar cualquier unitaria con la precisión que se quiera (Nielsen y Chuang, sección 4.5). Para un qubit, el bosquejo de la idea es: $HT$ y $TH$ son rotaciones de la esfera de Bloch sobre dos ejes distintos por un ángulo que es un múltiplo irracional de $\pi$, así que sus potencias se acercan tanto como se quiera a cualquier rotación sobre ese eje, y combinar dos ejes cubre toda la esfera.

Hay una advertencia: **casi todas las unitarias necesitan un número exponencial de compuertas** (un conteo: con $g$ compuertas, los circuitos de largo $L$ son a lo sumo $g^L$, y las unitarias forman un continuo de dimensión $4^n$). Que un conjunto sea universal no hace eficiente cada cálculo, sino que existe un circuito. Los algoritmos del curso son las excepciones: unitarias con un circuito corto.

Y la pregunta práctica es cuántas compuertas cuesta una precisión $\varepsilon$. La respuesta es el **teorema de Solovay-Kitaev** (Kitaev, 1997; Solovay lo anunció antes): si un conjunto finito de compuertas de un qubit es cerrado bajo inversas y genera un conjunto denso, cualquier unitaria de un qubit se aproxima con error $\varepsilon$ con $O(\log^c (1/\varepsilon))$ compuertas del conjunto, donde la versión de Dawson y Nielsen da $c \approx 3{,}97$, y hay un algoritmo clásico que halla la secuencia en tiempo parecido. Lo que importa es que **la precisión es barata (polilogarítmica)**: pasar de 1 % a $10^{-9}$ de error no multiplica el circuito por mil millones, sino por unos cientos; y como todos los conjuntos universales se traducen entre sí con ese costo, la elección del conjunto es una decisión de ingeniería y no cambia qué es eficiente. Algoritmos posteriores bajan el exponente casi a 1: el de Ross y Selinger sintetiza rotaciones $R_z$ con compuertas $\{H, S, T\}$ con un costo cercano a lineal en $\log(1/\varepsilon)$.

En la práctica el conjunto que cuenta es **Clifford + T**: Clifford son $\{H, S, \mathrm{CNOT}\}$, que (Gottesman-Knill) un computador clásico simula con eficiencia, y la compuerta $T$ es lo que le da poder cuántico. Por eso, en los códigos de corrección de errores del [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html), las Clifford son baratas y las $T$ son las que cuestan caro, y la métrica de un circuito es su número de $T$.

## Profundidad, ancho y costo de un circuito

Un circuito se mide con tres números. El **ancho** (*width*) es el número de qubits, contando los auxiliares. El **tamaño** (*size*) es el número de compuertas. La **profundidad** (*depth*) es la longitud del camino más largo: compuertas en qubits distintos se ejecutan a la vez, y se cuentan como una sola capa. El circuito de Bell tiene ancho 2, tamaño 2 y profundidad 2 (el CNOT necesita la salida de la $H$); el sumador de la figura tiene ancho 4, tamaño 5 y profundidad 5 (cada compuerta toca un qubit que usó la anterior).

Cada medida cuesta algo distinto. El **ancho** es la memoria del simulador y los qubits del chip. La **profundidad** es el tiempo, y como los qubits pierden su estado con el tiempo (decoherencia, [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html)), un circuito demasiado profundo ya no calcula nada. El **tamaño** pesa por la tasa de error, y no todas las compuertas pesan igual: las de dos qubits duran más y fallan más (de ordinario, con un error unas diez veces mayor) que las de un qubit, y las $T$ son las caras de una máquina con corrección de errores. Con eso se cuenta el sumador a nivel elemental: cada Toffoli se descompone en 6 CNOT y 9 compuertas de un qubit (2 $H$ y 7 $T$ o $T^\dagger$, Nielsen y Chuang, fig. 4.9), unas 15 en total, así que el sumador de 5 compuertas se convierte en unas $3 + 2 \cdot 15 = 33$. El laboratorio de arriba lo calcula.

Y un chip real agrega un último costo, la conectividad: si dos qubits no son vecinos hay que mover estados con compuertas SWAP, que son tres CNOT cada una. Eso es la **transpilación** (*transpilation*), tema del [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html). Por eso un buen diseño cuenta compuertas de dos qubits y profundidad, no el número de líneas de código.

> **En la práctica.** Los equipos que desarrollan algoritmos cuánticos casi nunca empiezan en un chip: prueban en un simulador de vector de estado, hasta donde alcance la memoria (en un portátil, hacia los 28 a 30 qubits, que es lo que sale de $16 \cdot 2^n$ bytes). Para circuitos más grandes con poco entrelazamiento se usan otras técnicas de simulación (redes de tensores, simuladores de estabilizadores), y para más allá, el hardware real. Las bibliotecas de uso común (Qiskit, Cirq, PennyLane) ofrecen el vector de estado completo, la medición con tiros y los modelos de ruido; cuentan profundidad y tamaño como parte de su análisis de un circuito, y transpilan al conjunto de compuertas del dispositivo antes de ejecutar.

## La idea clave

El estado de $n$ qubits es un vector de $2^n$ amplitudes, el producto tensorial de los qubits cuando no están entrelazados y un vector cualquiera cuando sí lo están. El CNOT, con las compuertas de un qubit, basta para construir cualquier circuito, y con él se simula todo cálculo clásico reversible (Toffoli, sumadores). **El estado de $n$ qubits vive en $2^n$ dimensiones, pero solo se accede a él midiendo.** El [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html) explota lo que el producto tensorial no puede describir: el entrelazamiento.

## Pruébate

### Pruébate

- **¿Cuál es el vector $|1\rangle \otimes |0\rangle$ y en qué posición del vector de cuatro entradas está su único 1?**
  Respuesta: Es $(0, 0, 1, 0)$, el estado $|10\rangle$: el 1 está en la posición 2 (contando desde 0), el número binario $10$.
- **¿Cuánta memoria pide guardar el vector de estado de 32 qubits?**
  Respuesta: $2^{32} \cdot 16$ bytes $= 2^{36}$ bytes $= 64$ GiB.
- **¿Qué da un CNOT de $q_0$ a $q_1$ sobre $|+\rangle|0\rangle$, y por qué no es $|+\rangle|+\rangle$?**
  Respuesta: Da $(|00\rangle + |11\rangle)/\sqrt{2}$, un estado de Bell. $|+\rangle|+\rangle$ tiene cuatro amplitudes iguales a $1/2$; este tiene dos amplitudes y no se factoriza.
- **¿Por qué la AND de dos bits no puede ser una compuerta cuántica, y cómo la rescata la Toffoli?**
  Respuesta: Porque tres entradas distintas dan la misma salida y una unitaria es reversible. La Toffoli conserva $a$ y $b$ y pone $ab$ en un tercer qubit que empieza en 0.
- **¿Qué profundidad y qué tamaño tiene el circuito con $H$ en $q_0$, $H$ en $q_1$ y después un CNOT de $q_0$ a $q_1$?**
  Respuesta: Tamaño 3; profundidad 2, porque las dos $H$ son una sola capa y el CNOT va después.
- **¿Qué afirma el teorema de Solovay-Kitaev y por qué importa?**
  Respuesta: Que con un conjunto finito y denso de compuertas, cualquier unitaria de un qubit se aproxima con error $\varepsilon$ con $O(\log^c(1/\varepsilon))$ compuertas, así que la precisión es barata y la elección del conjunto no cambia qué es eficiente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una red de tensores (*tensor network*) y por qué permite simular circuitos de más de 50 qubits cuando tienen poco entrelazamiento?
   Pista: busca «tensor network quantum circuit simulation matrix product state».
2. ¿Hasta cuántos qubits simulan hoy los simuladores de estabilizadores y para qué los usan quienes diseñan códigos de corrección de errores?
   Pista: busca «Stim stabilizer circuit simulator».
3. ¿Qué compuertas de dos qubits usan de forma nativa los chips de superconductores y los de iones atrapados (CZ, iSWAP, Mølmer-Sørensen)?
   Pista: busca «native two-qubit gates superconducting trapped ion».
4. ¿Cuántas compuertas $T$ cuesta, según Ross y Selinger, sintetizar una rotación con error $10^{-10}$, y por qué su costo se considera casi óptimo?
   Pista: busca «Ross Selinger optimal Clifford+T z-rotations T-count».

## Para saber más

### Para saber más

- [Barenco y otros: Elementary gates for quantum computation (1995)](https://arxiv.org/abs/quant-ph/9503016) · el artículo que muestra que las compuertas de un qubit y el CNOT bastan, en inglés
- [Dawson y Nielsen: The Solovay-Kitaev algorithm](https://arxiv.org/abs/quant-ph/0505030) · una exposición clara del teorema y su algoritmo, en inglés
- [Ross y Selinger: Optimal ancilla-free Clifford+T approximation of z-rotations](https://arxiv.org/abs/1403.2975) · cómo sintetizar rotaciones con Clifford + T con costo casi óptimo, en inglés
- [IBM Quantum Learning: Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information) · el curso de IBM, con su sección de varios sistemas y circuitos en Qiskit, en inglés
- [John Preskill: página con sus notas de curso (Caltech)](https://www.theory.caltech.edu/~preskill/) · desde ahí se llega a las notas gratuitas de los cursos de computación cuántica de Caltech (Ph219), en inglés
