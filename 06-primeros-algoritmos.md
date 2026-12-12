---
titulo: "Oráculos y primeros algoritmos: Deutsch-Jozsa, Bernstein-Vazirani y Simon"
curso: "Computación cuántica"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Oráculos y primeros algoritmos: Deutsch-Jozsa, Bernstein-Vazirani y Simon

*Los primeros algoritmos cuánticos que ganan a cualquier algoritmo clásico viven en un mundo de juguete: una caja negra que solo se puede consultar y un problema que se mide por cuántas veces se le pregunta. Este capítulo arma ese modelo, descubre el truco del retroceso de fase que convierte una respuesta en un signo y recorre cuatro algoritmos con una misma estructura (Hadamard, oráculo, Hadamard): Deutsch, Deutsch-Jozsa, Bernstein-Vazirani y Simon, el primero con ventaja exponencial y la semilla de Shor. Cierra con la clase de complejidad BQP y con lo que estos resultados prueban y lo que no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: el simulador ya tiene qubits, compuertas, la compuerta NO controlada (CNOT, del inglés controlled NOT) y medición. Este capítulo le agrega el oráculo (una caja negra que se enchufa al circuito) y dos laboratorios de seis y cuatro qubits donde se ve la interferencia deshacer las respuestas equivocadas.*

## El modelo de consulta y el oráculo cuántico

Hay una forma de comparar algoritmos que no depende del lenguaje, del computador ni de la habilidad de quien programa: contar cuántas veces hay que **preguntarle** a una caja negra. Una función $f$ que no puedes abrir, solo evaluar. Es el **modelo de consulta** (*query model*) y la caja es un **oráculo** (*oracle*). Se usa porque, a diferencia de lo que pasa con los algoritmos reales, aquí se pueden **demostrar** cotas inferiores: «cualquier algoritmo necesita al menos tantas preguntas».

> **Imagínalo así.** Es como una ventanilla de atención con un empleado que sabe una regla que tú desconoces: tú le dices un número y te devuelve la respuesta, y cada pregunta te cuesta una fila. No puedes ver la regla; solo puedes preguntar. Un algoritmo bueno es el que descubre lo que necesita saber con menos preguntas. La sorpresa cuántica es que puedes preguntar a la ventanilla varios números a la vez, en superposición, aunque la respuesta solo se lee de a un resultado por vez, y de ahí sale la ventaja.

Sea $f : \{0,1\}^n \to \{0,1\}$ (a veces con salida de varios bits). Un oráculo clásico recibe $x$ y devuelve $f(x)$. Para usarlo en un circuito cuántico hay que hacerlo reversible, como en el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html): el **oráculo cuántico** $U_f$ actúa sobre un registro de entrada de $n$ qubits y un qubit de salida,

$$
U_f\,|x\rangle|y\rangle = |x\rangle\,|y \oplus f(x)\rangle.
$$

Es una permutación de los estados base, así que es unitaria; y se deshace aplicándola de nuevo, porque $y \oplus f(x) \oplus f(x) = y$. Si $f$ se calcula con un circuito clásico de $s$ compuertas, $U_f$ se arma con $O(s)$ compuertas de Toffoli y CNOT. La **complejidad de consulta** (*query complexity*) de un algoritmo es el número de veces que usa $U_f$; lo que pase entre consulta y consulta es gratis.

Con una entrada en superposición, el oráculo hace algo que ninguno clásico puede: $U_f\bigl(\sum_x c_x |x\rangle|0\rangle\bigr) = \sum_x c_x |x\rangle|f(x)\rangle$, una evaluación de todos los $x$ a la vez, de golpe, en una sola consulta. Pero ese estado no se puede leer: al medir sale un solo par $(x, f(x))$. Esa es la «paralelización mágica» que el [capítulo 1](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html) dijo que no existe. Lo que sí hay es interferencia: lo que sigue es cómo usarla.

*Diagrama: **El modelo de consulta.** A la izquierda, la consulta clásica: entra $x$, sale $f(x)$. A la derecha, el oráculo cuántico $U_f$: entran $n$ qubits $|x\rangle$ y uno $|y\rangle$; sale $|x\rangle$ intacto y $|y \oplus f(x)\rangle$. Abajo, cuántas consultas necesita cada problema del capítulo, clásico frente a cuántico.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-1))

Una advertencia de honestidad: la ventaja de **consultas** no es una ventaja de **tiempo**. En un problema real la función casi siempre se puede abrir (es un programa que tienes), y entonces ya no es una caja negra. Los algoritmos de este capítulo son el laboratorio donde se entendió **por qué** puede ayudar la mecánica cuántica; la ventaja medible llega con Shor ([capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html)), que usa el mismo molde.

## El retroceso de fase (*phase kickback*)

Hay un truco que convierte el bit que escribe el oráculo en un signo. Pon el qubit de salida en $|-\rangle = (|0\rangle - |1\rangle)/\sqrt{2}$. Entonces

$$
U_f\,|x\rangle|-\rangle = |x\rangle\,\frac{|f(x)\rangle - |1 \oplus f(x)\rangle}{\sqrt{2}} = (-1)^{f(x)}\,|x\rangle|-\rangle.
$$

Para ver la última igualdad, mira los dos casos. Si $f(x) = 0$, queda $(|0\rangle - |1\rangle)/\sqrt{2} = |-\rangle$. Si $f(x) = 1$, queda $(|1\rangle - |0\rangle)/\sqrt{2} = -|-\rangle$. El qubit de salida **no cambia** (es un autovector del oráculo) y lo que hace es devolverle al registro de entrada un factor $(-1)^{f(x)}$ delante de $|x\rangle$: la fase **retrocede** (*kicks back*) hacia el control. Es un **oráculo de fase**: en vez de escribir $f(x)$ en un qubit, lo escribe como un signo en la amplitud de $|x\rangle$.

> **Imagínalo así.** Es como una propina que no se paga en monedas sino en un sello: el empleado de la ventanilla, en vez de anotar tu resultado en un cuaderno aparte, lo estampa en tu pasaje con tinta que no cambia nada de lo que dice, pero que se nota al compararlo. Medir el pasaje no revela el sello; hay que combinarlo con otros pasajes para que aparezca.

El caso más simple es el propio CNOT. Con $f(x) = x$, $U_f$ es un CNOT del registro hacia el qubit de salida, y el resultado es $\mathrm{CNOT}\,|x\rangle|-\rangle = (-1)^x|x\rangle|-\rangle = Z|x\rangle\,|-\rangle$: **un CNOT con el objetivo en $|-\rangle$ actúa como una $Z$ sobre el control**. Es la identidad $(H \otimes H)\,\mathrm{CNOT}_{0 \to 1}\,(H \otimes H) = \mathrm{CNOT}_{1 \to 0}$ del capítulo 4 vista desde otro lado: en la base $|\pm\rangle$ los papeles de control y objetivo se intercambian.

*Diagrama: **El retroceso de fase.** Con el qubit de salida en $|-\rangle$, el oráculo no toca ese qubit y le pone a cada $|x\rangle$ el signo $(-1)^{f(x)}$. Abajo, las amplitudes de las cuatro entradas de un registro de dos qubits antes y después del oráculo para una $f$ que vale 1 solo en $x = 10$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-2))

Esta idea es más general de lo que parece. Si el qubit objetivo está en un autovector de una unitaria $V$ con autovalor $e^{i\lambda}$, la compuerta controlada $C(V)$ le deja el objetivo igual y le pone al control el factor $e^{i\lambda}$ cuando vale 1. Eso es la **estimación de fase** ([capítulo 8](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html)). Y el oráculo de fase $|x\rangle \mapsto (-1)^{f(x)}|x\rangle$ es el que usa Grover ([capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html)).

## Deutsch: una consulta en lugar de dos

El problema más pequeño. Una función $f : \{0,1\} \to \{0,1\}$ tiene cuatro formas posibles: dos **constantes** ($f(0) = f(1)$: siempre 0, o siempre 1) y dos **balanceadas** ($f(0) \ne f(1)$: la identidad o la negación). ¿Cuál es? Aquí la pregunta no es el valor de $f$, sino **si $f(0) = f(1)$**. Un algoritmo clásico debe consultar $f(0)$ y $f(1)$: dos consultas. David Deutsch mostró en 1985 que una máquina cuántica podía decidirlo con una; la versión determinista que ves aquí, con el truco del retroceso de fase, es de Cleve, Ekert, Macchiavello y Mosca (1998).

El circuito: $|0\rangle|1\rangle$, una $H$ en cada qubit, el oráculo, una $H$ en el primer qubit y una medición. Seguimos los estados:

1. $|0\rangle|1\rangle \xrightarrow{H \otimes H} |+\rangle|-\rangle$.
2. Después del oráculo (retroceso de fase): $\dfrac{(-1)^{f(0)}|0\rangle + (-1)^{f(1)}|1\rangle}{\sqrt{2}}\,|-\rangle = (-1)^{f(0)}\,\dfrac{|0\rangle + (-1)^{f(0) \oplus f(1)}|1\rangle}{\sqrt{2}}\,|-\rangle$.
3. Si $f(0) \oplus f(1) = 0$, el primer qubit está en $|+\rangle$; si vale 1, en $|-\rangle$. Una $H$ lo lleva a $|0\rangle$ o a $|1\rangle$: queda $(-1)^{f(0)}\,|f(0) \oplus f(1)\rangle\,|-\rangle$.

Se mide el primer qubit: **0 si $f$ es constante, 1 si es balanceada**, con probabilidad 1, con **una** consulta. Fíjate en lo que pasó: el circuito **no aprendió ni $f(0)$ ni $f(1)$** (serían dos bits, y con una consulta un qubit solo da uno), sino su **paridad** $f(0) \oplus f(1)$, que es justo lo que se pedía. La ventaja es sobre una propiedad global de la función, no sobre sus valores.

## Deutsch-Jozsa: constante o balanceada

Deutsch y Richard Jozsa extendieron la idea en 1992 a $n$ bits. Se tiene $f : \{0,1\}^n \to \{0,1\}$ con la **promesa** (*promise*) de que es **constante** (el mismo valor en las $2^n$ entradas) o **balanceada** (vale 0 en exactamente la mitad de las entradas y 1 en la otra mitad). Hay que decir cuál. Un algoritmo clásico determinista, en el peor caso, tiene que mirar $2^{n-1} + 1$ entradas: si las primeras $2^{n-1}$ dan lo mismo, aún puede ser cualquiera de las dos. Con $n = 3$ son $2^2 + 1 = 5$ de las 8 entradas. El circuito cuántico usa **una**.

El circuito es el de Deutsch con $n$ qubits de entrada y uno auxiliar: $|0\rangle^{\otimes n}|1\rangle$, $H$ en todos, el oráculo, $H$ en las $n$ entradas y medir las $n$ entradas.

**Por qué funciona.** Después de las primeras $H$ el estado es $\dfrac{1}{\sqrt{2^n}} \sum_x |x\rangle\,|-\rangle$, una superposición uniforme de todas las entradas. Después del oráculo, por retroceso de fase:

$$
\frac{1}{\sqrt{2^n}} \sum_{x} (-1)^{f(x)}\,|x\rangle\,|-\rangle.
$$

Hace falta lo que le hace $H^{\otimes n}$ a un estado base. Como $H|x_i\rangle = \frac{1}{\sqrt{2}} \sum_{z_i} (-1)^{x_i z_i}|z_i\rangle$ y el producto tensorial multiplica los factores,

$$
H^{\otimes n}|x\rangle = \frac{1}{\sqrt{2^n}} \sum_{z} (-1)^{x \cdot z}\,|z\rangle, \qquad x \cdot z = x_0 z_0 \oplus \cdots \oplus x_{n-1} z_{n-1}.
$$

Aplicándola al estado de arriba, la amplitud del estado $|z\rangle$ en el registro de entrada es

$$
\frac{1}{2^n} \sum_{x} (-1)^{f(x) + x \cdot z}.
$$

Para $z = 0 \ldots 0$ (todos ceros) el exponente se reduce a $f(x)$, y la amplitud es $\frac{1}{2^n}\sum_x (-1)^{f(x)}$. Hay dos casos:

- Si $f$ es **constante**, todos los términos valen igual, $(-1)^{f(x)} = \pm 1$, y la amplitud es $\pm 1$: **se mide $0 \ldots 0$ con probabilidad 1**.
- Si $f$ es **balanceada**, la mitad de los términos vale $+1$ y la otra mitad $-1$, y se cancelan: la amplitud es 0, y **nunca se mide $0 \ldots 0$**. Algo distinto de todos ceros sale con probabilidad 1. $\blacksquare$

Es interferencia pura: en el caso balanceado, las amplitudes de $|0\ldots0\rangle$ llegan por $2^n$ caminos que se anulan; en el constante, se suman. Ninguna consulta «sabe» nada de $f$ por separado.

*Diagrama: **Deutsch-Jozsa con $n = 3$ entradas y un auxiliar.** Los estados $|\psi_0\rangle$ a $|\psi_3\rangle$ son los de la demostración: la superposición uniforme, la misma con el signo $(-1)^{f(x)}$ y el resultado final. A la derecha, la regla de lectura: se mide $000$ si $f$ es constante y cualquier otra cadena si es balanceada.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-3))

> **Laboratorio interactivo: Deutsch-Jozsa: elige la función del oráculo y mira cómo la interferencia deja la respuesta en las tres líneas de entrada**
>
> Elige un oráculo (o cambia a mano los valores de la tabla de $f$ pulsando cada entrada) y avanza con «Paso» por el circuito de cuatro qubits: $X$ en el auxiliar, $H$ en todos, el oráculo (los estados con $f(x) = 1$ pasan de fase 0°, rojo, a 180°, cian), $H$ en las entradas y la medición con 1000 tiros y semilla 42. Con una función constante se mide siempre $000$; con una balanceada, nunca. Prueba la «balanceada difícil», con ceros en las primeras cuatro entradas, que obliga al algoritmo clásico a 5 consultas, y la «fuera de la promesa» (3 unos), donde $|000\rangle$ aparece con probabilidad $0{,}0625$ y la respuesta ya no es concluyente.
>
> Se miden al final del circuito.
>
> El oráculo U_f lleva |x⟩|y⟩ a |x⟩|y ⊕ f(x)⟩. Con el auxiliar en |−⟩ solo cambia la fase de |x⟩ por (−1)^f(x): mira cómo los estados con f(x) = 1 pasan de rojo (fase 0°) a cian (180°) en el paso 3. Si f es constante, la última capa de H devuelve todo a |000⟩; si es balanceada, la amplitud de |000⟩ se cancela. Un algoritmo clásico determinista consulta x = 000, 001, … hasta ver dos valores distintos, o 5 veces seguidas el mismo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-lab-1

Dos precisiones para no exagerar. Primero, la ventaja es exponencial solo frente al algoritmo **determinista**. Un algoritmo clásico **aleatorizado** que consulta $k$ entradas al azar y dice «constante» si todas dieron igual se equivoca, en el caso balanceado, con probabilidad menor que $2^{1-k}$: con 10 consultas el error es menor que 0,2 %, y con 20, menor que dos en un millón. Para cualquier uso razonable, el aleatorizado decide con muy pocas consultas, sin importar $n$. Segundo, la promesa es artificial. Deutsch-Jozsa es el primer ejemplo de una **separación de oráculo** (*oracle separation*) y de la estructura que repite todo el capítulo, más que un algoritmo útil.

### Práctica (en la terminal): Corre Deutsch-Jozsa en Qiskit con cuatro oráculos distintos

Vas a escribir `deutsch_jozsa.py` en la carpeta `cuantica`, con el entorno virtual del capítulo 4 activo (Qiskit y `qiskit-aer` ya instalados). El programa arma el circuito de la figura con $n = 3$ y prueba dos funciones constantes y dos balanceadas:

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
notepad deutsch_jozsa.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
nano deutsch_jozsa.py
```

```
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

N = 3                                   # qubits de entrada; q3 es el auxiliar

def circuito(oraculo):
    qc = QuantumCircuit(N + 1, N)
    qc.x(N)                             # el auxiliar empieza en |1>
    qc.h(range(N + 1))                  # Hadamard en todos
    oraculo(qc)                         # una sola consulta
    qc.h(range(N))                      # Hadamard en la entrada
    qc.measure(range(N), range(N))
    return qc

oraculos = {
    "constante, f = 0":            lambda qc: None,
    "constante, f = 1":            lambda qc: qc.x(N),
    "balanceada, f = x0":          lambda qc: qc.cx(0, N),
    "balanceada, f = x0 + x1 + x2": lambda qc: [qc.cx(i, N) for i in range(N)],
}

sim = AerSimulator(seed_simulator=42)
for nombre, oraculo in oraculos.items():
    conteos = sim.run(transpile(circuito(oraculo), sim), shots=1000).result().get_counts()
    print(f"{nombre:30s} -> {conteos}")
```

```
python deutsch_jozsa.py
```

**Qué observar:** los dos oráculos constantes dan `{'000': 1000}`: las mil veces. Los dos balanceados dan una sola cadena, nunca `000`: `{'001': 1000}` para $f = x_0$ y `{'111': 1000}` para la paridad. Y ahí está el orden de bits del capítulo 4: Qiskit escribe `'001'` donde el curso escribe $|100\rangle$ (la única entrada con un 1 es $q_0$, que Qiskit pone a la derecha). Qué cadena sale es irrelevante: lo que importa es que **no** sea todo ceros. Agrega un oráculo «fuera de la promesa», por ejemplo `lambda qc: qc.ccx(0, 1, N)` (vale 1 solo en `110` y `111`, 2 de 8), y mira que ya no sale una sola cadena.

## Bernstein-Vazirani: leer una cadena oculta de una vez

Ethan Bernstein y Umesh Vazirani (1993) encontraron una tarea más concreta para el mismo circuito. Hay una cadena oculta $s \in \{0,1\}^n$ y el oráculo calcula $f(x) = s \cdot x = s_0 x_0 \oplus \cdots \oplus s_{n-1} x_{n-1}$, el producto interno módulo 2 de $s$ con la entrada. Hay que **hallar $s$**. Clásicamente, cada consulta da **un** bit y $s$ tiene $n$, así que hacen falta $n$ consultas: la entrada $e_i$ (todos ceros menos un 1 en la posición $i$) devuelve $s_i$. Ningún algoritmo, tampoco uno aleatorizado, baja de unos $n$.

El mismo circuito de Deutsch-Jozsa lo resuelve con **una**. Después del oráculo, el registro de entrada está en $\frac{1}{\sqrt{2^n}}\sum_x (-1)^{s \cdot x}|x\rangle$, y esa es justo la fórmula de $H^{\otimes n}|s\rangle$. Aplicar $H^{\otimes n}$ otra vez deshace la primera, porque $H^2 = I$, y deja $|s\rangle$. **Medir las $n$ entradas da $s$.** (La amplitud $\frac{1}{2^n}\sum_x (-1)^{s \cdot x + x \cdot z}$ del caso general vale 1 si $z = s$ y 0 en otro caso.)

Con el $s = 101$ del curso, el oráculo $x \mapsto s \cdot x$ se arma con un CNOT desde cada qubit de entrada donde $s_i = 1$ hacia el auxiliar: de $q_0$ y de $q_2$. Como cada paso es un CNOT y el CNOT con el objetivo en $|-\rangle$ es una $Z$ en el control, el circuito entero cabe en cuatro columnas.

*Diagrama: **Bernstein-Vazirani con $s = 101$.** El oráculo son dos CNOT, de $q_0$ y de $q_2$ al auxiliar. Entre los dos bloques de $H$ ocurre $H^{\otimes 3}|101\rangle \to |101\rangle$: la cadena aparece escrita en las tres líneas de entrada. Una consulta lee 3 bits; un algoritmo clásico necesita tres.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-4))

La estructura de los dos algoritmos es **Hadamard, oráculo, Hadamard**: la primera capa de $H$ reparte la amplitud entre todas las entradas, el oráculo escribe el valor de la función en las **fases**, y la segunda capa de $H$ convierte las fases en probabilidades de medir. Cuando la propiedad que se busca está en la estructura de las fases (aquí, que las fases son una función lineal módulo 2), una sola consulta alcanza. (En el mismo artículo, Bernstein y Vazirani agregaron una versión recursiva, el muestreo recursivo de Fourier, con una separación superpolinomial entre consultas cuánticas y clásicas aleatorizadas.)

### Práctica (en la terminal): Lee una cadena oculta con una sola consulta en Qiskit

Escribe `bernstein_vazirani.py` en la misma carpeta. Para cada cadena oculta $s$, el oráculo son tantos CNOT hacia el auxiliar como unos tenga $s$:

```
# Windows (PowerShell)
notepad bernstein_vazirani.py

# macOS y Linux
nano bernstein_vazirani.py
```

```
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

def bv(s):
    n = len(s)
    qc = QuantumCircuit(n + 1, n)
    qc.x(n)
    qc.h(range(n + 1))
    for i, bit in enumerate(s):          # el oráculo f(x) = s . x: un CNOT por cada 1 de s
        if bit == "1":
            qc.cx(i, n)
    qc.h(range(n))
    qc.measure(range(n), range(n))
    return qc

sim = AerSimulator(seed_simulator=42)
for s in ("101", "110"):
    conteos = sim.run(transpile(bv(s), sim), shots=1000).result().get_counts()
    clave = next(iter(conteos))
    print(f"s = {s}: Qiskit imprime {conteos}; en el orden del curso, {clave[::-1]}")
```

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
python bernstein_vazirani.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 bernstein_vazirani.py
```

**Qué observar:** con $s = 101$ Qiskit imprime `{'101': 1000}`: las mil veces la cadena oculta, con una sola consulta por corrida. Con $s = 110$ imprime `{'011': 1000}`, que en el orden del curso (dándola vuelta) es `110`. El primer caso engaña: `101` se lee igual de los dos lados, y por eso conviene probar siempre una cadena que no sea simétrica. Prueba con una cadena de 6 bits, como `"100110"`: el circuito sigue usando una sola consulta, y un algoritmo clásico habría necesitado seis.

## Simon: la primera ventaja exponencial y la semilla de Shor

Daniel Simon (1994) dio el primer problema en el que un computador cuántico necesita **exponencialmente menos consultas que cualquier algoritmo clásico, incluso aleatorizado**. Se tiene $f : \{0,1\}^n \to \{0,1\}^n$ con la promesa de que existe una cadena oculta $s \neq 0$ tal que

$$
f(x) = f(x') \iff x' = x \quad \text{o} \quad x' = x \oplus s.
$$

Es decir, $f$ es **dos a uno** y las dos entradas que comparten salida difieren siempre en la misma cadena $s$. Hay que hallar $s$. Clásicamente hay que encontrar **una colisión** (dos entradas con la misma salida), y con $q$ consultas hay unos $q^2/2$ pares que revisar, cada uno con probabilidad cerca de $2^{-n}$ de chocar: hacen falta del orden de $2^{n/2}$ consultas (es la misma cuenta de la paradoja del cumpleaños). Con $n = 3$ no se nota; con $n = 100$, sí.

**El circuito.** Ahora hay un registro de entrada de $n$ qubits y un registro de salida de $n$ qubits. Se aplica $H^{\otimes n}$ a la entrada, el oráculo $U_f$ (que escribe $f(x)$ en el registro de salida) y $H^{\otimes n}$ a la entrada otra vez, y se miden las $n$ líneas de entrada.

**Por qué funciona.** Después de la primera $H^{\otimes n}$ y del oráculo, el estado es $\frac{1}{\sqrt{2^n}}\sum_x |x\rangle|f(x)\rangle$. Mide (para razonar; no hace falta hacerlo) el registro de salida: sale un valor $f(x_0)$ y el de entrada colapsa a las dos entradas que lo producen, $\frac{1}{\sqrt{2}}\bigl(|x_0\rangle + |x_0 \oplus s\rangle\bigr)$. Aplica $H^{\otimes n}$ con la fórmula de antes: la amplitud de $|z\rangle$ es

$$
\frac{1}{\sqrt{2}\,\sqrt{2^n}}\Bigl[(-1)^{x_0 \cdot z} + (-1)^{(x_0 \oplus s) \cdot z}\Bigr] = \frac{(-1)^{x_0 \cdot z}}{\sqrt{2^{n+1}}}\Bigl[1 + (-1)^{s \cdot z}\Bigr].
$$

El corchete vale 2 si $s \cdot z = 0$ (módulo 2) y 0 si $s \cdot z = 1$. Por tanto, **cada corrida devuelve un $z$ uniformemente al azar entre los $2^{n-1}$ valores con $s \cdot z = 0$**, y nunca uno con $s \cdot z = 1$. (Si no se mide la salida, el resultado de la entrada es el mismo, porque el estado es una mezcla de los dos casos.)

Cada $z$ medido es una ecuación lineal sobre las incógnitas $s_0, \ldots, s_{n-1}$ en aritmética módulo 2: $z_0 s_0 \oplus \cdots \oplus z_{n-1}s_{n-1} = 0$. Con $n - 1$ ecuaciones independientes queda una sola solución distinta de cero. Cada nueva corrida da una ecuación independiente de las anteriores con probabilidad de al menos $1/2$, así que con $n - 1 + k$ corridas la probabilidad de no haber reunido $n - 1$ independientes es a lo sumo $2^{-k}$. El sistema se resuelve con eliminación de Gauss en $\mathbb{Z}_2$, un cálculo clásico en tiempo $O(n^3)$. En total: **$O(n)$ consultas** frente a $\Omega(2^{n/2})$ clásicas.

Con el ejemplo del curso, $n = 3$ y $s = 110$: los $z$ con $z \cdot s = 0$ son $000$, $001$, $110$ y $111$ (cuatro de los ocho, cada uno con probabilidad $1/4$). Si en una corrida mides $110$, la ecuación es $s_0 \oplus s_1 = 0$, es decir $s_0 = s_1$; si después sale $111$, la ecuación $s_0 \oplus s_1 \oplus s_2 = 0$ da $s_2 = 0$. Quedan $s = 110$ y nada más. El $000$ es trivial ($0 = 0$); el $001$ da $s_2 = 0$, que junto con $s_0 = s_1$ también aísla $s = 110$.

*Diagrama: **El circuito de Simon con $n = 3$ y $s = 110$.** $H^{\otimes 3}$ en la entrada, el oráculo de seis qubits, $H^{\otimes 3}$ y medir las tres líneas de entrada. A la derecha, los cuatro resultados posibles ($z \cdot s = 0$) y las ecuaciones que dan; dos ecuaciones independientes aíslan $s$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-5))

> **Laboratorio interactivo: Simon: corre el circuito varias veces y resuelve tú el sistema de ecuaciones que revela la cadena oculta**
>
> El oráculo A tiene la cadena oculta $s = 110$ (los demás, otras). Pulsa «Correr el circuito una vez» varias veces: la tabla anota cada $z$ medido y la ecuación $z \cdot s = 0$ que da, y la lista de candidatos para $s$ se encoge a medida que las ecuaciones los eliminan. Cuando quede un solo candidato, elige tu respuesta y compruébala. «1000 corridas» muestra que solo salen cuatro valores de $z$, unas 250 veces cada uno. «Revelar» muestra la tabla de $f$, donde cada salida aparece dos veces y las dos entradas difieren en $s$; el algoritmo cuántico no la lee.
>
> Pulsa «1000 corridas».
>
> Oculta. El algoritmo cuántico no la lee: solo consulta el oráculo.
>
> Cada corrida mide tres bits z = z0 z1 z2 que cumplen z · s = z0 s0 ⊕ z1 s1 ⊕ z2 s2 = 0 (módulo 2). Cada z de ese tipo sale con la misma probabilidad (1/4 con n = 3). Cada corrida da una ecuación lineal sobre las incógnitas s0, s1, s2; con n − 1 = 2 ecuaciones independientes solo queda un s distinto de cero. Elige al azar un oráculo: la lista de candidatos se encoge sola, pero tú decides cuándo responder.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-lab-2

Simon fue la **semilla de Shor**. Peter Shor vio que el problema de Simon es un caso particular de hallar el **período** de una función: aquí $f(x \oplus s) = f(x)$ en el grupo $\mathbb{Z}_2^n$. Cambiando el grupo de $\mathbb{Z}_2^n$ a los enteros módulo $N$ y la capa de $H$ por la transformada cuántica de Fourier ([capítulo 8](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html)), el mismo molde encuentra el período de $a^x \bmod N$, y de ahí los factores de $N$ ([capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html)). El artículo de Shor de 1994 cita explícitamente a Simon.

## BQP y su relación con P, NP y PSPACE

Hasta aquí se contaron consultas. Para hablar de problemas reales hace falta la clase de complejidad que dice **qué se resuelve con un computador cuántico en tiempo razonable**. La clase **BQP** (*Bounded-error Quantum Polynomial time*, tiempo polinomial cuántico con error acotado) son los problemas de decisión que un circuito cuántico de tamaño polinomial (generado por un algoritmo clásico eficiente) resuelve acertando con probabilidad al menos $2/3$ en cada entrada. El $2/3$ no importa: repitiendo y tomando mayoría, cualquier constante mayor que $1/2$ se lleva a un error tan chico como se quiera. Es el equivalente cuántico de **BPP** (*Bounded-error Probabilistic Polynomial time*, la clase de los problemas que resuelve en tiempo polinomial un computador clásico con aleatoriedad, con el mismo error). Entre BPP y la memoria polinomial hay otra clase, **PP** (*Probabilistic Polynomial time*): los problemas donde basta acertar con probabilidad mayor que $1/2$, aunque el margen sea diminuto. La complejidad clásica está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html): allá están **P** (*polynomial time*) y **NP** (*nondeterministic polynomial time*), y **PSPACE** (*polynomial space*), la clase que se resuelve con memoria polinomial ([capítulo 13](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html)).

Lo que se sabe cabe en una cadena de contenciones:

$$
\mathsf{P} \subseteq \mathsf{BPP} \subseteq \mathsf{BQP} \subseteq \mathsf{PP} \subseteq \mathsf{PSPACE}.
$$

- **$\mathsf{BPP} \subseteq \mathsf{BQP}$**: un computador cuántico puede hacer lo que hace uno clásico con monedas (una $H$ y medir es una moneda justa).
- **$\mathsf{BQP} \subseteq \mathsf{PSPACE}$**: se simula un circuito sin guardar el vector de estado completo. La amplitud de un resultado es la suma sobre todos los «caminos» (secuencias de estados base entre compuerta y compuerta) del producto de las entradas de las matrices, **la suma de caminos de Feynman**. Hay $2^{\text{poly}}$ caminos, pero se pueden recorrer de a uno, reutilizando la memoria, y cada uno cuesta un espacio polinomial. Cuesta tiempo exponencial, pero poca memoria. (La inclusión en $\mathsf{PP}$ es de Adleman, DeMarrais y Huang, 1997.)
- **Qué está dentro y no se sabe si está en P:** el problema de factorizar un entero, y el del logaritmo discreto, están en $\mathsf{BQP}$ por Shor ([capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html)), pero no se sabe si están en $\mathsf{P}$.
- **Qué no se sabe:** si $\mathsf{BQP}$ contiene a $\mathsf{NP}$. Casi seguro que no: no hay indicio de que un computador cuántico resuelva problemas **NP-completos** (como el viajante, SAT (*Boolean satisfiability*, satisfacibilidad booleana) o la mochila, [capítulo 12 de Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html)) en tiempo polinomial. Lo mejor que se prueba en el modelo de consulta es la aceleración cuadrática de Grover, que es óptima (Bennett, Bernstein, Brassard y Vazirani, 1997; [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html)).

*Diagrama: **Dónde queda BQP.** Cajas anidadas: $\mathsf{P} \subseteq \mathsf{BPP} \subseteq \mathsf{BQP} \subseteq \mathsf{PP} \subseteq \mathsf{PSPACE}$. La factorización entera (Shor) está en BQP y no se sabe si está en P. $\mathsf{NP}$ está dentro de $\mathsf{PSPACE}$, pero su relación con $\mathsf{BQP}$ es desconocida (línea punteada) y se cree que no la contiene.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html#06-diagrama-6))

Y la parte de este capítulo que se resume mejor: **todos los algoritmos de arriba son separaciones con oráculo**. Con un oráculo adecuado, $\mathsf{BQP} \neq \mathsf{BPP}$ (Bernstein y Vazirani 1993; Simon 1994), y Raz y Tal (2018) probaron que existe un oráculo con el que $\mathsf{BQP}$ no cabe siquiera en la jerarquía polinomial. Pero sin oráculos, demostrar $\mathsf{BQP} \neq \mathsf{BPP}$ **probaría $\mathsf{P} \neq \mathsf{PSPACE}$**, que es un problema abierto desde hace medio siglo. Por eso la afirmación honesta es «hay muy buenas razones para creer que un computador cuántico resuelve eficientemente problemas que uno clásico no», y no «está demostrado».

> **En la práctica.** Los algoritmos de oráculo casi nunca se usan para resolver un problema del negocio: se usan como **pruebas del hardware y del software**. Son circuitos pequeños, con una respuesta conocida (la cadena oculta de Bernstein-Vazirani, el $000$ de Deutsch-Jozsa), así que sirven para verificar que un dispositivo ejecuta compuertas y mediciones como se espera, para comparar chips y compiladores, y para enseñar. Las suites de pruebas de rendimiento de aplicaciones cuánticas incluyen Deutsch-Jozsa y Bernstein-Vazirani por eso. Lo que sí se lleva al trabajo es el **patrón**: preparar una superposición, escribir información en las fases con un oráculo y deshacer la superposición para que la información se vuelva medible es el molde de Grover, de la estimación de fase y de Shor.

## La idea clave

Un oráculo que escribe en el qubit auxiliar $|-\rangle$ no escribe un bit: escribe un **signo** en la amplitud de cada entrada, y la capa final de $H$ convierte los signos en probabilidades. Así, una propiedad **global** de la función (si es constante o balanceada, cuál es la cadena oculta, cuál es su período) queda en una amplitud que se mide con una sola consulta, cuando clásicamente haría falta mirar muchas entradas. Es una ventaja en el modelo de consulta, con oráculos, y todo lo que se pruebe sin oráculo choca con preguntas abiertas de complejidad. **Hadamard, oráculo, Hadamard: la estructura que convierte una propiedad global en una amplitud medible.** El [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html) usa el mismo oráculo de fase para buscar sin ninguna promesa.

## Pruébate

### Pruébate

- **¿Cuántas consultas necesita en el peor caso un algoritmo clásico determinista para Deutsch-Jozsa con $n = 3$, y cuántas el cuántico?**
  Respuesta: $2^{n-1} + 1 = 5$ el clásico; una el cuántico.
- **¿Qué le hace el oráculo $U_f$ a $|x\rangle|-\rangle$?**
  Respuesta: Lo deja igual salvo por un signo: $(-1)^{f(x)}|x\rangle|-\rangle$. El qubit de salida no cambia y la fase «retrocede» al registro de entrada.
- **En Deutsch-Jozsa con $f(x) = x_0 \oplus x_1 \oplus x_2$, ¿qué se mide y por qué?**
  Respuesta: Se mide $111$. Es una función de la forma $s \cdot x$ con $s = 111$, así que la amplitud $\frac{1}{8}\sum_x (-1)^{s \cdot x + x \cdot z}$ vale 1 solo para $z = s$. Como no es $000$, es balanceada.
- **En Bernstein-Vazirani con $s = 101$, ¿qué CNOT forman el oráculo y qué se mide?**
  Respuesta: Un CNOT de $q_0$ al auxiliar y otro de $q_2$ al auxiliar; se mide $101$.
- **En Simon con $n = 3$ y $s = 110$, si las corridas dan $z = 110$ y $z = 111$, ¿qué ecuaciones aparecen y cuál es $s$?**
  Respuesta: $s_0 \oplus s_1 = 0$ y $s_0 \oplus s_1 \oplus s_2 = 0$; de ellas $s_0 = s_1$ y $s_2 = 0$, y como $s \ne 0$, $s = 110$.
- **¿Por qué Deutsch-Jozsa no es una ventaja exponencial frente a un algoritmo clásico aleatorizado?**
  Respuesta: Porque con $k$ consultas al azar un clásico se equivoca con probabilidad menor que $2^{1-k}$: unas pocas consultas bastan, sin importar $n$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué experimentos han corrido el algoritmo de Simon en hardware cuántico real y qué tamaño de problema lograron?
   Pista: busca «Simon's algorithm experimental demonstration quantum hardware».
2. ¿Qué es el muestreo recursivo de Fourier y por qué da una separación superpolinomial entre consultas cuánticas y clásicas?
   Pista: busca «recursive Fourier sampling Bernstein Vazirani».
3. ¿Qué es el problema de la colisión y qué ventaja da el algoritmo cuántico de Brassard, Høyer y Tapp frente a la paradoja del cumpleaños?
   Pista: busca «Brassard Hoyer Tapp quantum collision finding cube root».
4. ¿Qué métodos se usan para demostrar cotas inferiores de consultas cuánticas (el método polinomial y el método del adversario)?
   Pista: busca «quantum query complexity lower bound polynomial method adversary method».
5. ¿Qué es el problema de forrelación y por qué separa BQP de la jerarquía polinomial (PH, *polynomial hierarchy*)?
   Pista: busca «forrelation problem Aaronson Ambainis BQP PH oracle separation».

## Para saber más

### Para saber más

- [Cleve, Ekert, Macchiavello y Mosca: Quantum Algorithms Revisited (1998)](https://arxiv.org/abs/quant-ph/9708016) · la versión moderna de Deutsch-Jozsa y Bernstein-Vazirani con el retroceso de fase, en inglés
- [IBM Quantum Learning: Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms) · un curso gratuito con los algoritmos de consulta, en inglés
- [Bennett, Bernstein, Brassard y Vazirani: Strengths and Weaknesses of Quantum Computing](https://arxiv.org/abs/quant-ph/9701001) · por qué un computador cuántico no resuelve problemas NP en tiempo polinomial con una caja negra, en inglés
- [Shor: Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms (1994)](https://arxiv.org/abs/quant-ph/9508027) · el algoritmo que heredó la estructura de Simon, en inglés
- [Complexity Zoo: BQP](https://complexityzoo.net/Complexity_Zoo:B) · la definición de BQP y sus relaciones con otras clases, en inglés
