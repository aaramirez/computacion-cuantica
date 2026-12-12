---
titulo: "Corrección de errores cuánticos"
curso: "Computación cuántica"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Corrección de errores cuánticos

*El capítulo anterior terminó con una cuenta incómoda: con un 0,5 % de error por compuerta, un circuito pierde la mitad de su fidelidad en unas 138 compuertas, y Shor necesita miles de millones. La salida no es construir qubits perfectos sino proteger la información con redundancia, como hace un disco o un enlace de fibra con sus códigos de corrección. En el mundo cuántico eso parece imposible por tres razones (no se puede copiar, medir destruye y los errores son continuos), y sin embargo funciona. Este capítulo explica cómo: el código de repetición (guardar un dato varias veces y votar) de tres qubits y la medición del síndrome, el código de Shor de nueve qubits, el formalismo de estabilizadores y el código de Steane, el código de superficie sobre una rejilla, el teorema del umbral y el costo real de un qubit lógico en qubits físicos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html.

El material de Computación está en proceso de curado: puede tener errores.

Con este capítulo el simulador gana la pieza de protección: **qubits de revisión** (ancillas) que miden el síndrome, una rejilla de código de superficie y una curva del umbral. Usa el ruido del [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html) y la no clonación del [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html); prepara el [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html), donde el hardware real se mide contra estas cuentas.

## Por qué no basta copiar: no clonación y errores continuos

En un enlace clásico se protege un bit repitiéndolo, con un **código de repetición** (*repetition code*): se manda $0 \to 000$ y $1 \to 111$, y el receptor **vota por mayoría**. Si un bit cambia, los otros dos lo corrigen. En un qubit parece que todo falla:

1. **No se puede copiar.** Para repetir $|\psi\rangle$ tres veces hay que construir $|\psi\rangle|\psi\rangle|\psi\rangle$, y el teorema de no clonación ([capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html)) lo prohíbe para un estado desconocido.
2. **Medir destruye.** Votar exige leer cada copia, y leer colapsa la superposición ([capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html)).
3. **Los errores son continuos.** Un bit solo se voltea o no; un qubit puede rotar un ángulo $\epsilon$ cualquiera. Hay infinitos errores posibles, y no se pueden corregir uno por uno.

> **Imagínalo así.** Es como proteger una carta escrita a mano que no se puede fotocopiar ni leer en voz alta. Se guarda la carta en tres cajas encadenadas de modo que ninguna caja la contiene sola, y en vez de abrirlas se **comparan las cerraduras de a pares**: «¿la caja 1 y la caja 2 se abrieron igual?». Si una cerradura fue forzada, la comparación lo delata y se sabe cuál reparar, sin haber leído nunca la carta.

Cada obstáculo tiene su respuesta, y juntas son todo el campo:

- **Contra la no clonación: redundancia sin copia.** El estado se reparte en un estado entrelazado, como $a|000\rangle + b|111\rangle$. No es $|\psi\rangle^{\otimes 3}$ (esa tendría términos cruzados como $|001\rangle$): es una **codificación**, y se puede construir con CNOT (*controlled-NOT*, NOT controlado: invierte un qubit si otro vale 1).
- **Contra la medición: medir el síndrome, no el estado.** Se miden **paridades** entre qubits («¿son iguales?»), que no dicen qué valor tienen. Se aprende qué error hubo y no se aprende nada de lo que se calcula.
- **Contra lo continuo: la digitalización de errores.** Un error pequeño de un qubit es una combinación de los cuatro Paulis, $E = e_0 I + e_1 X + e_2 Y + e_3 Z$ (cualquier matriz $2\times2$ lo es). Medir el síndrome **proyecta** esa combinación sobre uno de sus términos: o no hubo error, o hubo exactamente un $X$, un $Y$ o un $Z$. Con una rotación $R_x(\epsilon) = \cos\frac{\epsilon}{2}\,I - i\sin\frac{\epsilon}{2}\,X$ del eje $x$, el síndrome da «ningún error» con probabilidad $\cos^2\frac{\epsilon}{2}$ y «hubo un $X$» con $\sin^2\frac{\epsilon}{2}$; en el segundo caso se aplica $X$ y queda corregido. **Basta saber corregir $X$ y $Z$** (y de ahí $Y$).

*Diagrama: **Tres obstáculos y tres respuestas.** A la izquierda, lo que impide copiar el truco clásico: no clonación, la medición destruye el estado y los errores son un continuo. A la derecha, la respuesta de cada uno: codificar en un estado entrelazado en lugar de copiar, medir paridades (el síndrome) en lugar de qubits, y digitalizar el error al medir (solo quedan $X$, $Y$, $Z$ o nada).* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-diagrama-1))

## El código de repetición de tres qubits y la medición del síndrome

El código más simple protege contra un solo tipo de error, la **inversión de bit** ($X$). Se **codifica** un qubit $a|0\rangle + b|1\rangle$ en tres:

$$
a|0\rangle + b|1\rangle \;\longmapsto\; a|000\rangle + b|111\rangle,
$$

con dos CNOT desde $q_0$ hacia $q_1$ y $q_2$ (el estado de $q_0$ ya traía las amplitudes y las CNOT las reparten). Se llama **estado lógico** (*logical state*) al codificado: $|0_L\rangle = |000\rangle$, $|1_L\rangle = |111\rangle$. Si un $X$ voltea un qubit cualquiera, el estado sale del subespacio de «todos iguales»; ahí se ve el error.

Para detectarlo se miden dos **paridades**, los observables $Z_0Z_1$ y $Z_1Z_2$ (sus valores son $+1$ si los dos qubits son iguales y $-1$ si son distintos). Cada una se mide con un **qubit auxiliar** (*ancilla*) que recibe dos CNOT, una desde cada qubit del par, y luego se mide el auxiliar: lee $0$ si los dos eran iguales y $1$ si eran distintos. El resultado es el **síndrome** (*syndrome*), de dos bits $(s_1, s_2)$:

| Síndrome (s1, s2) | Qué pasó | Corrección |
|---|---|---|
| 00 | sin error | nada |
| 10 | X en q0 | X en q0 |
| 11 | X en q1 | X en q1 |
| 01 | X en q2 | X en q2 |

Un ejemplo con el estado del capítulo 2, $a = \cos\frac{\pi}{6}$ y $b = e^{i\pi/4}\sin\frac{\pi}{6}$. Un $X$ en $q_1$ lo vuelve $a|010\rangle + b|101\rangle$. En **las dos** ramas $q_0 \ne q_1$ y $q_1 \ne q_2$: el síndrome es $11$ con certeza, y por eso **medirlo no colapsa la superposición** entre $a|\ldots\rangle$ y $b|\ldots\rangle$: el síndrome es el mismo para las dos amplitudes y no revela nada de $a$ y $b$. Se aplica $X$ a $q_1$ y vuelve $a|000\rangle + b|111\rangle$.

*Diagrama: **Código de repetición de tres qubits.** Los cables, de arriba abajo: $q_0$, $q_1$, $q_2$ (datos) y dos auxiliares, $s_1$ y $s_2$. (1) Dos CNOT desde $q_0$ codifican. (2) Un error $X$ en cualquier qubit (rojo). (3) El auxiliar $s_1$ recibe CNOT desde $q_0$ y $q_1$ (mide $Z_0Z_1$) y $s_2$ desde $q_1$ y $q_2$ (mide $Z_1Z_2$); luego se miden los dos. (4) Según el síndrome, una corrección $X$ en el qubit señalado. El estado codificado nunca se mide.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-diagrama-2))

Si cada qubit se invierte con probabilidad $p$ de forma independiente, el código **falla** cuando se invierten dos o tres (la votación se equivoca): la probabilidad de error lógico es

$$
p_L = 3p^2(1-p) + p^3 = 3p^2 - 2p^3.
$$

Con $p = 0{,}01$ da $0{,}000298$; con $p = 0{,}1$, $0{,}028$; con $p = 0{,}3$, $0{,}216$; con $p = 0{,}5$, exactamente $0{,}5$. El código **mejora** el qubit solo cuando $p < 1/2$, y la mejora es **cuadrática**: reducir $p$ a una décima reduce $p_L$ a una centésima. Pero hay una trampa: este código solo ve inversiones de bit. Un error de **fase** $Z$ en cualquier qubit cambia el estado a $a|000\rangle - b|111\rangle$ con síndrome $00$, y pasa **inadvertido**: la probabilidad de un $Z$ lógico es $3p(1-p)^2 + p^3$, mayor que $p$. Con $p = 0{,}01$ son $0{,}0294$, casi el triple, así que **un código que solo cuida un tipo de error empeora el otro**. El caso simétrico (cambiar a la base $\{|+\rangle, |-\rangle\}$ con Hadamard) corrige fases y deja pasar bits. Hacen falta los dos a la vez.

> **Laboratorio interactivo: Código de repetición: inyecta un error, mide el síndrome y corrige sin tocar el estado codificado**
>
> Un simulador de 5 qubits (3 de datos y 2 auxiliares) con el estado del capítulo 2 ($\theta = \pi/3$, $\varphi = \pi/4$). Pulsa «Paso» para codificar, inyectar los errores que marcaste, medir el síndrome y corregir. Con un solo $X$ el síndrome lo ubica y la fidelidad vuelve a 1; con dos $X$ el código **corrige mal** (el error lógico $3p^2$) y la fidelidad cae a $0{,}375$; con un $Z$ el síndrome es $00$ y la fidelidad queda en $0{,}25$: no lo ve.
>
> Simulación exacta de 5 qubits con el núcleo del curso (q0 es el bit de la izquierda). Largo de la barra = |amplitud|; color = fase. El síndrome (s1, s2) mide Z0Z1 y Z1Z2 con los dos auxiliares q3 y q4. La fidelidad compara los 3 qubits de datos con el estado codificado ideal a|000⟩ + b|111⟩. Marca dos X para ver el fallo lógico y un Z para ver el error que este código no detecta.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-lab-1

### Práctica (en la terminal): Codifica un qubit en tres, inyecta errores $X$ y $Z$ y mira cuáles corrige el código (Qiskit, con vectores de estado exactos)

Necesitas la carpeta `cuantica` con su entorno virtual y Qiskit (`pip install qiskit`; ya lo tienes si hiciste el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html)). En vez de medir los auxiliares, la corrección usa compuertas Toffoli (*CCNOT*: invierten un qubit si otros dos valen 1) controladas por el síndrome (el principio de la **medición diferida**, *deferred measurement*: dejar la medición para el final no cambia el resultado): da el mismo resultado y deja calcular con vectores de estado exactos. Crea `repeticion.py`:

```
import numpy as np
from math import pi
from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector, partial_trace, state_fidelity

def codificar():
    qc = QuantumCircuit(3)
    qc.ry(pi / 3, 0)            # el estado del capítulo 2: theta = pi/3 ...
    qc.p(pi / 4, 0)             # ... y phi = pi/4
    qc.cx(0, 1)
    qc.cx(0, 2)                 # a|0> + b|1>  ->  a|000> + b|111>
    return qc

def circuito(errores_x=(), errores_z=()):
    qc = QuantumCircuit(5)      # q0, q1, q2: datos; q3 y q4: síndrome
    qc.compose(codificar(), qubits=[0, 1, 2], inplace=True)
    for q in errores_x:
        qc.x(q)
    for q in errores_z:
        qc.z(q)
    qc.cx(0, 3); qc.cx(1, 3)    # q3 guarda Z0Z1
    qc.cx(1, 4); qc.cx(2, 4)    # q4 guarda Z1Z2
    qc.x(4); qc.ccx(3, 4, 0); qc.x(4)    # 10 -> X en q0
    qc.ccx(3, 4, 1)                      # 11 -> X en q1
    qc.x(3); qc.ccx(3, 4, 2); qc.x(3)    # 01 -> X en q2
    return qc

ideal = Statevector(codificar())
casos = [("sin error", (), ()), ("X en q0", (0,), ()), ("X en q1", (1,), ()), ("X en q2", (2,), ()),
         ("X en q0 y q1", (0, 1), ()), ("Z en q1", (), (1,))]
print("caso            síndrome  fidelidad con el estado codificado")
for nombre, ex, ez in casos:
    estado = Statevector(circuito(ex, ez))
    datos = partial_trace(estado, [3, 4])
    p = estado.probabilities([3, 4])          # índices: q3 + 2*q4
    q3, q4 = int(np.argmax(p)) & 1, int(np.argmax(p)) >> 1
    print(f"{nombre:14s}  {q3}{q4}        {state_fidelity(datos, ideal):.4f}")
```

Ejecútalo:

```
# Windows (PowerShell)
cd $HOME\cuantica
.venv\Scripts\Activate.ps1
python repeticion.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 repeticion.py
```

Qué observar: los síndromes son `10`, `11` y `01` para un $X$ en $q_0$, $q_1$ y $q_2$, y la fidelidad vuelve a $1{,}0000$ en los tres. Con $X$ en dos qubits el síndrome apunta al tercero, el «arreglo» voltea los tres y la fidelidad cae a $0{,}3750$. Con un $Z$ el síndrome es `00` (nadie lo ve) y la fidelidad es $0{,}2500$. Prueba otro estado cambiando `pi / 3` por `0` (el estado $|0\rangle$): ahora el $Z$ no se nota, porque $Z|0\rangle = |0\rangle$; el error de fase solo hace daño cuando hay superposición.

### Práctica (en la terminal): Compara la fórmula $3p^2 - 2p^3$ con una simulación Monte Carlo y con códigos de repetición más largos

Con NumPy (ya instalado) se simulan las inversiones de bit y la votación por mayoría, que es lo que el síndrome decide. Crea `repeticion_mc.py`:

```
import numpy as np
from math import comb

rng = np.random.default_rng(42)
TIROS = 200_000

def exacto(n, p):
    """Probabilidad de que fallen más de la mitad de los n qubits."""
    return sum(comb(n, k) * p**k * (1 - p) ** (n - k) for k in range(n // 2 + 1, n + 1))

print("   n      p    simulado    exacto")
for n in (3, 5, 7):
    for p in (0.01, 0.1, 0.3, 0.5):
        fallos = (rng.random((TIROS, n)) < p).sum(axis=1)
        print(f"{n:4d} {p:6.2f} {np.mean(fallos > n // 2):10.5f} {exacto(n, p):10.5f}")
```

Ejecútalo con el entorno virtual activo:

```
# Windows (PowerShell)
python repeticion_mc.py

# macOS y Linux
python3 repeticion_mc.py
```

Qué observar: con $n = 3$ y $p = 0{,}1$ la simulación da cerca de $0{,}028$ y la fórmula, $0{,}028$. Con $p = 0{,}01$ el error lógico baja a $0{,}0003$ para $n = 3$ y a $0{,}00001$ para $n = 5$: cada par de qubits más multiplica la mejora. Con $p = 0{,}5$ el código no mejora nada (siempre $0{,}5$) y con $p = 0{,}3$ la mejora es pequeña ($0{,}216$ con $n = 3$). Es la forma que tendrá el umbral más adelante: **por debajo de un cierto $p$ agregar redundancia ayuda, y por encima no**.

## El código de Shor de nueve qubits

Peter Shor mostró en 1995 que sí se pueden corregir **los dos** errores a la vez, con una idea de pura composición: **concatenar** (*concatenate*) dos códigos de repetición. Para el error de fase usa el código de repetición en la base $\{|+\rangle, |-\rangle\}$, y para cada qubit de ese código usa otro código de repetición contra bits:

$$
|0_L\rangle = \frac{(|000\rangle + |111\rangle)^{\otimes 3}}{2\sqrt2}, \qquad |1_L\rangle = \frac{(|000\rangle - |111\rangle)^{\otimes 3}}{2\sqrt2}.
$$

Nueve qubits en **tres bloques de tres**. Cada bloque es un código de repetición contra $X$ (dentro de un bloque se comparan los qubits de a pares, $Z_1Z_2$, $Z_2Z_3$, como antes). Un error $Z$ en cualquier qubit de un bloque cambia el signo relativo de **ese bloque**; para verlo se comparan los signos de los bloques de a pares (con productos de seis $X$: $X_1\cdots X_6$ y $X_4\cdots X_9$) y se corrige el bloque que desentona. Un $Y = iXZ$ es las dos cosas a la vez, y los dos síndromes lo localizan. En total son **8 mediciones de síndrome** (6 de paridad $ZZ$ y 2 de signo): 9 qubits menos 1 qubit lógico dejan 8 generadores.

*Diagrama: **El código de Shor: tres bloques de tres.** Cada bloque (azul) codifica un qubit contra inversiones de bit; los tres bloques, comparados entre sí, lo codifican contra inversiones de fase. Los síndromes de $X$ se miden dentro de cada bloque ($Z_1Z_2$, $Z_2Z_3$, etc.); los de $Z$, entre bloques (seis $X$ a la vez). Corrige cualquier error de un solo qubit, sea $X$, $Y$ o $Z$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-diagrama-3))

El código de Shor corrige **cualquier error que afecte a un solo qubit**, aunque no sea un Pauli, porque todo error de un qubit es combinación de $I$, $X$, $Y$ y $Z$ y el síndrome proyecta sobre uno de ellos. Era la prueba de que la corrección cuántica existía (Shor, 1995; Steane lo logró casi a la vez con otro código, 1996, en el apartado siguiente). Su costo, 9 qubits de datos y 8 auxiliares para un único qubit lógico, mostró que sería caro, y por eso se buscaron códigos mejores.

## El formalismo de estabilizadores y el código de Steane

Escribir cada código con sus vectores no escala. Daniel Gottesman (1997, [tesis](https://arxiv.org/abs/quant-ph/9705052)) lo reformuló con un lenguaje más corto: en lugar de decir qué estados forman el código, se dice **qué operadores lo dejan fijo**. Un **estabilizador** (*stabilizer*) $\mathcal{S}$ es un conjunto de productos de Paulis (como $Z_0Z_1$ o $X_1X_2X_3X_4$) que **conmutan entre sí** y no incluyen $-I$. El **código** es el subespacio de los estados que cumplen $g|\psi\rangle = |\psi\rangle$ para todo $g \in \mathcal{S}$. Con $r$ generadores independientes sobre $n$ qubits, se codifican $k = n - r$ qubits lógicos.

Un error $E$ se **detecta** mirando qué generadores anticonmutan con él, y la razón cabe en una línea: si $g|\psi\rangle = |\psi\rangle$ y $gE = -Eg$, entonces $g(E|\psi\rangle) = -E(g|\psi\rangle) = -E|\psi\rangle$, y medir $g$ da $-1$. Cada generador es un bit del síndrome. Ejemplos:

- **Repetición**: $\mathcal{S} = \langle Z_0Z_1,\ Z_1Z_2\rangle$ ($n = 3$, $r = 2$, $k = 1$). El operador lógico $\bar X = X_0X_1X_2$ cambia el estado codificado; $\bar Z = Z_0$ lo mide.
- **Shor**: 8 generadores sobre 9 qubits, $k = 1$.
- **Steane**: 6 generadores sobre 7 qubits, $k = 1$ (abajo).

La **distancia** (*distance*) $d$ de un código es el peso (número de qubits tocados) del operador lógico no trivial más corto. Un código con $d$ detecta hasta $d-1$ errores y corrige hasta $\lfloor (d-1)/2\rfloor$. Se escribe con **tres números**: $[[n, k, d]]$ es un código de $n$ qubits físicos que guarda $k$ lógicos con distancia $d$. La repetición contra inversiones de bit, vista como código cuántico, tiene $d = 1$ (porque $\bar Z = Z_0$ pesa 1: un solo $Z$ lo cambia); el código de Shor es $[[9,1,3]]$.

El **código de Steane** (Andrew Steane, 1996) es $[[7,1,3]]$ y sale del **código de Hamming** clásico de 7 bits (de $[7,4,3]$; los códigos clásicos están en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html)). Con la matriz de paridad del Hamming,

$$
H = \begin{pmatrix}0&0&0&1&1&1&1\\ 0&1&1&0&0&1&1\\ 1&0&1&0&1&0&1\end{pmatrix},
$$

los seis generadores son un $X$ y un $Z$ por cada fila: $X$ en los qubits donde la fila vale 1, y $Z$ en los mismos. (Es un código **CSS**, por Calderbank, Shor y Steane: un código clásico para los bits y otro para las fases.) Lo bonito es el **síndrome**: la columna $j$ de $H$ es el número $j$ escrito en binario, así que **si hay un $X$ en el qubit $j$, los tres generadores $Z$ dan, en orden, los dígitos binarios de $j$**. Con un $X$ en el qubit 5, las filas dan $(1, 0, 1) = 101_2 = 5$: el síndrome *es* la posición del error. Con un $Z$ pasa igual con los generadores $X$.

Dos ventajas prácticas sobre Shor: usa 7 qubits, no 9, y las compuertas lógicas $H$, $S$ y CNOT se aplican **transversalmente** (*transversal*), es decir qubit por qubit (siete $H$ hacen la $H$ lógica), de modo que un error no se propaga dentro del bloque.

| Código | [[n, k, d]] | Qué corrige | Nota |
|---|---|---|---|
| Repetición (3 qubits) | `[[3, 1, 1]]` | un X | no ve Z |
| Shor | `[[9, 1, 3]]` | un error cualquiera | concatenación de dos repeticiones |
| Steane | `[[7, 1, 3]]` | un error cualquiera | sale del código de Hamming |
| De cinco qubits | `[[5, 1, 3]]` | un error cualquiera | el más corto que lo logra |
| Superficie rotado, d = 3 | `[[9, 1, 3]]` | un error cualquiera | local en una rejilla |

## El código de superficie: qubits en una rejilla

Los códigos anteriores piden CNOT entre qubits lejanos, pero un chip real solo habla con sus vecinos. El **código de superficie** (*surface code*; Bravyi y Kitaev, 1998, y Dennis, Kitaev, Landahl y Preskill, 2002; la versión práctica, de Fowler y otros, 2012) es un estabilizador diseñado para una **rejilla bidimensional** con interacciones solo entre vecinos.

La versión **rotada** más pequeña, de **distancia 3**, usa una cuadrícula de $3\times3$ qubits de **datos** (9) y 8 qubits de **medición** (*measure qubits*), 17 en total, que miden los estabilizadores. Cada qubit de medición mide un producto de Paulis sobre sus vecinos de datos: los hay de tipo $Z$ (detectan los $X$) y de tipo $X$ (detectan los $Z$), alternados como un tablero de ajedrez. Cuatro estabilizadores tocan cuatro qubits (los del centro) y cuatro, solo dos (los del borde). Un ciclo de revisión mide los 8 **a la vez**, y se repite sin parar.

Cuando ocurre un error en un qubit de datos, se encienden los dos estabilizadores vecinos que lo detectan (o uno solo, si está en el borde): son los **defectos** (*defects*). El **decodificador** (*decoder*) mira los defectos y adivina la cadena de errores más probable: emparejar los defectos por el camino más corto, el problema del **emparejamiento de peso mínimo** (*minimum-weight perfect matching*). Se aplica la corrección y se **falla** solo si el error original más la corrección forman una cadena que cruza la rejilla de un borde a otro, un **operador lógico**. Esa cadena tiene al menos $d$ qubits, y por eso hacen falta al menos $(d+1)/2$ errores para engañar al decodificador: con $d = 3$, dos errores pueden fallar y uno nunca.

Con distancia $d$ el código usa $d^2$ qubits de datos y $d^2 - 1$ de medición, $2d^2 - 1$ en total: 17 para $d = 3$, 49 para $d = 5$ y 97 para $d = 7$. Las medidas de síndrome también pueden fallar, así que se repiten durante unos $d$ ciclos y se empareja en el espacio y el tiempo.

*Diagrama: **Código de superficie rotado de distancia 3.** Los nueve círculos negros, en una cuadrícula de $3\times3$, son los qubits de datos ($d_0$ a $d_8$, por filas). Los ocho estabilizadores: cuatro de peso 4 y cuatro de peso 2 en los bordes. Los azules, de tipo $Z$ (detectan $X$); los rojos, de tipo $X$ (detectan $Z$). Un $X$ en el qubit del centro, $d_4$, enciende los dos estabilizadores $Z$ del centro. Una cadena de $X$ en una columna, de arriba abajo, no enciende ninguno: es el operador lógico $\bar X$ (peso 3).* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-diagrama-4))

> **Laboratorio interactivo: Código de superficie: pon errores en la rejilla, mira los síndromes encendidos y empareja para corregir**
>
> Haz clic en un qubit de datos para ponerle un error $X$ (o $Z$, con el selector). Los estabilizadores que detectan el error se encienden. «Corregir» busca la corrección de menor peso para esos defectos y la dibuja; el resultado dice si el error más la corrección dejan el estado intacto o forman un operador lógico. Con un error, siempre se corrige; con dos errores colocados en una columna (por ejemplo $d_1$ y $d_4$), el decodificador puede equivocarse y dejar una cadena que cruza.
>
> Los estabilizadores azules son de tipo Z (un producto de Z sobre sus vecinos) y detectan errores X; los rojos son de tipo X y detectan errores Z. Un estabilizador se enciende cuando un número impar de sus qubits tiene el error. El decodificador es una tabla: busca, entre los 512 patrones posibles, el de menor peso con el mismo síndrome (el emparejamiento de peso mínimo, a esta escala). La corrección falla si el error y la corrección juntos forman un operador lógico: una cadena de tres qubits que cruza la rejilla (una columna de X o una fila de Z).
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-lab-2

## Tolerancia a fallas y el teorema del umbral

Falta lo más importante. Los **circuitos de revisión también tienen errores**: las CNOT que miden el síndrome fallan, los auxiliares se equivocan y un error de un qubit se puede **propagar** por una CNOT al otro. Si cada revisión introduce más errores que los que corrige, el código empeora todo. Una computación **tolerante a fallas** (*fault-tolerant*) se diseña para que **un solo fallo no cause más de un error por bloque**: compuertas transversales, auxiliares verificados antes de usarse, y el síndrome repetido varias veces antes de actuar.

El resultado central es el **teorema del umbral** (*threshold theorem*; Aharonov y Ben-Or, 1997, [artículo](https://arxiv.org/abs/quant-ph/9906129); Kitaev, 1997; Knill, Laflamme y Zurek, 1998, [artículo](https://arxiv.org/abs/quant-ph/9702058)): **si la tasa de error por compuerta física es menor que un umbral $p_{th}$, se puede calcular durante tanto tiempo como se quiera con un costo de recursos que crece solo de forma polilogarítmica en el tamaño del cálculo**. Por debajo del umbral, agregar redundancia **reduce** el error lógico; por encima, lo **aumenta**: el código revisa más de lo que arregla.

Con códigos concatenados (un código dentro de otro, $k$ niveles) el error lógico baja doblemente exponencial, $p_L \approx p_{th}\,(p/p_{th})^{2^k}$. Con el código de superficie, que no se concatena sino que crece, baja de forma exponencial en la distancia. Un modelo de juguete, que usa el laboratorio de abajo:

$$
p_L \approx 0{,}03\,\Bigl(\frac{p}{p_{th}}\Bigr)^{(d+1)/2}, \qquad p_{th} = 1\,\%,
$$

con un tope de $0{,}5$ (un qubit lógico no puede ser peor que una moneda). Por debajo del umbral, **cada aumento de la distancia de $d$ a $d+2$ divide el error por $p_{th}/p$**; por encima, lo multiplica. El umbral del código de superficie en los modelos de ruido realistas anda cerca del 1 %; es una de las razones de su popularidad. Con $p = 0{,}1\,\%$ ($p/p_{th} = 0{,}1$), $d = 3$ da $3\cdot10^{-4}$; $d = 5$, $3\cdot10^{-5}$ y $d = 7$, $3\cdot10^{-6}$.

Un experimento de **Google Quantum AI** con su chip **Willow** (105 qubits, diciembre de 2024; [artículo](https://arxiv.org/abs/2408.13687)) mostró un código de superficie por debajo del umbral. Midió memorias de distancia 3, 5 y 7: cada aumento de distancia en dos **dividió el error lógico por $\Lambda = 2{,}14 \pm 0{,}02$**; la memoria de distancia 7 (101 qubits) tuvo un error de $0{,}143\,\% \pm 0{,}003\,\%$ por ciclo de corrección, con un ciclo de $1{,}1\ \mu\mathrm{s}$, y vivió 2,4 veces más que su mejor qubit físico. Un $\Lambda > 1$ es lo que significa «por debajo del umbral». Pero $0{,}143\,\%$ por ciclo está lejos de los $10^{-12}$ que pide un cálculo largo: falta mucho aumento de distancia y de calidad.

*Diagrama: **El umbral, con el modelo de juguete.** Error lógico $p_L$ frente al error físico $p$, en escala logarítmica en los dos ejes, para distancias 3, 5, 7 y 9. Todas las curvas se cruzan en $p = p_{th} = 1\,\%$ (con $p_L = 0{,}03$). A la izquierda (debajo del umbral), más distancia es mejor y cada curva queda por debajo de la anterior; a la derecha, más distancia es peor. La línea diagonal es $p_L = p$: sin código.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-diagrama-5))

> **Laboratorio interactivo: El umbral: mueve la tasa de error física y la distancia del código y mira la tasa de error lógica**
>
> Con el modelo de juguete $p_L \approx 0{,}03\,(p/p_{th})^{(d+1)/2}$ y $p_{th} = 1\,\%$, mueve el error físico $p$ y la distancia $d$. Debajo del umbral, cada $d$ más (de dos en dos) baja el error lógico; encima, lo sube. La lectura da los qubits físicos necesarios ($2d^2 - 1$) y la distancia que haría falta para llegar a $10^{-12}$ con ese $p$. Prueba $p = 0{,}1\,\%$, $0{,}5\,\%$ y $0{,}9\,\%$ y compara cuántos qubits cuesta cada uno.
>
> Modelo de juguete: p_L ≈ 0,03 · (p / p_th)^((d + 1)/2), con p_th = 1 % y un tope de 0,5. Qubits físicos de un código de superficie rotado: 2d² − 1 (d² de datos y d² − 1 de medición). El umbral real del código de superficie anda cerca del 1 %, pero depende del modelo de ruido y del decodificador: los números de aquí enseñan la forma de la curva, no predicen un chip.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html#11-lab-3

## Qubits físicos y qubits lógicos: el costo de proteger

Un **qubit lógico** (*logical qubit*) es la información de un qubit codificada en muchos **qubits físicos** (*physical qubits*). El costo de la protección es lo que separa el hardware de hoy de los algoritmos del [capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html). Con el modelo de juguete y un error físico de $0{,}1\,\%$, para llegar a un error lógico de $10^{-12}$ hace falta $d = 21$: $2\cdot21^2 - 1 = 881$ qubits físicos **por cada qubit lógico**. Con $0{,}5\,\%$ hace falta $d = 69$ y $9\,521$ qubits. La calidad del hardware importa tanto como la cantidad: **mejorar el error por cinco divide el costo por once**.

Las estimaciones para factorizar RSA-2048, el cifrado de clave pública (el [capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html) y [Criptografía](https://aaramirez.github.io/criptografia/12-poscuantica.html)) cuentan casi todo en este costo: unos 20 millones de qubits ruidosos en ocho horas según Gidney y Ekerå (2019, [artículo](https://arxiv.org/abs/1905.09749)) y menos de un millón en menos de una semana según Gidney (2025, [artículo](https://arxiv.org/abs/2505.15917)). La reducción no vino de un hardware mejor sino de mejores algoritmos y códigos.

Hay dos líneas de trabajo para bajar el costo:

- **Códigos mejores.** Los códigos **LDPC cuánticos** (*quantum low-density parity-check*) guardan varios qubits lógicos en un solo bloque. Bravyi y otros (2024, [artículo](https://arxiv.org/abs/2308.07915)) propusieron una familia con umbral de $0{,}8\,\%$ que, con un error de $0{,}1\,\%$, preserva 12 qubits lógicos con 288 físicos; con el código de superficie harían falta cerca de 3000. Piden conexiones más largas que una rejilla.
- **Hardware con conectividad flexible.** Un procesador de átomos neutros de Harvard, QuEra y colaboradores (Bluvstein y otros, [artículo](https://arxiv.org/abs/2312.03982)) operó con hasta 280 qubits físicos, mostró mejoras al subir el código de superficie de distancia 3 a 7 y generó circuitos con 48 qubits lógicos; con un código de detección de errores (de distancia 2), no de corrección completa.

Y falta una pieza, la que explica por qué la compuerta $T$ del [capítulo 3](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html) es la cara. Las compuertas $H$, $S$ y CNOT salen transversales en códigos como el de Steane, pero **ningún código tiene un conjunto universal de compuertas transversales** (el teorema de Eastin y Knill, 2009), y la $T$ no es transversal en el código de superficie: no se puede aplicar qubit por qubit sin propagar errores. Se resuelve con un **estado mágico** (*magic state*), un estado auxiliar como $T|{+}\rangle$ que, consumido con unas pocas compuertas y una medición, aplica una $T$ al qubit lógico. El problema es que ese estado se prepara con error alto, y se purifica con la **destilación de estados mágicos** (*magic state distillation*, Bravyi y Kitaev, 2005): varios estados ruidosos dan uno bueno. En el protocolo de 15 a 1 de Bravyi y Kitaev, quince estados con error $p$ rinden uno con error cercano a $35\,p^3$; para llegar al error que pide un algoritmo largo hacen falta varias rondas, y esas «fábricas» ocupan muchos qubits y mucho tiempo. Por eso **cada $T$ se paga con destilación** y el costo de un algoritmo tolerante a fallas se mide en número de compuertas $T$, mientras que las demás casi no cuestan. Los códigos clásicos con que se compara todo esto, los de Hamming y los de verificación de paridad, están en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

## La idea clave

Medir el síndrome, no el estado: se aprende **qué error hubo** (una paridad entre qubits) sin aprender **qué se calculaba**. Con ese truco el código de repetición, el de Shor, el de Steane y el de superficie protegen un qubit lógico con muchos físicos, y el teorema del umbral dice que, **por debajo de un error físico crítico** (cerca del 1 % para el código de superficie), agregar redundancia baja el error lógico tanto como se quiera. Google ya lo vio con $\Lambda = 2{,}14$. El precio es enorme: cientos o miles de qubits físicos por cada qubit lógico, y de ahí vienen los millones de qubits de un Shor contra RSA-2048.

## Pruébate

### Pruébate

- **¿Por qué no se puede proteger un qubit copiándolo tres veces y votando?**
  Respuesta: Por tres razones: no se puede clonar un estado desconocido, leer las copias para votar colapsa la superposición, y los errores de un qubit son continuos, no un simple volteo de bit. Se codifica con entrelazamiento ($a|000\rangle + b|111\rangle$), se miden paridades y la medición digitaliza el error en $X$, $Y$ o $Z$.
- **En el código de repetición de tres qubits, ¿qué síndrome da un $X$ en $q_2$ y por qué el síndrome no revela las amplitudes $a$ y $b$?**
  Respuesta: Da $(s_1, s_2) = (0, 1)$: $q_0 = q_1$ pero $q_1 \ne q_2$. Es el mismo en las dos ramas $|000\rangle$ y $|111\rangle$ de la superposición, así que medirlo no distingue una de otra ni destruye la interferencia.
- **Con $p = 0{,}1$, ¿cuánto vale el error lógico del código de repetición de tres qubits? ¿Y con $p = 0{,}5$?**
  Respuesta: $3p^2 - 2p^3 = 0{,}03 - 0{,}002 = 0{,}028$ con $p = 0{,}1$, y exactamente $0{,}5$ con $p = 0{,}5$ (ahí el código no mejora nada).
- **¿Qué síndrome da un $X$ en el qubit 6 del código de Steane?**
  Respuesta: El número 6 en binario, $110$: las filas 1 y 2 de $H$ valen 1 en la columna 6, y la fila 3 vale 0. Los generadores $Z$ dan $(1, 1, 0)$.
- **Un código tiene distancia 5. ¿Cuántos errores de un qubit corrige y cuántos detecta?**
  Respuesta: Corrige $\lfloor (5-1)/2\rfloor = 2$ y detecta hasta 4.
- **Con el modelo de juguete y $p = 0{,}5\,\%$, ¿cuánto vale el error lógico para $d = 3$, $5$ y $7$? ¿Y cuántos qubits físicos cuesta $d = 7$?**
  Respuesta: $0{,}03 \cdot 0{,}5^{2} = 0{,}0075$, $0{,}03 \cdot 0{,}5^{3} = 0{,}00375$ y $0{,}03 \cdot 0{,}5^{4} = 0{,}001875$; $d = 7$ cuesta $2\cdot49 - 1 = 97$ qubits.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace el decodificador de emparejamiento de peso mínimo para decidir, en una fracción de microsegundo, qué cadena de errores es la más probable?
   Pista: busca «minimum weight perfect matching decoder surface code PyMatching».
2. ¿Qué es el código de cinco qubits $[[5,1,3]]$ y por qué es el más corto que corrige un error cualquiera?
   Pista: busca «five-qubit code Laflamme perfect code quantum Hamming bound».
3. ¿Cómo se implementa la cirugía de redes (*lattice surgery*) para hacer una CNOT lógica entre dos parches de código de superficie?
   Pista: busca «lattice surgery logical CNOT surface code Horsman».
4. ¿Cómo se decodifican los códigos LDPC cuánticos (por ejemplo con propagación de creencias) y por qué es más difícil que emparejar defectos en el código de superficie?
   Pista: busca «qLDPC decoder belief propagation bivariate bicycle».
5. ¿Qué son los códigos de gato y otros códigos bosónicos, que protegen un qubit en un solo oscilador en lugar de en muchos qubits?
   Pista: busca «bosonic codes cat code GKP code superconducting».

## Para saber más

### Para saber más

- [Quantum error correction below the surface code threshold](https://arxiv.org/abs/2408.13687) · Google Quantum AI, 2024, el chip Willow
- [Stabilizer Codes and Quantum Error Correction](https://arxiv.org/abs/quant-ph/9705052) · Gottesman, 1997, la tesis que introdujo el formalismo
- [Surface codes: Towards practical large-scale quantum computation](https://arxiv.org/abs/1208.0928) · Fowler, Mariantoni, Martinis y Cleland, 2012
- [Topological quantum memory](https://arxiv.org/abs/quant-ph/0110143) · Dennis, Kitaev, Landahl y Preskill, 2002
- [Resilient Quantum Computation: Error Models and Thresholds](https://arxiv.org/abs/quant-ph/9702058) · Knill, Laflamme y Zurek, 1998, el teorema del umbral
- [Reliable Quantum Computers](https://arxiv.org/abs/quant-ph/9705031) · Preskill, 1997, una introducción a la corrección de errores y la tolerancia a fallas
