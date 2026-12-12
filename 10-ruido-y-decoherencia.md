---
titulo: "Ruido, decoherencia y matrices de densidad"
curso: "Computación cuántica"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ruido, decoherencia y matrices de densidad

*Hasta aquí el qubit ha vivido aislado: un vector de estado, compuertas exactas y mediciones limpias. Un qubit real es un objeto diminuto pegado a un chip, a un cable y a un entorno que no se calla, y cada compuerta que le aplicas, cada microsegundo que espera, deja una huella. Este capítulo introduce la herramienta con la que se describe esa huella, la matriz de densidad, y con ella los estados mixtos (aquellos en que no sabes con certeza cuál es el estado), que viven dentro de la esfera de Bloch y no sobre ella. Después ve los canales cuánticos y los operadores de Kraus, los cuatro canales básicos (inversión de bit, inversión de fase, despolarización y amortiguamiento), los tiempos T1 y T2 que ponen un reloj a todo cálculo y las fidelidades con que se mide un chip. Cierra con un resultado incómodo: con un parámetro despolarizante p₂ = 0,5 % en las compuertas de dos qubits (un error de compuerta de 0,375 %), el algoritmo de Grover de tres qubits ya pierde diez puntos de probabilidad, y con p₂ = 4,5 % deja de ganarle a adivinar con dos consultas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo le agrega al simulador del curso la pieza que le faltaba para parecerse a una máquina de verdad: el **ruido**. Hasta el capítulo 9 todas las operaciones eran perfectas; desde aquí el estado de un qubit puede ser una mezcla, la esfera de Bloch del [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html) se vuelve una **bola** (la *bola de Bloch*: la esfera con su interior) y el circuito de Grover del [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html) corre con compuertas que fallan.

## Estados puros y mixtos: la matriz de densidad

Hasta ahora un estado era un vector $|\psi\rangle$, y la incertidumbre venía solo de medir (la regla de Born, [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html)). Pero hay una segunda fuente de incertidumbre, más cotidiana: **no saber cuál estado tienes**. Un laboratorio prepara un qubit con una máquina que a veces se equivoca y entrega $|0\rangle$ el 75 % de las veces y $|1\rangle$ el otro 25 %. Ese qubit no está «en superposición de $|0\rangle$ y $|1\rangle$»: está en $|0\rangle$ o en $|1\rangle$, y tú no sabes en cuál. Es un **estado mixto** (*mixed state*), a diferencia de un **estado puro** (*pure state*), en que conoces exactamente el vector de estado, con superposición o sin ella.

> **Imagínalo así.** Una carta que sacas del mazo y miras es un caso de estado puro: conoces exactamente cuál es, aunque luego la uses en un juego de azar. Una carta que otra persona sacó y guardó boca abajo es un caso de estado mixto: ya es una carta concreta, pero lo único que tienes es una lista de probabilidades. La diferencia no está en el resultado de una jugada, sino en cuánto sabes de la receta con que se preparó.

Para tratar los dos casos con una sola herramienta se usa la **matriz de densidad** (*density matrix*) $\rho$. Para un estado puro es el proyector sobre su vector, $\rho = |\psi\rangle\langle\psi|$. Para una mezcla que prepara $|\psi_i\rangle$ con probabilidad $p_i$ es el promedio:

$$
\rho = \sum_i p_i\,|\psi_i\rangle\langle\psi_i|.
$$

Toda matriz de densidad es hermitiana, tiene autovalores no negativos y traza 1 ($\operatorname{Tr}\rho = 1$). La regla de Born se escribe ahora $P(m) = \operatorname{Tr}(\Pi_m \rho)$, con $\Pi_m$ el proyector del resultado $m$, y el valor esperado de un observable $A$ es $\operatorname{Tr}(A\rho)$. Dos ejemplos con un qubit:

$$
\rho_{+} = |{+}\rangle\langle{+}| = \tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}, \qquad \rho_{\text{mezcla}} = \tfrac12|0\rangle\langle0| + \tfrac12|1\rangle\langle1| = \tfrac12\begin{pmatrix}1&0\\0&1\end{pmatrix} = \tfrac{I}{2}.
$$

En la base $\{|0\rangle, |1\rangle\}$ los dos dan 50 % y 50 %, y sin embargo son estados muy distintos: los números fuera de la diagonal, las **coherencias** (*coherences*), son las que guardan la fase y por lo tanto la interferencia. Si mides en la base $\{|+\rangle, |-\rangle\}$, $\rho_+$ da $|+\rangle$ con certeza (la probabilidad es 1) y $I/2$ da 50 % y 50 %. Un número resume cuánta mezcla hay, la **pureza** (*purity*) $\operatorname{Tr}\rho^2$: vale 1 para un estado puro y $1/2$ para $I/2$, el qubit **máximamente mixto**. Para $n$ qubits baja hasta $1/2^n$.

Dos cosas más que conviene saber. Primera, **la mezcla no recuerda su receta**: la mitad de $|0\rangle$ y la mitad de $|1\rangle$ da la misma matriz $I/2$ que la mitad de $|+\rangle$ y la mitad de $|-\rangle$, así que nadie puede distinguirlas con ninguna medición. Todo lo observable vive en $\rho$.

Segunda, y la más importante para este capítulo: **hay estados mixtos sin ninguna ignorancia**. Toma el par de Bell $|\Phi^+\rangle = (|00\rangle + |11\rangle)/\sqrt2$ del [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html), que es un estado puro de dos qubits, y mira solo uno. Quien tiene un solo qubit del par describe su mitad con la **traza parcial** (*partial trace*) sobre el otro:

$$
\rho_A = \operatorname{Tr}_B\,|\Phi^+\rangle\langle\Phi^+| = \tfrac12\bigl(|0\rangle\langle0| + |1\rangle\langle1|\bigr) = \tfrac{I}{2}.
$$

El par completo no tiene ningún desorden ($\operatorname{Tr}\rho^2 = 1$), pero cada mitad es máximamente mixta: toda la información está en la correlación entre las dos, y ninguna en cada parte. Esa es la idea central del capítulo: **el ruido es entrelazarse con un entorno al que no tienes acceso**.

*Diagrama: **Puro y mixto, dentro de la bola de Bloch.** Corte del plano $x$–$z$. Los estados puros están sobre la circunferencia ($|0\rangle$ arriba, $|1\rangle$ abajo, $|+\rangle$ a la derecha, $|-\rangle$ a la izquierda); el qubit máximamente mixto $I/2$ está en el centro. El estado puro con $\theta = \pi/3$ (punto en la circunferencia) y la mezcla de 75 % de $|0\rangle$ y 25 % de $|1\rangle$ (punto interior, sobre el eje $z$) dan los dos $P(0) = 0{,}75$, pero la mezcla no tiene coherencias y su pureza es $0{,}625$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-diagrama-1))

## La bola de Bloch: los estados mixtos están adentro

Cualquier matriz de densidad de un qubit se escribe con tres números reales $\vec r = (x, y, z)$:

$$
\rho = \tfrac12\bigl(I + x\,X + y\,Y + z\,Z\bigr) = \tfrac12\begin{pmatrix}1+z & x - iy\\ x + iy & 1 - z\end{pmatrix}.
$$

Es la esfera de Bloch del capítulo 2 con una novedad: $\vec r$ ya no tiene que tener largo 1. Los autovalores de $\rho$ son $(1 \pm |\vec r|)/2$, y como no pueden ser negativos, $|\vec r| \le 1$: los estados cuánticos de un qubit llenan **la bola completa**. Los puros ($|\vec r| = 1$) están en la superficie; el centro es $I/2$; y la pureza es

$$
\operatorname{Tr}\rho^2 = \frac{1 + |\vec r|^2}{2}.
$$

Mezclar es promediar, y el promedio de puntos de una bola cae dentro de ella: $\rho = \sum_i p_i\rho_i$ equivale a $\vec r = \sum_i p_i\vec r_i$. La mezcla de $|0\rangle$ (75 %) y $|1\rangle$ (25 %) es el punto $z = 0{,}75 - 0{,}25 = 0{,}5$, $x = y = 0$. La probabilidad de medir 0 sigue siendo $P(0) = \frac{1+z}{2}$. En la práctica, **la distancia al centro mide cuánto sabes**: un qubit en el centro no guarda nada, y cada compuerta y cada microsegundo lo acercan.

El grado de mezcla también tiene una medida de información: la **entropía de von Neumann** (*von Neumann entropy*) $S(\rho) = -\operatorname{Tr}(\rho\log_2\rho)$, que vale 0 en la superficie y 1 bit en el centro (la entropía de Shannon, de la que vive [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html), calculada sobre los autovalores).

## Canales cuánticos y operadores de Kraus

Un sistema aislado evoluciona con una unitaria: $\rho \mapsto U\rho U^\dagger$. Un qubit real nunca está aislado. Su evolución completa es unitaria sobre **qubit más entorno**, y nosotros solo vemos el qubit: hay que **trazar el entorno**. Un ejemplo mínimo: el entorno es otro qubit, que empieza en $|0\rangle$, y el qubit de datos lo «mira» con una CNOT (como si una molécula de aire se llevara información de su valor):

$$
\bigl(a|0\rangle + b|1\rangle\bigr)\otimes|0\rangle \;\xrightarrow{\ \text{CNOT}\ }\; a|0\rangle|0\rangle + b|1\rangle|1\rangle.
$$

El estado total sigue puro, pero el qubit de datos, visto solo, es

$$
\rho = |a|^2\,|0\rangle\langle0| + |b|^2\,|1\rangle\langle1|:
$$

las coherencias desaparecieron. Dicho en términos del capítulo 5, el qubit se entrelazó con el entorno, y esa mezcla es la **decoherencia** (*decoherence*): el entorno «midió» el qubit sin que nadie lo notara.

*Diagrama: **El ruido como entrelazamiento con el entorno.** Un qubit de datos $a|0\rangle + b|1\rangle$ y un qubit de entorno en $|0\rangle$ pasan por una CNOT. El estado conjunto $a|00\rangle + b|11\rangle$ es puro, pero al tirar el entorno (el símbolo de tierra) la matriz del qubit queda solo con su diagonal: se perdieron las coherencias. Es el mismo estado mixto que sale de aplicar $Z$ con probabilidad $1/2$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-diagrama-2))

Hacer este cálculo con un entorno de verdad es imposible, así que se resume en una fórmula que solo habla del qubit. Un **canal cuántico** (*quantum channel*) es una transformación $\mathcal{E}$ de matrices de densidad que se puede escribir con **operadores de Kraus** (*Kraus operators*) $K_k$:

$$
\mathcal{E}(\rho) = \sum_k K_k\,\rho\,K_k^\dagger, \qquad \sum_k K_k^\dagger K_k = I.
$$

La condición de la derecha garantiza que la traza se conserve (la probabilidad total sigue siendo 1). Una unitaria es el caso de un solo operador, $K = U$. El ejemplo de la CNOT tiene dos: $K_0 = |0\rangle\langle0|$ y $K_1 = |1\rangle\langle1|$, que dan la diagonal de $\rho$: $\rho \mapsto K_0\rho K_0 + K_1\rho K_1$. La suma tiene una lectura probabilista: cada $K_k$ es un «salto» posible, y ocurre con probabilidad $\operatorname{Tr}(K_k\rho K_k^\dagger)$. Así los simuladores como Qiskit Aer representan el ruido: una lista de operaciones, cada una con su probabilidad. Los operadores de Kraus no son únicos (se pueden mezclar entre sí) y toda unitaria sobre qubit y entorno produce un canal así (es el teorema de Stinespring: el ruido se puede ver siempre como una evolución unitaria de qubit más entorno de la que solo se mira el qubit).

## Inversión de bit, inversión de fase, despolarización y amortiguamiento

Cuatro canales cubren casi todo lo que se necesita. Los tres primeros son **mezclas de Paulis**: con probabilidad $p$ pasa algo y con $1 - p$ no pasa nada. El cuarto cambia de naturaleza.

| Canal | Operadores de Kraus | Efecto en (x, y, z) |
|---|---|---|
| **Inversión de bit** (*bit flip*) | K₀ = √(1−p) I, K₁ = √p X | (x, (1−2p) y, (1−2p) z) |
| **Inversión de fase** (*phase flip*) | K₀ = √(1−p) I, K₁ = √p Z | ((1−2p) x, (1−2p) y, z) |
| **Despolarización** (*depolarizing*) | √(1−3p/4) I, √(p/4) X, √(p/4) Y, √(p/4) Z | (1−p)·(x, y, z) |
| **Amortiguamiento de amplitud** (*amplitude damping*) | K₀ = diag(1, √(1−γ)), K₁ con √γ en la esquina superior derecha y ceros en el resto | (√(1−γ) x, √(1−γ) y, γ + (1−γ) z) |

- **Inversión de bit**: con probabilidad $p$ el qubit cambia $|0\rangle \leftrightarrow |1\rangle$. Con $p = 1/2$ solo sobrevive el eje $x$ (queda una mezcla de $|+\rangle$ y $|-\rangle$).
- **Inversión de fase**: con probabilidad $p$ se aplica $Z$, que cambia el signo de $|1\rangle$. No toca las poblaciones, solo la fase: con $p = 1/2$ solo sobrevive el eje $z$ y desaparece toda la interferencia. Es el canal del ejemplo de la CNOT. **El desfase (*dephasing*) es lo mismo con otro nombre**, y en los chips reales es el error más frecuente.
- **Despolarización**: con probabilidad $p$ el estado se reemplaza por $I/2$ (la fórmula está debajo de la lista). Equivale a aplicar $X$, $Y$ o $Z$ cada una con probabilidad $p/4$. Es la convención de todo el curso, y la de `depolarizing_error` de Qiskit: **la bola entera se encoge por $1-p$ sin deformarse**. Se usa como «ruido genérico» cuando no se sabe de qué tipo es.
- **Amortiguamiento de amplitud**: $|1\rangle$ decae a $|0\rangle$ con probabilidad $\gamma$ (como un átomo excitado que emite un fotón). Es el único de los cuatro que **no deja fijo el centro**: el punto $I/2$ se desplaza hacia $z = \gamma$, porque el entorno está «frío» y se lleva energía. Por eso lo estudia aparte la sección siguiente.

La despolarización en una línea, con la identidad que explica por qué equivale a aplicar los tres Paulis (vale para toda $\rho$ de un qubit):

$$
\rho \mapsto (1-p)\,\rho + p\,\frac{I}{2}, \qquad \rho + X\rho X + Y\rho Y + Z\rho Z = 2I.
$$

*Diagrama: **Cuatro canales, cuatro deformaciones de la bola.** Corte del plano $x$–$z$ con los valores de cada panel: inversión de bit con $p = 0{,}3$ (la bola se aplasta a lo largo de $z$ por $1 - 2p = 0{,}4$), inversión de fase con $p = 0{,}3$ (se aplasta a lo largo de $x$), despolarización con $p = 0{,}3$ (el círculo entero se encoge a radio $0{,}7$) y amortiguamiento con $\gamma = 0{,}5$ (se aplasta en $x$ por $\sqrt{1-\gamma} = 0{,}71$ y se corre hacia $|0\rangle$). La circunferencia punteada es la bola original.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-diagrama-3))

> **Laboratorio interactivo: Sube el ruido despolarizante y mira el punto de Bloch hundirse hacia el centro**
>
> Parte del estado del capítulo 2, $\theta = \pi/3$ y $\varphi = \pi/4$ (con $P(0) = 0{,}75$), y aplícale un canal. Con el despolarizante y $p = 0{,}3$ el punto se encoge a $|\vec r| = 0{,}7$ y la pureza baja a $0{,}745$; con $p = 1$ llega al centro. Cambia de canal para ver cómo se aplasta la bola en cada caso, súbele el número de veces que se aplica y prueba la última opción: la relajación con $T_1 = 100\ \mu\mathrm{s}$ y $T_2 = 80\ \mu\mathrm{s}$ según el tiempo transcurrido. El trazo punteado dibuja el camino del punto.
>
> El punto parte del estado puro del capítulo 2 (sobre la superficie). Cada canal lo mueve por dentro de la bola: el despolarizante lo encoge sin deformar, la inversión de bit aplasta los ejes y y z, la de fase los ejes x e y, el amortiguamiento aplasta x e y y lo empuja hacia |0⟩, y la última opción usa el tiempo en microsegundos en lugar de una probabilidad. El trazo punteado es el camino que recorre al subir el control principal desde 0.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-lab-1

## Decoherencia: los tiempos T1 y T2

Los canales de la sección anterior eran instantáneos. En un chip el ruido es un **proceso continuo en el tiempo**, y los fabricantes lo resumen con dos números, que se miden por separado:

- El tiempo $T_1$, de **relajación** (*relaxation*), es el del amortiguamiento de amplitud: si preparas $|1\rangle$ y esperas, la probabilidad de seguir en $|1\rangle$ decae como $e^{-t/T_1}$. Equivale a $\gamma(t) = 1 - e^{-t/T_1}$. Es la pérdida de energía.
- El tiempo $T_2$, de **coherencia** o **desfase** (*dephasing*), es el de las coherencias: los números de fuera de la diagonal decaen como $e^{-t/T_2}$. Un qubit en $|+\rangle$ pierde su fase.

Relajarse también destruye coherencia, así que $T_2$ no puede ser mayor que $2T_1$, y se descompone en dos efectos: $1/T_2 = 1/(2T_1) + 1/T_\varphi$, donde $T_\varphi$ es el tiempo del desfase puro. Con los tiempos de juguete del curso, $T_1 = 100\ \mu\mathrm{s}$ y $T_2 = 80\ \mu\mathrm{s}$, resulta $1/T_\varphi = 1/80 - 1/200 = 3/400$ y $T_\varphi \approx 133\ \mu\mathrm{s}$. En la esfera de Bloch, después de un tiempo $t$ de espera libre, el estado $(x_0, y_0, z_0)$ pasa a

$$
x,\ y\ \longrightarrow\ x_0\,e^{-t/T_2},\ \ y_0\,e^{-t/T_2}, \qquad z\ \longrightarrow\ 1 + (z_0 - 1)\,e^{-t/T_1}.
$$

Los ejes $x$ e $y$ se encogen con $T_2$, y $z$ se arrastra hacia $+1$ ($|0\rangle$, el estado de menor energía) con $T_1$. Con $t = 10\ \mu\mathrm{s}$ un qubit en $|+\rangle$ conserva una coordenada $x$ de 0,8825 (es $e^{-10/80}$) y uno en $|1\rangle$ tiene $z$ igual a $-0{,}8097$: en $10\ \mu\mathrm{s}$ perdió el 12 % de su fase y el 10 % de su energía. El Lab 1 de arriba lo calcula.

*Diagrama: **Dos relojes, T1 y T2.** Curvas de $e^{-t/T_1}$ (energía, azul) con $T_1 = 100\ \mu\mathrm{s}$ y de $e^{-t/T_2}$ (coherencia, rojo) con $T_2 = 80\ \mu\mathrm{s}$, hasta $300\ \mu\mathrm{s}$. En $t = T$ cada curva vale $1/e \approx 0{,}37$. La coherencia cae más rápido que la energía porque aquí $T_2 = 80\ \mu\mathrm{s} < T_1 = 100\ \mu\mathrm{s}$: el desfase puro suma su parte a la relajación. La relación $T_2 \le 2T_1$ es solo una cota superior, que no obliga a que $T_2$ sea la mitad de nada.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-diagrama-4))

Estos tiempos fijan el **presupuesto de un cálculo**. Si una compuerta de dos qubits dura $0{,}5\ \mu\mathrm{s}$ (cifra de juguete) y $T_2$ es $80\ \mu\mathrm{s}$, caben unas 160 compuertas antes de perder la fase, y eso suponiendo que no hay otros errores. El desfase tiene un truco: la parte **reversible** (la que viene de un campo magnético lento y constante) se deshace con un **eco** (*Hahn echo*), que aplica un $X$ a mitad del tiempo y lo invierte todo. Por eso se distingue $T_2^*$, el desfase sin eco, de $T_2$, el que se mide con él (la técnica general, que alarga la vida del estado con secuencias de pulsos que invierten el campo una y otra vez, se llama desacoplamiento dinámico).

### Práctica (en la terminal): Aplica canales de ruido a un qubit con NumPy y mira el vector de Bloch, la pureza y el efecto de $T_1$

Necesitas la carpeta `cuantica` con su entorno virtual y NumPy (si vienes de los capítulos anteriores ya los tienes; si no, créalos como en el [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html)). En la carpeta `cuantica`, crea `ruido.py` con este contenido:

```
import numpy as np

I = np.eye(2, dtype=complex)
X = np.array([[0, 1], [1, 0]], dtype=complex)
Y = np.array([[0, -1j], [1j, 0]])
Z = np.array([[1, 0], [0, -1]], dtype=complex)

def canal(rho, kraus):
    """rho -> suma de K rho K^dagger."""
    return sum(K @ rho @ K.conj().T for K in kraus)

def despolarizante(p):
    return [np.sqrt(1 - 3 * p / 4) * I, np.sqrt(p / 4) * X, np.sqrt(p / 4) * Y, np.sqrt(p / 4) * Z]

def amortiguamiento(g):
    return [np.array([[1, 0], [0, np.sqrt(1 - g)]], dtype=complex),
            np.array([[0, np.sqrt(g)], [0, 0]], dtype=complex)]

def bloch(rho):
    return np.array([np.trace(rho @ P).real for P in (X, Y, Z)])

def pureza(rho):
    return np.trace(rho @ rho).real

# El estado del capítulo 2: theta = pi/3, phi = pi/4 (P(0) = 0,75)
theta, phi = np.pi / 3, np.pi / 4
psi = np.array([np.cos(theta / 2), np.exp(1j * phi) * np.sin(theta / 2)])
rho0 = np.outer(psi, psi.conj())
print("Bloch inicial:", bloch(rho0).round(4), " pureza:", round(pureza(rho0), 4))

for nombre, ks in [("despolarizante", despolarizante(0.3)), ("amortiguamiento", amortiguamiento(0.3))]:
    print(nombre, "suma K^dag K = I:", np.allclose(sum(K.conj().T @ K for K in ks), I))

print("\ndespolarizante: el vector de Bloch se encoge por (1 - p)")
for p in (0, 0.1, 0.3, 0.5, 1.0):
    rho = canal(rho0, despolarizante(p))
    r = bloch(rho)
    print(f"p = {p:3.1f}  r = {r.round(4)}  |r| = {np.linalg.norm(r):.4f}  pureza = {pureza(rho):.4f}")

print("\namortiguamiento de amplitud con T1 = 100 us: gamma = 1 - exp(-t/T1)")
T1 = 100.0
for t in (0, 10, 50, 100, 300):
    g = 1 - np.exp(-t / T1)
    print(f"t = {t:3d} us  gamma = {g:.4f}  r = {bloch(canal(rho0, amortiguamiento(g))).round(4)}")

print("\nComponer despolarizantes multiplica los factores (1 - p): tres veces p = 0,1 encogen por 0,9^3")
rho = rho0
for _ in range(3):
    rho = canal(rho, despolarizante(0.1))
print("3 veces p = 0,1:", np.linalg.norm(bloch(rho)).round(4), " frente a 0,9^3 =", round(0.9 ** 3, 4))
```

Ejecútalo con el entorno virtual activo:

```
# Windows (PowerShell)
cd $HOME\cuantica
.venv\Scripts\Activate.ps1
python ruido.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 ruido.py
```

Qué observar: el estado inicial sale en $(0{,}6124;\ 0{,}6124;\ 0{,}5)$ con pureza 1. Con la despolarización, $|\vec r|$ vale $0{,}9$, $0{,}7$, $0{,}5$ y $0$, es decir $1 - p$, y la pureza $(1 + |\vec r|^2)/2$ baja de $1$ a $0{,}745$ con $p = 0{,}3$ y a $0{,}5$ con $p = 1$. Con el amortiguamiento, $x$ e $y$ se encogen y $z$ **sube** hacia 1 (con $t = 300\ \mu\mathrm{s}$ vale $0{,}975$): el estado no va al centro sino al polo norte. Prueba otros $\theta$ y $\varphi$ y mira que el factor $1 - p$ no cambia.

## Fidelidad y errores de compuerta y de lectura

¿Cómo se dice cuánto se parece un estado ruidoso al deseado? Con la **fidelidad** (*fidelity*). Para un estado ideal puro $|\psi\rangle$ y uno real $\rho$ es $F = \langle\psi|\rho|\psi\rangle$: la probabilidad de que $\rho$ pase una prueba de ser $|\psi\rangle$. En la bola de Bloch, con $\hat r$ el punto ideal, vale

$$
F = \frac{1 + \vec r\cdot\hat r}{2}:
$$

sobre la superficie y en su sitio vale 1; en el centro, $1/2$. La definición general para dos mezclas es

$$
F(\rho,\sigma) = \Bigl(\operatorname{Tr}\bigl(\rho^{1/2}\,\sigma\,\rho^{1/2}\bigr)^{1/2}\Bigr)^2.
$$

Para una compuerta se promedia sobre todos los estados de entrada, y el **error de compuerta** (*gate error*) es $\varepsilon = 1 - F_{\text{prom}}$. Con un canal despolarizante de parámetro $p$ sobre un qubit, $F = 1 - p/2$; sobre dos qubits, $F = 1 - 3p/4$. El parámetro $p$ no es la tasa de error que se publica: **$p = 1\,\%$ en una compuerta de un qubit es un error de $0{,}5\,\%$**, y el parámetro $p_2 = 0{,}5\,\%$ en una de dos es un error de compuerta de $0{,}375\,\%$. Se mide con el **benchmarking aleatorizado** (*randomized benchmarking*): secuencias largas de compuertas al azar cuyo resultado se conoce y cuya fidelidad cae con el largo de forma exponencial; de la pendiente sale el error por compuerta, sin que cuenten los errores de preparar y medir.

Los errores **se multiplican**, no se suman: un circuito con $G$ compuertas, cada una con error $\varepsilon$, conserva una fidelidad de aproximadamente $(1 - \varepsilon)^G \approx e^{-\varepsilon G}$. Con un error de compuerta $\varepsilon = 0{,}5\,\%$ (un parámetro $p_2 = 0{,}67\,\%$ en dos qubits; no lo confundas con el $p_2 = 0{,}5\,\%$ de Grover más abajo, cuyo error de compuerta es $0{,}375\,\%$):

| Compuertas G | 10 | 50 | 100 | 138 | 500 | 1000 |
|---|---|---|---|---|---|---|
| Fidelidad (1 − ε)^G, con ε = 0,005 | 0,951 | 0,778 | 0,606 | 0,501 | 0,082 | 0,007 |

Con un error de compuerta de 0,5 % la fidelidad se reduce a la mitad en $G \approx 138$ compuertas, y con mil compuertas queda menos del 1 %. Esa es una cota dura sobre la **profundidad útil** de un circuito sin corrección de errores.

*Diagrama: **El error se acumula.** Fidelidad de un circuito de $G$ compuertas con un error de $0{,}5\,\%$ por compuerta, en escala logarítmica para $G$. La curva cruza $1/2$ cerca de $G = 138$. La línea punteada marca $0{,}5$ y los puntos, los valores de la tabla.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-diagrama-5))

Hay un tercer error, el de la **lectura** (*readout error*): al medir, el aparato se equivoca. Se resume en una **matriz de confusión** (*confusion matrix*), una tabla 2 × 2 de lo que se lee frente a lo que había: $e_0 = P(\text{leer }1\mid\text{estado }0)$ y $e_1 = P(\text{leer }0\mid\text{estado }1)$. Suelen ser de entre uno y unos pocos por ciento, y $e_1 > e_0$ porque, mientras dura la lectura, $|1\rangle$ puede decaer a $|0\rangle$ ($T_1$ otra vez). Como la matriz se conoce, se **mitiga** (es la **mitigación de errores**, *error mitigation*: corregir por software el resultado medido, sin códigos de corrección) invirtiéndola sobre el histograma, a costa de más tiros y de amplificar el ruido estadístico.

Con todo esto se puede predecir un resultado. El Grover de tres qubits del capítulo 7 (marcado $|101\rangle$ y dos iteraciones) cuesta, en el laboratorio de abajo, 83 compuertas: 24 CNOT y 59 de un qubit. Con el parámetro $p_2 = 0{,}5\,\%$ (error de compuerta $0{,}375\,\%$) en las de dos qubits y $p_1 = p_2/10$ (error de compuerta $0{,}025\,\%$) en las de uno, la regla del producto da

$$
(1 - 0{,}00375)^{24}\,(1 - 0{,}00025)^{59} \approx 0{,}90.
$$

El cálculo exacto da $P(|101\rangle) = 0{,}8454$ frente a $0{,}9453$ sin ruido: un cociente de $0{,}894$, muy cerca de la regla.

> **Laboratorio interactivo: El circuito de Grover con ruido: aumenta la tasa de error y mira desaparecer la ventaja**
>
> Corre el Grover de 3 qubits con el marcado $|101\rangle$ (cada compuerta va seguida de ruido despolarizante: $p_2$ en las de dos qubits y $p_2/10$ en las de uno). Sin ruido, dos iteraciones dan $0{,}9453$. Mueve $p_2$ y las iteraciones: con $p_2 = 0{,}5\,\%$ la probabilidad baja a $0{,}8454$; la línea de $0{,}375$ es lo que logra un algoritmo clásico con las mismas dos consultas, y Grover deja de ganarle cerca de $p_2 = 4{,}5\,\%$. El histograma de 1000 tiros usa la semilla fija del curso.
>
> Simulación exacta de la matriz de densidad de 3 qubits (8 × 8). El circuito es el del capítulo 7 con H, X, T, T† y CNOT: cada CCZ cuesta 6 CNOT y 7 compuertas T. Después de cada compuerta hay ruido despolarizante, ρ → (1 − p)ρ + p · I/2^m, con p = p₂ si la compuerta toca dos qubits y p = p₂/10 si toca uno (el parámetro p no es el error de compuerta: el error medio es 3p/4 en dos qubits). La línea del algoritmo clásico es la probabilidad de acertar con k consultas al oráculo y luego adivinar entre las restantes: (k + 1)/8.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html#10-lab-2

### Práctica (en la terminal): Corre Grover en `AerSimulator` con un `NoiseModel` despolarizante y compara con el resultado sin ruido

Parte de la misma idea que el `grover.py` del [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html), pero no es el mismo programa: el modelo de ruido actúa sobre compuertas base (`h`, `x`, `t`, `tdg`, `cx`), así que aquí la CCZ (el Z controlado por otros dos qubits: cambia el signo solo si los tres valen 1) se descompone en 6 CNOT y 7 compuertas T/T†. El archivo de abajo trae el circuito completo (no hace falta tener el del capítulo 7). Necesitas Qiskit y Aer en el entorno virtual de la carpeta `cuantica`: `pip install qiskit qiskit-aer`. Crea `grover_ruido.py`:

```
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit_aer.noise import NoiseModel, depolarizing_error

MARCADO = "101"          # |101>: q0 = 1, q1 = 0, q2 = 1 (es palíndromo: no depende del orden de bits)
BASE = ["h", "x", "t", "tdg", "cx"]

def ccz(qc, a, b, c):
    """Fase -1 solo si a, b y c valen 1: 6 CNOT + 7 T/T-dagger."""
    qc.cx(b, c); qc.tdg(c); qc.cx(a, c); qc.t(c)
    qc.cx(b, c); qc.tdg(c); qc.cx(a, c)
    qc.t(b); qc.t(c); qc.cx(a, b); qc.t(a); qc.tdg(b); qc.cx(a, b)

def grover(iteraciones):
    qc = QuantumCircuit(3, 3)
    qc.h([0, 1, 2])
    for _ in range(iteraciones):
        qc.x(1); ccz(qc, 0, 1, 2); qc.x(1)                       # oráculo: marca |101>
        qc.h([0, 1, 2]); qc.x([0, 1, 2]); ccz(qc, 0, 1, 2); qc.x([0, 1, 2]); qc.h([0, 1, 2])  # difusión
    qc.measure([0, 1, 2], [0, 1, 2])
    return qc

def modelo_de_ruido(p2):
    """Despolarizante: p2 en las compuertas de dos qubits y p2/10 en las de uno."""
    nm = NoiseModel(basis_gates=BASE)
    nm.add_all_qubit_quantum_error(depolarizing_error(p2 / 10, 1), ["h", "x", "t", "tdg"])
    nm.add_all_qubit_quantum_error(depolarizing_error(p2, 2), ["cx"])
    return nm

def correr(iteraciones, p2, tiros=1000):
    qc = transpile(grover(iteraciones), basis_gates=BASE, optimization_level=0)
    sim = AerSimulator(noise_model=modelo_de_ruido(p2)) if p2 > 0 else AerSimulator()
    return qc, sim.run(qc, shots=tiros, seed_simulator=42).result().get_counts()

if __name__ == "__main__":
    qc, _ = correr(2, 0)
    print("Compuertas:", dict(qc.count_ops()), "profundidad:", qc.depth())
    print("iteraciones  error p2    aciertos de 1000 (|101>)")
    for k in (1, 2, 3):
        for p2 in (0, 0.005, 0.02, 0.05):
            _, cuentas = correr(k, p2)
            print(f"{k:11d}  {p2:8.3f}   {cuentas.get(MARCADO, 0):4d}")
    _, c = correr(2, 0.005)
    print("Histograma con k = 2 y p2 = 0,005:", dict(sorted(c.items())))
```

Ejecútalo:

```
# Windows (PowerShell)
cd $HOME\cuantica
.venv\Scripts\Activate.ps1
python grover_ruido.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 grover_ruido.py
```

Qué observar: con dos iteraciones y sin ruido salen unos 960 aciertos de 1000 (la probabilidad exacta es $0{,}9453$, y con 1000 tiros baila unos $\pm 10$); con $p_2 = 0{,}5\,\%$ bajan a unos 870, con $2\,\%$ a unos 630 y con $5\,\%$ a unos 360 (cerca de lo que logra adivinar con dos consultas, $0{,}375$). Con tres iteraciones el algoritmo ya se pasó del óptimo (0,3301 sin ruido): más iteraciones no ayudan. Los números exactos pueden diferir unos tiros según la versión de Qiskit Aer. Después, con `p2 = 0.005`, agrega a `modelo_de_ruido` un error de lectura del 2 % antes de devolver `nm`:

```
from qiskit_aer.noise import ReadoutError
nm.add_all_qubit_readout_error(ReadoutError([[0.98, 0.02], [0.02, 0.98]]))
```

Los aciertos bajan de unos 870 a unos 820: cada qubit medido aporta su parte del error.

> **En la práctica.** Los fabricantes publican, para cada chip, una tabla con los $T_1$ y $T_2$ de cada qubit, su error de lectura y el error de cada compuerta de uno y de dos qubits, y la actualizan con regularidad porque los valores se mueven. Los compiladores usan esa tabla para escoger **qué qubits físicos usar**, y los programadores la usan para construir un modelo de ruido como el de esta práctica antes de gastar tiempo de máquina. El capítulo 12 muestra cómo se elige esa asignación.

## La idea clave

El ruido convierte un estado puro en una mezcla: la matriz de densidad lo describe, la bola de Bloch lo dibuja (la distancia al centro es cuánto sabes) y los operadores de Kraus lo calculan, canal por canal. $T_1$ y $T_2$ le ponen reloj, y las fidelidades de compuerta y de lectura, presupuesto: con errores de $0{,}5\,\%$ un circuito pierde la mitad de su fidelidad en unas 138 compuertas. Cada compuerta y cada microsegundo cuentan, y los cálculos largos solo se salvan corrigiendo los errores, que es el tema del [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html).

## Pruébate

### Pruébate

- **¿En qué se diferencian $|+\rangle$ y una mezcla al 50 % de $|0\rangle$ y $|1\rangle$, si en la base $Z$ los dos dan 50 % y 50 %?**
  Respuesta: En las coherencias: $\rho_+$ tiene unos fuera de la diagonal y da $|+\rangle$ con certeza en la base $X$; la mezcla es $I/2$ y da 50 % y 50 % en toda base. Su pureza es 1 contra $1/2$, y en la bola de Bloch uno está en la superficie y el otro en el centro.
- **Un qubit tiene $\vec r = (0{,}3;\ 0;\ 0{,}4)$. ¿Cuánto valen su pureza y $P(0)$?**
  Respuesta: $|\vec r| = 0{,}5$, así que la pureza es $(1 + 0{,}25)/2 = 0{,}625$; y $P(0) = 0{,}7$ (por la fórmula $(1+z)/2$).
- **¿Por qué una mitad de un par de Bell es un estado mixto aunque el par sea puro?**
  Respuesta: Porque la traza parcial sobre la otra mitad deja $I/2$: toda la información del estado puro está en la correlación entre las dos mitades. Es lo que le pasa a un qubit que se entrelaza con su entorno.
- **¿Qué hace cada uno de los cuatro canales del capítulo con la bola de Bloch?**
  Respuesta: Inversión de bit: la aplasta en $y$ y $z$ por $1 - 2p$. Inversión de fase: la aplasta en $x$ y $y$ por $1 - 2p$. Despolarización: la encoge entera por $1 - p$. Amortiguamiento: aplasta $x$ y $y$ por $\sqrt{1-\gamma}$ y empuja hacia $|0\rangle$.
- **Con $T_1 = 100\ \mu\mathrm{s}$, ¿qué probabilidad hay de que un qubit preparado en $|1\rangle$ siga en $|1\rangle$ después de $50\ \mu\mathrm{s}$?**
  Respuesta: $e^{-50/100} = 0{,}6065$, un 60,7 %.
- **Una compuerta tiene un error del 1 %. ¿Cuántas compuertas seguidas conservan una fidelidad mayor que $1/2$?**
  Respuesta: $0{,}99^G > 1/2$ cuando $G < 69$ (sale de $\ln 0{,}5/\ln 0{,}99$): unas 69 compuertas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la mitigación de errores por extrapolación a ruido cero (*zero-noise extrapolation*) y cuándo deja de servir?
   Pista: busca «zero-noise extrapolation error mitigation quantum».
2. ¿Qué es la ecuación maestra de Lindblad y qué relación tiene con los operadores de Kraus?
   Pista: busca «Lindblad master equation quantum channel semigroup».
3. ¿Cómo se estima un canal o un estado a partir de mediciones (tomografía) y por qué el costo crece tan rápido con el número de qubits?
   Pista: busca «quantum process tomography gate set tomography scaling».
4. ¿Qué es el ruido no markoviano (con memoria) y por qué aplicar canales de Kraus uno tras otro no lo describe?
   Pista: busca «non-Markovian quantum noise memory kernel».
5. ¿Qué son la fuga (*leakage*) y la diafonía (*crosstalk*) y por qué un canal de Pauli no las describe?
   Pista: busca «transmon leakage crosstalk noise model».

## Para saber más

### Para saber más

- [Reliable Quantum Computers](https://arxiv.org/abs/quant-ph/9705031) · Preskill, 1997, el ruido y por qué se puede combatir
- [Qiskit Aer: modelos de ruido](https://qiskit.github.io/qiskit-aer/tutorials/3_building_noise_models.html) · cómo se construyen los modelos de ruido de la práctica
- [Quantum Computing in the NISQ era and beyond](https://arxiv.org/abs/1801.00862) · Preskill, 2018, por qué el ruido define la época actual
