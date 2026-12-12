---
titulo: "Entrelazamiento, la desigualdad de Bell y la teleportación"
curso: "Computación cuántica"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Entrelazamiento, la desigualdad de Bell y la teleportación

*Dos qubits pueden quedar en un estado que no se describe por partes: ninguno de los dos tiene estado propio, y sin embargo sus resultados al medir están perfectamente ligados. Este capítulo reconoce esos estados con una cuenta de una línea, los prepara con una Hadamard y una compuerta NO controlada, y muestra con el juego CHSH que ninguna estrategia con respuestas decididas de antemano gana más del 75 %, mientras que un par entrelazado llega al 85,36 %. Con el mismo recurso demuestra que un estado desconocido no se puede clonar, teleporta un qubit con dos bits clásicos, envía dos bits con un solo qubit y explica por qué nada de esto permite mandar mensajes más rápido que la luz.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: el simulador ya tiene la compuerta NO controlada (CNOT, del inglés controlled NOT). Aquí gana dos cosas: una lectura que dice si un estado de dos qubits es separable o entrelazado, y los protocolos con nombre propio (el juego CHSH y la teleportación), que corren sobre tres qubits con medición y corrección.*

## Estados separables y entrelazados

Un estado de dos qubits es **separable** (*separable*, o estado producto) si se puede escribir como $|\psi\rangle \otimes |\varphi\rangle$: cada qubit tiene su propio estado, y el conjunto es solo la suma de las partes. Es **entrelazado** (*entangled*) si no. El [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html) mostró un ejemplo, $(|00\rangle + |11\rangle)/\sqrt{2}$; aquí hace falta un criterio que sirva para cualquier estado.

Escribe el estado como $c_{00}|00\rangle + c_{01}|01\rangle + c_{10}|10\rangle + c_{11}|11\rangle$ y ordena las cuatro amplitudes en una matriz $C$ de $2 \times 2$. Si es un producto, $c_{ij} = a_i b_j$ (con $a$ las amplitudes del primer qubit y $b$ las del segundo), así que $C$ es el producto externo $a\,b^T$, una matriz de **rango 1** y de determinante cero:

$$
c_{00}c_{11} - c_{01}c_{10} = a_0b_0a_1b_1 - a_0b_1a_1b_0 = 0.
$$

Al revés, si el determinante es cero, las dos filas de $C$ son proporcionales, y eso es justo escribir $C = a\,b^T$. Es decir: **un estado puro de dos qubits es separable si y solo si $c_{00}c_{11} = c_{01}c_{10}$**. La cantidad $2\,|c_{00}c_{11} - c_{01}c_{10}|$ (la *concurrencia*, *concurrence*) va de 0 (separable) a 1 (entrelazamiento máximo). Algunos casos:

- $|+\rangle|0\rangle = (|00\rangle + |10\rangle)/\sqrt{2}$: $c_{00}c_{11} = 0$ y $c_{01}c_{10} = 0$. Separable.
- $|+\rangle|+\rangle = (|00\rangle + |01\rangle + |10\rangle + |11\rangle)/2$: $\tfrac14 - \tfrac14 = 0$. Separable, aunque «parezca» más complicado.
- $(|00\rangle + |01\rangle + |10\rangle - |11\rangle)/2$ (es lo que sale de una $Z$ controlada, $CZ$, del inglés *controlled-Z*, sobre $|+\rangle|+\rangle$): $-\tfrac14 - \tfrac14 = -\tfrac12$, concurrencia 1. Entrelazado.
- $(|00\rangle + |11\rangle)/\sqrt{2}$: $\tfrac12 - 0 = \tfrac12$, concurrencia 1. Entrelazado.

La forma general de esta idea es la **descomposición de Schmidt** (*Schmidt decomposition*): toda $C$ se escribe con la descomposición en valores singulares y el número de valores singulares distintos de cero dice cuánto se entrelaza. Con uno solo, el estado es separable.

> **Imagínalo así.** Piensa en dos cajas selladas, una con un guante izquierdo y otra con un guante derecho, que se reparten al azar entre dos personas y se envían lejos. Cuando una abre su caja y ve un guante izquierdo, sabe al instante que la otra tiene el derecho. Eso es **correlación**, y no tiene nada de misterioso: los guantes ya eran lo que eran desde antes de abrir las cajas. Con el entrelazamiento hay algo más fuerte: el resultado no estaba decidido de antemano y, además, lo que ves depende de **cómo decides mirar**. Donde falla la analogía es lo que dice el juego CHSH de este capítulo.

En este estado de dos qubits, cada uno por separado no tiene estado propio: un observador que solo ve el qubit 0 de $|\Phi^+\rangle$ obtiene 0 o 1 con probabilidad $1/2$, sin importar qué base use, como una moneda perfecta. La información está en la relación entre los dos, no en ninguno. (En el simulador del capítulo 4, la «pureza» de $q_0$ lo midió: 1 para un estado separable, 0,5 para el entrelazamiento máximo.) Y casi todo vector de $\mathbb{C}^4$ es entrelazado: los separables son un conjunto de dimensión más baja, así que un estado elegido al azar casi seguro no lo es.

## Los cuatro estados de Bell y cómo prepararlos

Los cuatro estados de entrelazamiento máximo de dos qubits son los **estados de Bell** (*Bell states*):

$$
|\Phi^\pm\rangle = \frac{|00\rangle \pm |11\rangle}{\sqrt{2}}, \qquad |\Psi^\pm\rangle = \frac{|01\rangle \pm |10\rangle}{\sqrt{2}}.
$$

Son ortonormales, así que forman una base de $\mathbb{C}^4$ (la **base de Bell**), y todos tienen la misma propiedad: cada qubit solo es una moneda perfecta, y juntos están perfectamente correlacionados. La fórmula general es $|\beta_{ab}\rangle = (|0, b\rangle + (-1)^a |1, 1 \oplus b\rangle)/\sqrt{2}$, y se prepara con el mismo circuito para los cuatro: parte de la base computacional $|ab\rangle$, aplica $H$ en $q_0$ y luego CNOT de $q_0$ a $q_1$.

- $|00\rangle \to |\Phi^+\rangle$: $H$ da $(|00\rangle + |10\rangle)/\sqrt{2}$ y el CNOT lo lleva a $(|00\rangle + |11\rangle)/\sqrt{2}$.
- $|10\rangle \to |\Phi^-\rangle$: $H$ da $(|00\rangle - |10\rangle)/\sqrt{2}$ y el CNOT lo lleva a $(|00\rangle - |11\rangle)/\sqrt{2}$.
- $|01\rangle \to |\Psi^+\rangle$ y $|11\rangle \to |\Psi^-\rangle$, igual.

*Diagrama: **Los estados de Bell.** A la izquierda, el circuito que los prepara ($H$ en $q_0$ y CNOT) y la entrada que da cada uno. A la derecha, qué resultados salen al medirlos en la base $Z$ y qué los distingue: $\Phi$ da bits iguales y $\Psi$ da bits distintos; el signo $+$ o $-$ solo se ve cambiando de base.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-diagrama-1))

Para medir en la base de Bell se corre el circuito al revés: CNOT, después $H$ en $q_0$, y se mide; el resultado $m_0 m_1$ dice cuál de los cuatro era (esa medición es la que usa la teleportación). Un detalle de estas parejas, que el juego CHSH de la sección siguiente va a aprovechar: $|\Phi^+\rangle$ también se puede escribir $(|{+}{+}\rangle + |{-}{-}\rangle)/\sqrt{2}$. Si Alicia y Beto miden los dos en la base $X$ en vez de la $Z$, también obtienen siempre el mismo resultado. La correlación perfecta vale en dos bases a la vez, y un valor «decidido de antemano» para la base $Z$ no explica también el de la $X$: eso es lo que formaliza la sección siguiente.

## EPR y la desigualdad CHSH: el límite clásico 2 y el cuántico 2√2

En 1935 Einstein, Podolsky y Rosen (EPR) publicaron un argumento: si medir una partícula te permite predecir con certeza una propiedad de otra, lejana, sin tocarla, esa propiedad ya existía; luego la mecánica cuántica, que no la tiene escrita en el estado, estaría **incompleta** y debería haber **variables ocultas** (*hidden variables*) que la completen. Se llama **realismo local** (*local realism*) a la combinación de dos ideas razonables: los resultados están determinados de antemano (realismo) y lo que se hace aquí no cambia al instante lo que pasa allá (localidad). Durante casi treinta años pareció una pregunta filosófica. En 1964, John Bell demostró que no lo es: cualquier teoría de variables ocultas locales cumple unas desigualdades que la mecánica cuántica viola. La versión que se prueba en laboratorios es de Clauser, Horne, Shimony y Holt (**CHSH**, 1969).

### El juego CHSH

Hay un árbitro, Alicia y Beto. Se pueden poner de acuerdo antes, pero después no pueden comunicarse. El árbitro elige dos bits al azar, $x$ para Alicia e $y$ para Beto. Alicia responde un bit $a$ y Beto un bit $b$. **Ganan si $a \oplus b = x \wedge y$**: las respuestas deben ser iguales, salvo cuando $x = y = 1$, donde deben ser distintas.

*Diagrama: **El juego CHSH.** El árbitro reparte $x$ e $y$; Alicia y Beto responden $a$ y $b$ sin hablarse. Ganan si $a \oplus b = x \wedge y$. A la derecha, el mejor plan clásico (75 %) frente al par entrelazado con los ángulos de medición del curso (85,36 %).* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-diagrama-2))

**Con recursos clásicos, ganan a lo sumo el 75 %.** Una estrategia determinista es una función $a(x)$ y una $b(y)$. Para ganar las cuatro combinaciones habría que cumplir

$$
a(0) \oplus b(0) = 0,\quad a(0) \oplus b(1) = 0,\quad a(1) \oplus b(0) = 0,\quad a(1) \oplus b(1) = 1.
$$

Suma las cuatro ecuaciones (módulo 2). A la izquierda, cada variable aparece exactamente dos veces y todo se cancela: $0$. A la derecha, $0 + 0 + 0 + 1 = 1$. Contradicción: nunca se pueden cumplir las cuatro, y como mucho se ganan tres de las cuatro combinaciones, o sea el 75 % (por ejemplo, las dos responden siempre 0). Si usan azar compartido, es un promedio de estrategias deterministas y tampoco supera el 75 %. En términos de correlaciones $E_{xy}$ (el promedio de $(-1)^{a \oplus b}$ con las entradas $x, y$), esto es la desigualdad CHSH:

$$
S = E_{00} + E_{01} + E_{10} - E_{11}, \qquad |S| \le 2.
$$

(Con valores $A_x, B_y \in \{\pm 1\}$, $S = A_0(B_0 + B_1) + A_1(B_0 - B_1)$: uno de los dos paréntesis vale 0 y el otro $\pm 2$, así que $|S| \le 2$.) La relación entre las dos formas es: tasa de victoria $= \tfrac12 + S/8$, así que el 75 % es $S = 2$.

**Con un par entrelazado, ganan el 85,36 %.** Alicia y Beto comparten $|\Phi^+\rangle$ (Alicia tiene $q_0$, Beto $q_1$). Cada uno mide su qubit en una base rotada: la del vector $\cos\phi\,|0\rangle + \sin\phi\,|1\rangle$ y su ortogonal, y el resultado es 0 si sale el primero. La amplitud de que ambos obtengan 0 es

$$
\bigl(\langle\phi_A| \otimes \langle\phi_B|\bigr)|\Phi^+\rangle = \frac{\cos\phi_A\cos\phi_B + \sin\phi_A\sin\phi_B}{\sqrt{2}} = \frac{\cos(\phi_A - \phi_B)}{\sqrt{2}},
$$

y la de que ambos obtengan 1 es la misma. Entonces $P(a = b) = \cos^2(\phi_A - \phi_B)$ y $E = \cos\bigl(2(\phi_A - \phi_B)\bigr)$: la correlación depende solo de la diferencia entre los ángulos. Los ángulos del curso son $\phi_A = 0$ si $x = 0$ y $\pi/4$ si $x = 1$; $\phi_B = \pi/8$ si $y = 0$ y $-\pi/8$ si $y = 1$:

- $(x, y) = (0, 0)$: diferencia $\pi/8$, $P(a = b) = \cos^2(\pi/8) \approx 0{,}8536$: gana con esa probabilidad.
- $(0, 1)$ y $(1, 0)$: la diferencia también es $\pi/8$ en valor absoluto; misma probabilidad.
- $(1, 1)$: diferencia $3\pi/8$, $P(a = b) = \cos^2(3\pi/8) \approx 0{,}1464$; como aquí deben ser *distintas*, gana con $1 - 0{,}1464 = 0{,}8536$.

Las cuatro combinaciones dan $\cos^2(\pi/8) = (2 + \sqrt{2})/4 \approx 0{,}8536$, y $S = 4\cos(\pi/4) = 2\sqrt{2} \approx 2{,}828$. Es mayor que 2. Es el máximo posible para la mecánica cuántica (el **límite de Tsirelson**, 1980): ninguna medición sobre ningún estado entrelazado pasa de $2\sqrt{2}$. (Cajas hipotéticas que lleguen a $S = 4$, llamadas de Popescu y Rohrlich, violarían la relatividad por otros motivos, y la naturaleza no parece tenerlas.)

> **Laboratorio interactivo: El juego CHSH: juega con estrategias clásicas y con un par entrelazado y compara la tasa de victorias**
>
> Elige una estrategia clásica (siempre 0; Alicia responde $x$ y Beto 0; al azar; o tus cuatro respuestas) o la cuántica con un par $|\Phi^+\rangle$ y cuatro ángulos de medición que puedes mover. «1000 rondas» corre mil partidas con la semilla 42 y muestra la tasa de victoria simulada junto a la teórica. Con los ángulos del curso (0°, 45°, 22,5° y −22,5°) la teórica es 0,8536 y $S = 2{,}828$; con cualquier estrategia clásica la teórica nunca pasa de 0,75. «Probar las 16 clásicas» comprueba que ninguna de las 16 estrategias deterministas gana más de tres de cuatro. Mueve los ángulos y busca cuánto puedes bajar del máximo.
>
> Cada ronda: un árbitro elige al azar x e y (bits), Alicia ve x y responde a, Beto ve y y responde b, sin hablarse. Ganan si a ⊕ b = x ∧ y. El ángulo φ es el de la base cos φ|0⟩ + sin φ|1⟩: se mide aplicando R_y(−2φ) y leyendo en la base 0/1. Las rondas usan la semilla 42, así que «1000 rondas» da siempre lo mismo. Con S = E₀₀ + E₀₁ + E₁₀ − E₁₁, la tasa de victoria teórica es 1/2 + S/8.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-lab-1

### Los experimentos

El resultado cuántico no es solo una cuenta: se ha medido. Freedman y Clauser lo hicieron en 1972 y Alain Aspect en 1982, con fotones entrelazados y detectores cuya orientación se elegía mientras los fotones volaban. Quedaban dos **lagunas** (*loopholes*): la de **localidad** (que una señal a la velocidad de la luz pudiera coordinar los dos extremos) y la de **detección** (que los detectores perdieran justo los fotones incómodos). En 2015 hubo tres experimentos que cerraron las dos a la vez: el de Delft, con espines de electrones separados 1,3 km (Hensen y otros), y los de Viena y del NIST (*National Institute of Standards and Technology*, de Estados Unidos) con fotones. Alain Aspect, John Clauser y Anton Zeilinger recibieron por esta línea de trabajo el **Premio Nobel de Física de 2022**.

Qué se ha refutado y qué no: se refuta el **realismo local**. No se refuta la mecánica cuántica (la confirma), ni se prueba que haya comunicación más rápida que la luz (la sección final explica por qué no la hay). Y como los resultados al medir son al azar, tampoco se puede explicar con «información enviada».

### Práctica (en la terminal): Juega CHSH con Qiskit y mide $S$

Vas a escribir `chsh.py` en la carpeta `cuantica` (con el entorno virtual del capítulo 4 activo y Qiskit instalado) y a correr, para cada una de las cuatro combinaciones $(x, y)$, mil tiros del circuito con el par de Bell y los ángulos del curso. La medición en una base rotada se hace con $R_y(-2\phi)$ antes de medir en la base $Z$:

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
notepad chsh.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
nano chsh.py
```

```
import numpy as np
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

# Ángulos de medición del curso (la base cos(f)|0> + sin(f)|1>): Alicia 0 y pi/4, Beto pi/8 y -pi/8
alicia = [0, np.pi / 4]
beto = [np.pi / 8, -np.pi / 8]
sim = AerSimulator(seed_simulator=42)

def ronda(x, y, tiros=1000):
    qc = QuantumCircuit(2, 2)
    qc.h(0)
    qc.cx(0, 1)                          # el par entrelazado |Phi+>
    qc.ry(-2 * alicia[x], 0)             # girar la base de medición de Alicia
    qc.ry(-2 * beto[y], 1)               # y la de Beto
    qc.measure([0, 1], [0, 1])
    return sim.run(transpile(qc, sim), shots=tiros).result().get_counts()

gana, S = 0, 0
for x in (0, 1):
    for y in (0, 1):
        c = ronda(x, y)
        iguales = c.get("00", 0) + c.get("11", 0)
        p_gana = (iguales if x * y == 0 else 1000 - iguales) / 1000
        E = (2 * iguales - 1000) / 1000
        S += -E if (x, y) == (1, 1) else E
        gana += p_gana / 4
        print(f"x={x} y={y}: gana con probabilidad {p_gana:.3f}")
print(f"tasa de victoria: {gana:.4f} (teoría 0.8536) | S = {S:.3f} (teoría 2.828; límite clásico 2)")
```

```
python chsh.py
```

**Qué observar:** con la semilla 42 y Aer 0.18.4 salen tasas por caso de 0.838, 0.838, 0.838 y 0.885, una tasa global de 0.8498 y $S = 2.798$ (Python imprime con punto decimal). Con mil tiros por caso, el azar mueve los números un par de puntos porcentuales: lo que debe verse es que la tasa queda claramente por encima de 0.75 y $S$ por encima de 2, y que se acerca a los valores teóricos 0.8536 y 2.828. Las claves `00` y `11` se leen igual al derecho y al revés, así que aquí el orden de bits de Qiskit no importa. Cambia la línea de `ry` de Beto por `qc.ry(0, 1)` (Beto siempre mide en la base $Z$) y mira cuánto cae la tasa: baja a 0.75, el límite clásico.

## El teorema de no clonación, con su demostración

La estrategia clásica de «mirar la caja y apuntar el resultado» tiene un equivalente cuántico que no existe: **copiar** un estado cuántico desconocido. Es el **teorema de no clonación** (*no-cloning theorem*), de Wootters y Zurek y, por separado, de Dieks (los dos de 1982; James Park ya había dado un argumento parecido en 1970): **no existe una operación cuántica que, para cualquier estado $|\psi\rangle$ desconocido, produzca dos copias $|\psi\rangle|\psi\rangle$.**

Antes de la demostración, qué *sí* se puede hacer. Se puede *preparar* tantas copias de un estado como se quiera si se sabe cómo se prepara (cada una con el mismo circuito). Se pueden copiar los estados base, con CNOT: $|a\rangle|0\rangle \mapsto |a\rangle|a\rangle$. Lo que no se puede es copiar un estado que no conoces, ni un conjunto de estados que no son todos ortogonales.

**Demostración.** Supón que existe una operación unitaria $U$ que clona (puedes incluir en ella cualquier equipo auxiliar: el estado inicial en blanco $|s\rangle$ representa el segundo qubit y toda la máquina). Clonar significa que, para todo $|\psi\rangle$,

$$
U\bigl(|\psi\rangle \otimes |s\rangle\bigr) = |\psi\rangle \otimes |\psi\rangle \otimes |m_\psi\rangle,
$$

donde $|m_\psi\rangle$ es el estado que la máquina deja (puede depender de $\psi$). Toma dos estados cualesquiera $|\psi\rangle$ y $|\varphi\rangle$. Como $U$ es unitaria, conserva el producto interno. Calcula el producto interno de las dos salidas y compáralo con el de las dos entradas, que es $\langle\psi|\varphi\rangle\langle s|s\rangle = \langle\psi|\varphi\rangle$:

$$
\langle\psi|\varphi\rangle = \langle\psi|\varphi\rangle^2\,\langle m_\psi|m_\varphi\rangle.
$$

Si $\langle\psi|\varphi\rangle \ne 0$ se puede dividir por él: $1 = \langle\psi|\varphi\rangle\,\langle m_\psi|m_\varphi\rangle$. Pero el módulo de cada producto interno es a lo sumo 1, así que ese producto solo vale 1 si $|\langle\psi|\varphi\rangle| = 1$, es decir, si $|\psi\rangle$ y $|\varphi\rangle$ son el mismo estado (salvo una fase). Por tanto, **dos estados solo se pueden clonar si son idénticos u ortogonales** ($\langle\psi|\varphi\rangle = 0$ o $1$). Pero entre $|0\rangle$ y $|+\rangle$ el producto interno es $1/\sqrt{2}$, ni 0 ni 1: un clonador que funcione para los dos es imposible, y mucho menos uno que funcione para todos. $\blacksquare$

La misma conclusión sale de otro lado, la **linealidad**. Si $U$ clona $|0\rangle$ y $|1\rangle$, $U(|0\rangle|s\rangle) = |00\rangle|m_0\rangle$ y $U(|1\rangle|s\rangle) = |11\rangle|m_1\rangle$. Por linealidad, aplicada a $|+\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$ sale $(|00\rangle|m_0\rangle + |11\rangle|m_1\rangle)/\sqrt{2}$: un estado entrelazado donde falta toda amplitud de $|01\rangle$ y de $|10\rangle$. Un clon de $|+\rangle$ sería $|{+}{+}\rangle|m\rangle = \tfrac12(|00\rangle + |01\rangle + |10\rangle + |11\rangle)|m\rangle$, con las cuatro. No coinciden.

*Diagrama: **Por qué la linealidad impide clonar.** Un clonador que funciona sobre $|0\rangle$ y $|1\rangle$ (por ejemplo el CNOT con el objetivo en 0), aplicado a $|+\rangle$, produce $(|00\rangle + |11\rangle)/\sqrt{2}$, estado de Bell. Un clon verdadero $|{+}{+}\rangle$ tendría cuatro amplitudes. Son estados distintos, y la diferencia es justo el entrelazamiento.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-diagrama-3))

Consecuencias que el curso va a usar. Primero, **medir no es un atajo**: para conocer un estado desconocido hace falta tener muchas copias iguales, y con una sola no se puede. Segundo, **BB84** (el protocolo de distribución cuántica de claves, **QKD** por *quantum key distribution*, [Criptografía, capítulo 12](https://aaramirez.github.io/criptografia/12-poscuantica.html)) es seguro porque Eva no puede copiar el fotón de Alicia: si lo mide, lo perturba. Tercero, la **corrección de errores** cuántica ([capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html)) no puede proteger un qubit con tres copias como lo hace un disco duro, y por eso se inventaron los códigos que reparten un estado entre varios qubits sin copiarlo. Cuarto, si pudiera copiarse, el entrelazamiento permitiría mandar mensajes a mayor velocidad que la luz (la última sección de este capítulo). Lo que sí existe es la clonación **aproximada**: la mejor máquina que copia un estado cualquiera lo hace con fidelidad $5/6$ (Bužek y Hillery, 1996), y hay otra regla hermana, la **no eliminación** (*no-deleting*), que impide borrar una copia de dos.

## Teleportación cuántica paso a paso

Si no se puede copiar un qubit, ¿se puede *mover*? Sí, con ayuda de un par entrelazado y de dos bits clásicos. Es la **teleportación cuántica** (*quantum teleportation*), de Bennett, Brassard, Crépeau, Jozsa, Peres y Wootters (1993). No traslada materia: traslada un estado, y destruye el original al hacerlo, lo que no viola la no clonación porque nunca hay dos copias a la vez.

Alicia tiene un qubit en un estado $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ que **ella no conoce** y quiere que Beto lo tenga. Antes de empezar comparten un par $|\Phi^+\rangle$: Alicia guarda $q_1$ y Beto se lleva $q_2$ (el estado $|\psi\rangle$ está en $q_0$, en el laboratorio de Alicia). El sistema completo de tres qubits es

$$
|\psi\rangle \otimes |\Phi^+\rangle = \tfrac{1}{\sqrt{2}}\bigl(\alpha|0\rangle + \beta|1\rangle\bigr)\bigl(|00\rangle + |11\rangle\bigr).
$$

**Paso 1: Alicia hace un CNOT de $q_0$ a $q_1$.** El estado se convierte en $\tfrac{1}{\sqrt{2}}\bigl[\alpha|0\rangle(|00\rangle + |11\rangle) + \beta|1\rangle(|10\rangle + |01\rangle)\bigr]$.

**Paso 2: Alicia aplica $H$ a $q_0$.** Con $H|0\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$ y $H|1\rangle = (|0\rangle - |1\rangle)/\sqrt{2}$, agrupando por los valores de los dos qubits de Alicia queda

$$
\tfrac12\Bigl[|00\rangle\bigl(\alpha|0\rangle + \beta|1\rangle\bigr) + |01\rangle\bigl(\alpha|1\rangle + \beta|0\rangle\bigr) + |10\rangle\bigl(\alpha|0\rangle - \beta|1\rangle\bigr) + |11\rangle\bigl(\alpha|1\rangle - \beta|0\rangle\bigr)\Bigr].
$$

Mira la fórmula: el qubit de Beto ya está en una de cuatro versiones de $|\psi\rangle$, atada al resultado de los qubits de Alicia. Las cuatro son $|\psi\rangle$, $X|\psi\rangle$, $Z|\psi\rangle$ y $XZ|\psi\rangle$.

**Paso 3: Alicia mide $q_0$ y $q_1$** y obtiene $m_0 m_1$. Los cuatro resultados son equiprobables (1/4 cada uno), cualquiera que sea $|\psi\rangle$: las amplitudes tienen todas módulo $1/2$. El estado de Beto colapsa a una de las cuatro versiones.

**Paso 4: Alicia le envía a Beto los dos bits $m_0 m_1$** por un canal clásico (una llamada, un mensaje).

**Paso 5: Beto corrige** con $Z^{m_0} X^{m_1}$ (primero $X$ si $m_1 = 1$, después $Z$ si $m_0 = 1$):

- $m_0 m_1 = 00$: tiene $|\psi\rangle$; no hace nada.
- $01$: tiene $X|\psi\rangle$; aplica $X$.
- $10$: tiene $Z|\psi\rangle$; aplica $Z$.
- $11$: tiene $XZ|\psi\rangle$; aplica $Z$ después de $X$ ($ZX \cdot XZ|\psi\rangle = |\psi\rangle$).

Después de eso, el qubit $q_2$ está en $|\psi\rangle$ exactamente, sin errores.

*Diagrama: **El circuito de la teleportación.** Alicia prepara $|\psi\rangle$ en $q_0$; el par de Bell se hace con $H$ y CNOT en $q_1$ y $q_2$; Alicia hace CNOT de $q_0$ a $q_1$, $H$ en $q_0$ y mide los dos; con los bits $m_0$ y $m_1$ (líneas punteadas) Beto aplica $X^{m_1}$ y después $Z^{m_0}$. A la derecha, qué versión de $|\psi\rangle$ queda en $q_2$ según los bits.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-diagrama-4))

Lo que **no** pasa es lo que hace falta ver con cuidado. Los dos bits $m_0 m_1$ son uniformes (1/4 cada uno) y no dependen de $\alpha$ ni de $\beta$: ni Alicia ni quien escuche el canal clásico aprende nada de $|\psi\rangle$. Antes de que lleguen los bits, el qubit de Beto, promediado sobre los cuatro resultados, es $\tfrac14\bigl(|\psi\rangle\langle\psi| + X|\psi\rangle\langle\psi|X + Z|\psi\rangle\langle\psi|Z + XZ|\psi\rangle\langle\psi|ZX\bigr) = I/2$ para **cualquier** $|\psi\rangle$: una moneda perfecta. Y como los bits viajan por un canal ordinario, **la teleportación no es más rápida que la luz**. La cuenta de recursos es: 1 par entrelazado (un **ebit**, del inglés *entanglement bit*: la unidad de entrelazamiento, un par de Bell) + 2 bits clásicos = 1 qubit transmitido.

> **Laboratorio interactivo: Teleporta un qubit: elige el estado, mira las mediciones de Alicia y las correcciones de Beto**
>
> Elige el estado de Alicia con $\theta$ y $\varphi$ (por defecto $60°$ y $45°$, el ejemplo del capítulo 2, con $P(0) = 0{,}75$) y avanza con «Paso»: se prepara $|\psi\rangle$, el par de Bell, el CNOT, la $H$, la medición (con la semilla 42) y las dos correcciones. Mira la esfera de Bloch: antes de medir, el qubit $q_2$ de Beto está en el centro (una mezcla perfecta); después de medir, en la esfera hay un punto que depende de $m_0 m_1$ y que la corrección lleva de vuelta a $|\psi\rangle$. «Repetir 1000 veces» cuenta los resultados de Alicia (unos 250 de cada uno) y la fidelidad mínima con la corrección. Si dices que Beto no corrige, la fidelidad promedio es 0,5, para cualquier estado.
>
> Pulsa «Repetir 1000 veces».
>
> El estado es cos(θ/2)|0⟩ + e^iφ sin(θ/2)|1⟩; con θ = 60° y φ = 45° da P(0) = 0,75. Antes de que lleguen los dos bits, el qubit de Beto es una mezcla máxima (el punto en el centro de la esfera) sin importar el estado: no hay información que viaje sola. La fidelidad es |⟨ψ|φ⟩|²: 1 es una copia perfecta.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-lab-2

Usos reales. La teleportación sola es un resultado de laboratorio (primeros experimentos con fotones en 1997 y 1998; a más de mil kilómetros entre una estación en tierra y un satélite en 2017, y entre chips). Pero como pieza interna es ubicua: los **repetidores cuánticos** (*quantum repeaters*) la usan para pasar entrelazamiento de un tramo al siguiente, y en la computación cuántica con corrección de errores, la **teleportación de compuertas** (*gate teleportation*) se usa para aplicar compuertas difíciles como $T$ de forma segura.

### Práctica (en la terminal): Teleporta un estado en Qiskit y comprueba la fidelidad de Beto

Vas a escribir `teleportacion.py` en la carpeta `cuantica` (con Qiskit instalado en tu entorno, como en el capítulo 4). Usa una medición a mitad de circuito y compuertas condicionadas (`if_test`), que el simulador Aer admite. El programa prepara el estado del capítulo 2, teleporta seis veces con semillas distintas y compara el qubit de Beto con el original:

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
notepad teleportacion.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
nano teleportacion.py
```

```
import numpy as np
from qiskit import QuantumCircuit, QuantumRegister, ClassicalRegister, transpile
from qiskit.quantum_info import Statevector, DensityMatrix, partial_trace, state_fidelity
from qiskit_aer import AerSimulator

theta, phi = np.pi / 3, np.pi / 4          # el estado del capítulo 2: P(0) = 0,75
objetivo = Statevector([np.cos(theta / 2), np.exp(1j * phi) * np.sin(theta / 2)])

q = QuantumRegister(3, "q")
m0 = ClassicalRegister(1, "m0")
m1 = ClassicalRegister(1, "m1")
qc = QuantumCircuit(q, m0, m1)
qc.prepare_state(objetivo, [0])            # Alicia: el estado a teleportar, en q0
qc.h(1)                                    # el par de Bell en q1 (Alicia) y q2 (Beto)
qc.cx(1, 2)
qc.cx(0, 1)                                # Alicia: CNOT q0 -> q1, H en q0 y mide
qc.h(0)
qc.measure(0, m0[0])
qc.measure(1, m1[0])
with qc.if_test((m1, 1)):                  # Beto: X si m1 = 1 ...
    qc.x(2)
with qc.if_test((m0, 1)):                  # ... y después Z si m0 = 1
    qc.z(2)
qc.save_statevector()

sim = AerSimulator()
for corrida in range(6):
    res = sim.run(transpile(qc, sim), shots=1, seed_simulator=corrida).result()
    psi = res.get_statevector()
    beto = partial_trace(psi, [0, 1])      # el estado de q2
    f = state_fidelity(DensityMatrix(objetivo), beto)
    mediciones = list(res.get_counts())[0] # 'm1 m0' en el orden de Qiskit
    print(f"corrida {corrida}: m0 m1 = {mediciones[::-1].replace(' ', '')}, fidelidad de Beto = {f:.6f}")
```

```
python teleportacion.py
```

**Qué observar:** cada línea muestra los dos bits que obtuvo Alicia y que la fidelidad de Beto con el estado original es `1.000000`, sin importar cuáles fueron. Con las semillas de este programa y Aer 0.18.4 salen los resultados `01`, `00`, `11`, `10`, `10` y `10`; con otra versión pueden cambiar de orden, pero los cuatro aparecen. Para ver qué hace la corrección, pon un `#` delante de las cuatro líneas de los dos `if_test` y vuelve a correr: la fidelidad es `1.000000` solo cuando salió `00`; con `10` baja a `0.250` y con `01` o `11`, a `0.375` (un promedio de 0,5 sobre los cuatro resultados). La cadena de resultados de Qiskit se imprime en el orden `m1 m0`, por eso el programa la da vuelta.

## Codificación superdensa: dos bits con un qubit

La teleportación gasta un ebit y dos bits clásicos para mover un qubit. La **codificación superdensa** (*superdense coding*, Bennett y Wiesner, 1992) hace lo contrario: gasta un ebit y **un solo qubit enviado** para transmitir **dos bits clásicos**.

Alicia y Beto comparten $|\Phi^+\rangle$ de antemano (Alicia tiene $q_0$ y Beto $q_1$). Alicia quiere enviar dos bits $m_0 m_1$. Con un solo qubit y sin el ebit, no podría pasar de un bit (así lo limita el teorema de Holevo), pero con el ebit sí. Ella aplica a su $q_0$ una compuerta que depende del mensaje, $Z^{m_0} X^{m_1}$, y después envía $q_0$ a Beto:

- $00$: $I$, el par queda en $|\Phi^+\rangle$.
- $01$: $X$, lo convierte en $|\Psi^+\rangle$.
- $10$: $Z$, lo convierte en $|\Phi^-\rangle$.
- $11$: $ZX$, lo convierte en $|\Psi^-\rangle$.

Los cuatro estados resultantes son los estados de Bell, ortogonales entre sí, así que Beto los distingue sin error. Con los dos qubits en la mano hace la medición de Bell: CNOT de $q_0$ a $q_1$, $H$ en $q_0$ y medir, y lee $m_0 m_1$ directamente. (Es exactamente el circuito de Alicia en la teleportación, y las cuatro correcciones de allá son los cuatro mensajes de aquí: las dos ideas son duales.)

*Diagrama: **Codificación superdensa.** Alicia y Beto comparten $|\Phi^+\rangle$. Según el mensaje $m_0 m_1$, Alicia aplica $I$, $X$, $Z$ o $ZX$ a su qubit y se lo envía; Beto hace CNOT y $H$ y mide, y obtiene $m_0 m_1$. La tabla muestra el estado de Bell que corresponde a cada mensaje.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html#05-diagrama-5))

Una advertencia: no es «dos bits por un qubit» gratis. Para empezar, el ebit tuvo que viajar antes (un qubit que Beto se llevó), así que en total se movieron dos qubits para enviar dos bits; la ventaja es que el qubit del mensaje viaja *después* y que la preparación se puede hacer cuando el canal está libre. Si Eva intercepta el qubit de Alicia, sin el de Beto ve una moneda perfecta ($I/2$) sea cual sea el mensaje: no aprende nada. Se demostró en un laboratorio por primera vez en 1996 con fotones (Mattle, Weinfurter, Kwiat y Zeilinger), con una limitación: la medición de Bell completa con fotones y óptica lineal solo distingue 2 de los 4 estados de Bell (con teleportación, el 50 % de éxito), y por eso Mattle y otros (1996), con una medición parcial, distinguieron 3 clases de mensaje (una de ellas agrupa dos estados).

## Por qué el entrelazamiento no transmite información más rápido que la luz

Medir un qubit de $|\Phi^+\rangle$ en la Tierra y obtener un 0 dice que el otro, a años luz, dará 0. ¿No es una señal instantánea? No, y la razón es una cuenta, no una opinión. Mira las probabilidades de Beto. Para $|\Phi^+\rangle$, el qubit de Beto, **sin saber qué hizo Alicia**, es una moneda perfecta: $P(b = 0) = P(b = 1) = 1/2$. Si Alicia mide en la base $Z$, o en $X$, o aplica una compuerta, o no hace nada, esa descripción **no cambia**. En el juego CHSH se ve así: la probabilidad de que Beto responda $b = 0$ es $1/2$ sin importar si Alicia recibió $x = 0$ o $x = 1$ (suma sobre las dos respuestas posibles de ella). En general (**no señalización**, *no-signaling*): ninguna operación local de Alicia, incluso una medición cuyo resultado Beto no ve, cambia las probabilidades de ninguna medición de Beto.

Lo que sí cambia es la **correlación**, y solo se ve al juntar los dos registros. Alicia mide y anota; Beto mide y anota; los resultados de cada uno parecen monedas. Cuando después comparan las listas por un canal clásico, que no puede ir más rápido que la luz, encuentran las coincidencias. La teleportación es la prueba: sin los dos bits que llegan por teléfono, Beto no puede deshacer los cuatro posibles errores, y lo que tiene es $I/2$. El entrelazamiento es un recurso de correlación, no de comunicación.

Y aquí cierra el argumento de la no clonación. Si Beto pudiera clonar su qubit, tendría muchas copias iguales y mediría su estadística: Alicia podría elegir medir en $Z$ (dejándolo en $|0\rangle$ o $|1\rangle$) o en $X$ (en $|+\rangle$ o $|-\rangle$) y Beto distinguiría las dos situaciones con las copias. Sería un mensaje instantáneo. Como no se puede clonar, no hay mensaje. Las dos reglas (no clonación y no señalización) se sostienen una a la otra.

> **En la práctica.** El entrelazamiento ya es una pieza de ingeniería. Los computadores cuánticos lo producen con compuertas de dos qubits y miden su calidad con la **fidelidad del estado de Bell**. Los proveedores de computación cuántica en la nube publican esa cifra de sus dispositivos. En comunicaciones, hay redes de laboratorio que distribuyen entrelazamiento por fibra y por satélite, y varios países las usan para pruebas de QKD. Las dos aplicaciones de este capítulo, teleportación y superdensa, son por ahora más importantes como pruebas del recurso que como productos: lo que más se usa de este capítulo en el trabajo diario es el circuito de Bell como prueba de que un dispositivo entrelaza.

## La idea clave

El entrelazamiento es una correlación que no se puede describir por partes: la matriz de coeficientes tiene rango mayor que 1, ningún qubit tiene estado propio, y esas correlaciones superan lo que cualquier teoría de variables ocultas locales permite (CHSH: 2,828 frente a 2, el 85,36 % frente al 75 %). Es un recurso que se gasta: con un ebit y dos bits clásicos se teleporta un qubit, con un ebit y un qubit se mandan dos bits, y con ninguno se puede clonar un estado desconocido ni mandar un mensaje más rápido que la luz. **El entrelazamiento es correlación sin descripción por partes: un recurso que se gasta en protocolos.** Con él y con las compuertas del capítulo 4 ya se puede armar el primer algoritmo: el [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html) usa interferencia para que un oráculo diga una propiedad global con una sola consulta.

## Pruébate

### Pruébate

- **¿Es separable el estado $(|00\rangle + |01\rangle + |10\rangle - |11\rangle)/2$?**
  Respuesta: No: $c_{00}c_{11} - c_{01}c_{10} = -\tfrac14 - \tfrac14 = -\tfrac12 \neq 0$ (concurrencia 1). Es lo que sale de una $CZ$ sobre $|+\rangle|+\rangle$.
- **¿Qué entrada $|ab\rangle$ hay que darle a «$H$ en $q_0$ y CNOT» para obtener $|\Psi^-\rangle$?**
  Respuesta: $|11\rangle$: la $H$ da $(|0\rangle - |1\rangle)|1\rangle/\sqrt{2}$ y el CNOT, $(|01\rangle - |10\rangle)/\sqrt{2}$.
- **En el juego CHSH, ¿por qué ninguna estrategia clásica gana más del 75 %?**
  Respuesta: Ganar las cuatro combinaciones exigiría que la suma módulo 2 de las cuatro ecuaciones diera 0 a la izquierda (cada variable aparece dos veces) y 1 a la derecha; es imposible, así que a lo sumo se cumplen tres de cuatro.
- **¿Qué valor de $S$ y de tasa de victoria alcanza el par entrelazado con los ángulos del curso?**
  Respuesta: $S = 2\sqrt{2} \approx 2{,}828$ y tasa $\cos^2(\pi/8) \approx 0{,}8536$ (la relación es tasa $= \tfrac12 + S/8$).
- **¿Por qué un clonador de $|0\rangle$ y $|1\rangle$ no sirve para $|+\rangle$?**
  Respuesta: Por linealidad: aplicado a $|+\rangle$ produce $(|00\rangle + |11\rangle)/\sqrt{2}$, no $|{+}{+}\rangle$. Además, solo se pueden clonar estados idénticos u ortogonales, y $\langle 0|+\rangle = 1/\sqrt{2}$.
- **Si Alicia obtiene $m_0 m_1 = 10$ en la teleportación, ¿qué estado tiene Beto y qué hace?**
  Respuesta: Tiene $Z|\psi\rangle = \alpha|0\rangle - \beta|1\rangle$ y aplica $Z$ para recuperar $|\psi\rangle$.
- **¿Por qué la teleportación no viola la relatividad?**
  Respuesta: Porque el resultado de Alicia es al azar y el estado de Beto, antes de recibir los dos bits, es $I/2$ para cualquier $|\psi\rangle$; los bits viajan por un canal clásico, que no supera la velocidad de la luz.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los estados GHZ (*Greenberger-Horne-Zeilinger*) y W de tres qubits y en qué se diferencian sus entrelazamientos?
   Pista: busca «GHZ state W state three qubit entanglement classes».
2. ¿Qué es el estado de Werner y con cuánto ruido deja de violar la desigualdad CHSH?
   Pista: busca «Werner state CHSH violation visibility threshold».
3. ¿Qué es el intercambio de entrelazamiento (*entanglement swapping*) y cómo lo usa un repetidor cuántico?
   Pista: busca «entanglement swapping quantum repeater».
4. ¿Qué es la destilación de entrelazamiento y cómo convierte muchos pares ruidosos en pocos pares casi perfectos?
   Pista: busca «entanglement distillation purification protocol».
5. ¿Por qué la óptica lineal solo puede distinguir dos de los cuatro estados de Bell, y qué limita eso en la teleportación con fotones?
   Pista: busca «Bell state measurement linear optics 50% limit».
6. ¿Qué es la entropía de entrelazamiento y cómo se calcula con los valores singulares de Schmidt?
   Pista: busca «entanglement entropy Schmidt coefficients von Neumann».

## Para saber más

### Para saber más

- [Bell: On the Einstein Podolsky Rosen paradox (1964)](https://cds.cern.ch/record/111654/files/vol1p195-200_001.pdf) · el artículo original de Bell, de seis páginas, en inglés
- [Hensen y otros: loophole-free violation of a Bell inequality (2015)](https://arxiv.org/abs/1508.05949) · el experimento de Delft con espines de electrones a 1,3 km, en inglés
- [Premio Nobel de Física 2022: comunicado de prensa](https://www.nobelprize.org/prizes/physics/2022/press-release/) · Aspect, Clauser y Zeilinger, y qué descubrieron, en inglés
- [Stanford Encyclopedia of Philosophy: Bell's Theorem](https://plato.stanford.edu/entries/bell-theorem/) · una exposición cuidadosa de la desigualdad CHSH y de sus supuestos, en inglés
- [Wootters y Zurek: A single quantum cannot be cloned (1982)](https://www.nature.com/articles/299802a0) · el artículo de la no clonación, de una página y media, en inglés
- [Bužek y Hillery: Quantum copying, beyond the no-cloning theorem](https://arxiv.org/abs/quant-ph/9607018) · la clonación aproximada y su fidelidad de 5/6, en inglés
