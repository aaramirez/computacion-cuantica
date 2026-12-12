---
titulo: "El qubit, la esfera de Bloch y la medición"
curso: "Computación cuántica"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El qubit, la esfera de Bloch y la medición

*El capítulo 1 dejó una idea: un qubit guarda dos amplitudes complejas, y no solo sus tamaños sino también sus ángulos importan. Aquí se vuelve preciso. Se aprende la notación que usa toda la literatura (kets y bras), se cuenta cuánta información hay de verdad en un qubit (dos ángulos, no cuatro números), se dibuja en la esfera de Bloch y se estudia lo que pasa al medirlo: la regla de Born, el colapso y por qué una medición no deja leer lo que había adentro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: este capítulo agrega al simulador la esfera de Bloch y la medición con su histograma de 1000 tiros, y abre la carpeta `cuantica` de las prácticas, que los capítulos siguientes van llenando.*

## Notación de Dirac: kets, bras y producto interno

La **notación de Dirac** (*Dirac notation*, o *bra-ket*) es una forma corta de escribir álgebra lineal en $\mathbb{C}^2$ que usa toda la literatura cuántica. No agrega nada nuevo: son los vectores y los productos internos que ya conoces (el producto interno está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)), con otros símbolos.

Un **ket** (*ket*) es un vector columna y se escribe $|\psi\rangle$. Los dos kets más importantes son la **base computacional** (*computational basis*):

$$
|0\rangle = \begin{pmatrix}1\\0\end{pmatrix}, \qquad |1\rangle = \begin{pmatrix}0\\1\end{pmatrix}, \qquad |\psi\rangle = \alpha|0\rangle + \beta|1\rangle = \begin{pmatrix}\alpha\\\beta\end{pmatrix}.
$$

Un **bra** (*bra*) es el vector fila que se obtiene de un ket al trasponerlo y conjugarlo (cambiar cada número complejo por su conjugado). Se escribe $\langle\psi|$:

$$
\langle\psi| = |\psi\rangle^\dagger = \begin{pmatrix}\alpha^* & \beta^*\end{pmatrix}.
$$

El conjugado de $a + bi$ es $a - bi$. Un bra por un ket es un **producto interno** (*inner product*), un número complejo que se escribe $\langle\varphi|\psi\rangle$ y se calcula como un producto de fila por columna:

$$
\langle\varphi|\psi\rangle = \varphi_0^*\,\alpha + \varphi_1^*\,\beta.
$$

Los nombres vienen de la palabra inglesa *bracket* (corchete): bra, ket, y juntos $\langle\ \rangle$. Tres hechos con los que vas a calcular en todo el curso:

- $\langle 0|0\rangle = \langle 1|1\rangle = 1$ y $\langle 0|1\rangle = 0$: la base es **ortonormal** (*orthonormal*).
- $\langle\psi|\psi\rangle = |\alpha|^2 + |\beta|^2$: es la norma al cuadrado, y para un estado válido vale 1.
- $|\langle\varphi|\psi\rangle|^2$ es la **probabilidad** de obtener el estado $|\varphi\rangle$ cuando se mide $|\psi\rangle$ en una base que contiene a $|\varphi\rangle$ (la regla de Born, más abajo).

*Diagrama: **Ket, bra y producto interno.** El ket es una columna; el bra es la fila con las amplitudes conjugadas; el bra por el ket da un número complejo. Abajo, cuatro ejemplos que se repiten en todo el curso. El ket por el bra, $|0\rangle\langle 0|$, es otra cosa: una matriz, el proyector sobre $|0\rangle$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-diagrama-1))

Dos estados que usamos todo el tiempo son $|+\rangle = (|0\rangle + |1\rangle)/\sqrt2$ y $|-\rangle = (|0\rangle - |1\rangle)/\sqrt2$. Un ejemplo de cuenta: $\langle +|0\rangle = \tfrac1{\sqrt2}(1\cdot1 + 1\cdot0) = \tfrac1{\sqrt2}$, así que $|\langle +|0\rangle|^2 = \tfrac12$: medir $|0\rangle$ en la base $\{|+\rangle, |-\rangle\}$ da 50 % y 50 %. Y $\langle +|-\rangle = \tfrac12(1 - 1) = 0$: $|+\rangle$ y $|-\rangle$ también son ortogonales, y forman otra base.

## |0⟩, |1⟩ y la superposición α|0⟩ + β|1⟩ con |α|² + |β|² = 1

Un **qubit** es un sistema cuyo estado es un vector unitario de $\mathbb{C}^2$: $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$, con $\alpha, \beta \in \mathbb{C}$ y $|\alpha|^2 + |\beta|^2 = 1$. «Unitario» aquí quiere decir de norma 1. Los qubits reales son cualquier sistema con dos niveles que se puedan controlar: la polarización de un fotón, el espín de un electrón, dos niveles de energía de un circuito superconductor o de un ion (el [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html) los recorre). Lo que importa para el cálculo es el modelo matemático, y es siempre el mismo.

Con $\alpha = 1$ el estado es $|0\rangle$ y con $\beta = 1$ es $|1\rangle$. Con las dos amplitudes distintas de cero hay una **superposición** (*superposition*). Un ejemplo de normalización: si $\alpha = 0{,}6$, entonces $|\beta|^2 = 1 - 0{,}36 = 0{,}64$ y $|\beta| = 0{,}8$; la amplitud $\beta$ puede ser $0{,}8$, $-0{,}8$, $0{,}8i$ o cualquier $0{,}8\,e^{i\varphi}$. Las cuatro dan las mismas probabilidades al medir en la base computacional (36 % y 64 %) y son cuatro estados distintos. Esa diferencia, que no se ve en esa base, es la que ocupa las dos secciones siguientes.

> **Imagínalo así.** Una brújula apunta en una dirección fija. Si la describes con dos ejes (norte-sur y este-oeste), da dos números, sus componentes. Si giras los ejes, los números cambian y la brújula no. Un estado cuántico es esa flecha y una base es un par de ejes: «estar en superposición de $|0\rangle$ y $|1\rangle$» solo dice cómo se ve la flecha desde esos ejes. Desde los ejes $\{|+\rangle, |-\rangle\}$, el mismo estado $|0\rangle$ es una superposición $(|+\rangle + |-\rangle)/\sqrt2$. Superposición no es «estar en dos lugares»: es una flecha vista desde ejes que no son los suyos.

## Fase global y fase relativa: qué se puede observar

Una amplitud compleja se escribe $\alpha = |\alpha|\,e^{i\gamma}$, con módulo $|\alpha|$ y **fase** $\gamma$. Hay dos clases de fase, y solo una se puede observar.

La **fase global** (*global phase*) es un factor $e^{i\gamma}$ que multiplica a las dos amplitudes: $|\psi\rangle$ y $e^{i\gamma}|\psi\rangle$. Para cualquier medición que se haga, la probabilidad de un resultado es $|\langle\varphi|\psi\rangle|^2$, y

$$
|\langle\varphi|\,e^{i\gamma}\psi\rangle|^2 = |e^{i\gamma}|^2\,|\langle\varphi|\psi\rangle|^2 = |\langle\varphi|\psi\rangle|^2,
$$

porque $|e^{i\gamma}| = 1$. Ningún experimento distingue los dos estados: describen el mismo estado físico, y por eso un estado cuántico es un vector **salvo una fase global**.

La **fase relativa** (*relative phase*) es la diferencia de fase entre $\alpha$ y $\beta$. Esta sí cambia el estado. Mira $|\psi_\varphi\rangle = (|0\rangle + e^{i\varphi}|1\rangle)/\sqrt2$. En la base computacional da 50 % y 50 % sea cual sea $\varphi$. Pero en la base $\{|+\rangle, |-\rangle\}$:

$$
\langle +|\psi_\varphi\rangle = \frac{1 + e^{i\varphi}}{2}, \qquad P(+) = \left|\frac{1 + e^{i\varphi}}{2}\right|^2 = \frac{1 + \cos\varphi}{2}.
$$

Con $\varphi = 0$ da $P(+) = 1$ (el estado es $|+\rangle$); con $\varphi = \pi$, $P(+) = 0$ (es $|-\rangle$); con $\varphi = \pi/2$, $P(+) = 1/2$ (es $|{+i}\rangle = (|0\rangle + i|1\rangle)/\sqrt2$). Los cuatro estados $|+\rangle$, $|{+i}\rangle$, $|-\rangle$ y $|{-i}\rangle$ tienen todos 50 % y 50 % en la base $|0\rangle, |1\rangle$ y se distinguen por la fase relativa, que **solo se nota al medir en otra base**.

> **Imagínalo así.** Piensa en dos bailarines con relojes de pulsera. La fase global es que los dos relojes marquen otra hora a la vez: la coreografía se ve igual. La fase relativa es que uno vaya adelantado respecto del otro: eso cambia lo que ves cuando se cruzan. Lo único que cuenta es la diferencia entre ellos.

Con esto se puede contar la información de un qubit. Un vector de $\mathbb{C}^2$ tiene cuatro números reales (dos partes reales y dos imaginarias). La norma 1 quita uno; la fase global quita otro. Quedan **dos parámetros reales**, y son los dos ángulos de la sección siguiente.

*Diagrama: **Fase global y fase relativa.** Cada tarjeta muestra las dos amplitudes como flechas en el plano complejo (color = fase) y el punto del estado visto desde el polo norte. En la segunda, las dos flechas giran juntas (fase global): el punto no se mueve. En la tercera y la cuarta, la fase relativa entre $\beta$ y $\alpha$ es $90°$ y $180°$, y el punto se mueve al eje $y$ y al eje $-x$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-diagrama-3))

## La esfera de Bloch: dos ángulos para un qubit

Para dibujar un estado con dos parámetros reales hace falta una superficie, y la natural es una esfera. Usa la fase global para que $\alpha$ sea real y no negativa: $\alpha = \cos(\theta/2)$ con $\theta \in [0, \pi]$, y entonces $\beta = e^{i\varphi}\sin(\theta/2)$:

$$
|\psi\rangle = \cos\frac{\theta}{2}\,|0\rangle + e^{i\varphi}\sin\frac{\theta}{2}\,|1\rangle, \qquad \theta \in [0, \pi],\ \varphi \in [0, 2\pi).
$$

El punto de la **esfera de Bloch** (*Bloch sphere*) con ángulo $\theta$ medido desde el polo norte y ángulo $\varphi$ medido alrededor del eje $z$ es el estado. En coordenadas:

$$
x = \sin\theta\cos\varphi, \qquad y = \sin\theta\sin\varphi, \qquad z = \cos\theta.
$$

Con la convención del curso: $|0\rangle$ en el polo norte ($z = +1$) y $|1\rangle$ en el sur; $|+\rangle$ en $x = +1$ y $|-\rangle$ en $x = -1$; $|{+i}\rangle$ en $y = +1$ y $|{-i}\rangle$ en $y = -1$. Fíjate en dos cosas. Primero, que $|0\rangle$ y $|1\rangle$, que son ortogonales (forman 90° en $\mathbb{C}^2$), quedan en lados **opuestos** de la esfera; por eso el ángulo es $\theta/2$ en la fórmula. Estados ortogonales siempre son puntos antípodas. Segundo, que en los polos $\varphi$ no significa nada, porque todos los meridianos se juntan.

El ejemplo fijo de este curso es $\theta = \pi/3$ y $\varphi = \pi/4$:

$$
\alpha = \cos\frac{\pi}{6} = 0{,}866, \qquad \beta = e^{i\pi/4}\sin\frac{\pi}{6} = 0{,}354 + 0{,}354i,
$$

con $P(0) = |\alpha|^2 = 0{,}75$ y $P(1) = |\beta|^2 = 0{,}25$, y el punto en $(x, y, z) = (0{,}612;\ 0{,}612;\ 0{,}500)$. La coordenada $z$ es la diferencia $P(0) - P(1)$, y las otras dos son las diferencias análogas al medir en las bases $\{|+\rangle, |-\rangle\}$ y $\{|{+i}\rangle, |{-i}\rangle\}$.

*Diagrama: **La esfera de Bloch.** Es la misma proyección que usa el simulador del curso (azimut $-30°$, elevación $20°$): $|0\rangle$ arriba, $|1\rangle$ abajo, $|+\rangle$ hacia abajo a la izquierda y $|{+i}\rangle$ hacia la derecha. El estado de ejemplo está dibujado con sus dos ángulos: $\theta$ (azul, desde el polo norte) y $\varphi$ (rojo, alrededor del eje $z$). A la derecha, la fórmula y los ángulos de los seis estados conocidos.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-diagrama-2))

La esfera tiene un límite: solo representa **estados puros** (*pure states*), los que son un vector $|\psi\rangle$ y viven en su superficie. Cuando hay ruido el estado deja de ser un vector, y el punto se hunde hacia el interior: lo ve el [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html). Los capítulos 3 y 10 reutilizan esta misma esfera.

> **Laboratorio interactivo: Esfera de Bloch: mueve θ y φ y mira las amplitudes, las probabilidades y el punto en la esfera**
>
> Mueve $\theta$ de $0°$ a $180°$: las probabilidades pasan de $|0\rangle$ a $|1\rangle$ y el punto baja del polo norte al sur. Mueve $\varphi$: el punto gira alrededor del eje $z$ y las probabilidades en la base $|0\rangle, |1\rangle$ no cambian, solo el color de la segunda barra (la fase). Pulsa «Ejemplo del capítulo» para ver $\theta = 60°$, $\varphi = 45°$, $P(0) = 0{,}75$. Mueve la fase global $\gamma$: los números y los colores cambian, pero el punto no.
>
> El punto azul es el estado. La línea punteada azul es el ángulo θ (desde el polo norte |0⟩) y el arco rojo es φ (desde el eje x, hacia |+i⟩). Mueve θ: cambian las probabilidades. Mueve φ: solo gira el punto alrededor del eje z, y las probabilidades en la base |0⟩, |1⟩ no se enteran. Mueve γ: cambian los colores de las dos barras a la vez, pero el punto no se mueve: la fase global no se puede observar.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-lab-1

### Práctica (en el navegador): Compara en Quirk la esfera de Bloch con el estado del capítulo

En Quirk, $R_y(\theta)$ y $R_z(\varphi)$ son giros de la esfera (los define el [capítulo 3](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html)); aplicados a $|0\rangle$ llevan el punto a los ángulos que quieras.

1. Abre [este circuito](https://algassert.com/quirk#circuit={%22cols%22:[[{%22id%22:%22Ryft%22,%22arg%22:%22pi/3%22}],[{%22id%22:%22Rzft%22,%22arg%22:%22pi/4%22}]]}): $R_y(\pi/3)$ y después $R_z(\pi/4)$ sobre el primer cable (el que está arriba).
2. Mira el globo («Bloch sphere») que aparece a la derecha del cable de arriba: la flecha apunta a la zona de $x$ y $y$ positivos con $z$ positivo.
3. La burbuja de probabilidad dice 25,0 %: es la probabilidad de medir 1.
4. Mira las dos flechas del cuadro de amplitudes finales: una apunta hacia $-22{,}5°$ y la otra hacia $+22{,}5°$.
5. Cambia el argumento de $R_z$ (haz clic derecho sobre la compuerta y escribe otro ángulo) y mira qué se mueve.

**Qué observar:** $P(1) = 0{,}25$, el mismo valor de este capítulo, y el punto en $\theta = 60°$, $\varphi = 45°$. Las dos amplitudes de Quirk apuntan a $\mp 22{,}5°$ y no a $0°$ y $45°$, porque $R_z$ de Quirk multiplica por $e^{-i\varphi/2}$ y $e^{+i\varphi/2}$: es una fase global de $-22{,}5°$ más la fase relativa de $45°$. La **diferencia** entre las dos flechas sigue siendo $45°$. Cambiar el ángulo de $R_z$ cambia $\varphi$ y no cambia $P(1)$.

## La regla de Born y el colapso del estado

¿Qué pasa cuando se **mide** un qubit? El modelo tiene dos reglas, y juntas hacen la parte rara de la mecánica cuántica.

**La regla de Born** (*Born rule*, por Max Born): si mides $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ en la base computacional, obtienes el resultado $0$ con probabilidad $|\alpha|^2$ y el resultado $1$ con probabilidad $|\beta|^2$. Para el estado de ejemplo: 75 % y 25 %. En general, la probabilidad de obtener el estado $|\varphi\rangle$ de una base ortonormal es $|\langle\varphi|\psi\rangle|^2$.

**El colapso** (*collapse*): después de medir y obtener $0$, el estado **es** $|0\rangle$; después de obtener $1$, es $|1\rangle$. Medir otra vez en la misma base da el mismo resultado con probabilidad 1. Matemáticamente, la medición **proyecta**: si el resultado es 0, el estado pasa a ser $\dfrac{|0\rangle\langle0|\psi\rangle}{|\langle0|\psi\rangle|}$, es decir, a $|0\rangle$ (salvo fase global), y las dos matrices $|0\rangle\langle 0|$ y $|1\rangle\langle 1|$ se llaman **proyectores** (*projectors*).

> **Imagínalo así.** Un filtro polarizador de unas gafas de sol deja pasar la luz con cierta orientación. Un fotón con polarización inclinada $45°$ respecto del filtro pasa con probabilidad $50\,\%$; si pasa, sale con la orientación del filtro, no con la que traía. Medir es poner el filtro: la pregunta es «¿pasas o no?», la respuesta es al azar con la probabilidad de Born, y la respuesta deja al fotón en el estado que respondió. Para una orientación distinta basta girar el filtro (cambiar de base).

*Diagrama: **Medir.** El estado de ejemplo entra al medidor. Con probabilidad $|\alpha|^2 = 0{,}75$ sale 0 y el estado queda en $|0\rangle$; con probabilidad $|\beta|^2 = 0{,}25$ sale 1 y queda en $|1\rangle$. Se pierden $\alpha$, $\beta$ y $\varphi$: una medición entrega un solo bit.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-diagrama-4))

La regla de Born es una probabilidad, así que sus consecuencias se ven **repitiendo** el experimento con muchas copias idénticas del estado. Con 1000 mediciones del estado de ejemplo esperas unos 750 ceros y unos 250 unos, con una dispersión típica de $\sqrt{1000 \cdot 0{,}75 \cdot 0{,}25} \approx 14$: ver 743 o 757 en lugar de 750 es normal. Cada medición sola no dice nada sobre $\alpha$.

Que el resultado sea realmente aleatorio y no esté escondido en alguna variable que desconocemos es un hecho que se discute desde hace un siglo; el [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html) muestra con las desigualdades de Bell por qué las explicaciones más naturales por variables ocultas locales no funcionan.

### Práctica (en la terminal): Crea la carpeta de prácticas `cuantica` y calcula con NumPy el estado, la regla de Born y mil mediciones

Vas a abrir la carpeta `cuantica` con su propio entorno virtual (los capítulos siguientes la siguen llenando) y a escribir un programa corto de Python. Necesitas Python 3.10 o superior. Primero, la carpeta, el entorno virtual y NumPy (la biblioteca de álgebra lineal de Python); después, el archivo `qubit.py`:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\cuantica
Set-Location $HOME\cuantica
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install numpy
notepad qubit.py

# macOS y Linux
mkdir -p ~/cuantica
cd ~/cuantica
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy
nano qubit.py
```

Si PowerShell se niega a activar el entorno (política de ejecución), corre `Set-ExecutionPolicy -Scope Process RemoteSigned` en esa misma ventana y repite el paso. Pega este contenido en `qubit.py` y guarda (el texto no lleva tildes a propósito, para que cualquier editor lo guarde bien):

```
import numpy as np

# Un qubit es un vector de dos amplitudes complejas: [alfa, beta].
# El estado del capitulo: theta = pi/3 y phi = pi/4 (esfera de Bloch).
theta, phi = np.pi / 3, np.pi / 4
psi = np.array([np.cos(theta / 2), np.exp(1j * phi) * np.sin(theta / 2)])
print("estado:", np.round(psi, 4))
print("norma:", np.round(np.vdot(psi, psi).real, 4))

# Regla de Born: la probabilidad es el modulo al cuadrado de la amplitud.
p = np.abs(psi) ** 2
print("P(0), P(1):", np.round(p, 4))

# Mil mediciones con semilla fija.
rng = np.random.default_rng(42)
tiros = rng.choice([0, 1], size=1000, p=p)
print("ceros y unos:", np.bincount(tiros, minlength=2))

# La fase global no se ve: multiplicar por e^(i*0,7) deja iguales las probabilidades.
otro = np.exp(0.7j) * psi
print("con otra fase global:", np.round(np.abs(otro) ** 2, 4))

# Medir en la base |+>, |->: el producto interno <+|psi> da la amplitud.
mas = np.array([1, 1]) / np.sqrt(2)
menos = np.array([1, -1]) / np.sqrt(2)
p_mas = abs(np.vdot(mas, psi)) ** 2
p_menos = abs(np.vdot(menos, psi)) ** 2
print("P(+), P(-):", round(p_mas, 4), round(p_menos, 4))

# Vector de Bloch: (x, y, z) = (<X>, <Y>, <Z>).
X = np.array([[0, 1], [1, 0]])
Y = np.array([[0, -1j], [1j, 0]])
Z = np.array([[1, 0], [0, -1]])
bloch = [np.vdot(psi, M @ psi).real for M in (X, Y, Z)]
print("Bloch (x, y, z):", np.round(bloch, 4))
```

Y ejecútalo:

```
# Windows (PowerShell)
python qubit.py

# macOS y Linux
python qubit.py
```

**Qué observar:** el programa imprime `estado: [0.866 +0.j 0.3536+0.3536j]` (las amplitudes $\alpha$ y $\beta$ del capítulo), `norma: 1.0`, `P(0), P(1): [0.75 0.25]`, y para las mil mediciones `ceros y unos: [743 257]` (con NumPy 2 y la semilla 42; con otra versión pueden variar unos pocos, pero el orden de magnitud es el mismo: unos 750 y unos 250, como predice Born). Con otra fase global, las probabilidades no cambian. En la base $\{|+\rangle, |-\rangle\}$ salen $0{,}8062$ y $0{,}1938$: distinto de $0{,}75$ y $0{,}25$, porque el mismo estado se ve distinto desde otros ejes. El vector de Bloch es $(0{,}6124;\ 0{,}6124;\ 0{,}5)$, el punto de la esfera. Cambia `theta` y `phi` y vuelve a ejecutar.

## Medir en otras bases: |+⟩, |−⟩ y el protocolo BB84 en una línea (a fondo en Criptografía)

Una base ortonormal de $\mathbb{C}^2$ es cualquier par de estados ortogonales, y se puede medir en cualquiera. Las tres bases más usadas son:

- la base **Z**, $\{|0\rangle, |1\rangle\}$, los polos norte y sur;
- la base **X**, $\{|+\rangle, |-\rangle\}$, el eje $x$;
- la base **Y**, $\{|{+i}\rangle, |{-i}\rangle\}$, el eje $y$.

En todas se aplica la regla de Born. Hay una fórmula geométrica que las reúne: si el estado es el punto $\vec r = (x, y, z)$ de la esfera, medir a lo largo de un eje $\hat n$ da el primer resultado con probabilidad

$$
P(+\hat n) = \frac{1 + \vec r\cdot\hat n}{2}.
$$

En el eje $z$ da $(1 + z)/2 = \cos^2(\theta/2)$, la fórmula de Born de antes. Para el estado de ejemplo: $P(0) = (1 + 0{,}5)/2 = 0{,}75$; $P(+) = (1 + 0{,}612)/2 = 0{,}8062$; $P({+i}) = (1 + 0{,}612)/2 = 0{,}8062$. Los dos últimos coinciden porque $x = y$ en este estado. Un estado que da certeza en una base (el punto en el eje) da 50 % y 50 % en las otras dos: $|0\rangle$ es seguro en Z y azaroso en X e Y.

¿Cómo se mide en otra base en un circuito, si el aparato solo sabe medir en Z? Se **cambia de base antes de medir**: para medir en X se aplica una compuerta $H$ y luego se mide en Z (el [capítulo 3](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html) explica por qué: $H$ gira el eje $x$ al eje $z$); para medir en Y, se aplica $S^\dagger$ y después $H$.

La idea de **BB84**, el protocolo de Bennett y Brassard (1984), cabe en una línea con lo que ya sabes. **Alicia** envía un qubit en uno de cuatro estados, $|0\rangle$, $|1\rangle$, $|+\rangle$ o $|-\rangle$, según dos bits secretos (qué bit y qué base). **Beto** mide en Z o en X al azar. Si usó la misma base, lee el bit de Alicia sin error; si usó otra, obtiene un resultado al azar, 50 % y 50 %. **Eva**, que escucha la línea, tiene que medir en alguna base y, si se equivoca, **altera** el estado y deja un rastro que Alicia y Beto pueden detectar comparando una muestra. Todo el protocolo, con su análisis de errores y su laboratorio, está en [Criptografía, cap. 12](https://aaramirez.github.io/criptografia/12-poscuantica.html).

*Diagrama: **Un mismo estado, dos bases.** Probabilidades al medir los cuatro estados de BB84 en la base Z y en la base X. El estado que es un polo de la base da 100 % y 0 %; en la otra base da 50 % y 50 %. A la derecha, BB84 resumido.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-diagrama-5))

> **Laboratorio interactivo: Mide mil veces: elige la base y mira cómo el histograma se acerca a la regla de Born**
>
> Elige la base (Z, X o Y) y pulsa «Medir 1000 veces»: el histograma muestra los conteos y la línea discontinua marca lo que predice Born. Con $\theta = 60°$ y $\varphi = 45°$ la base Z da 757 y 243 (con la semilla fija del simulador) frente a 75 % y 25 %; la base X da 797 y 203 frente a 80,6 % y 19,4 %. Pulsa «Una medición» para medir de verdad una vez: el estado colapsa y la esfera salta a un polo del eje. Mídelo otra vez en la misma base y sale siempre lo mismo; cambia de base y vuelve el azar. Mueve $\theta$ o $\varphi$ y mira cómo se mueve la predicción.
>
> «Medir 1000 veces» prepara el estado desde cero cada vez, mide y repite (semilla fija: siempre los mismos conteos). «Una medición» sí colapsa el estado: la esfera salta a un polo del eje elegido, y medir otra vez en la misma base da siempre lo mismo; cambia de base y vuelve el azar. Con el estado por defecto (θ = 60°, φ = 45°) la base Z da 75 % y 25 %, y las bases X e Y, 80,6 % y 19,4 %.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html#02-lab-2

## Lo que no se puede: leer las amplitudes y clonar un estado desconocido

El modelo del qubit tiene dos límites que estructuran todo el campo.

**No se pueden leer las amplitudes.** El estado de un qubit son dos números complejos, pero una medición entrega **un bit**. Una sola medición de $|\psi\rangle$ no te dice $\alpha$ ni $\beta$, ni siquiera sus módulos. Para estimarlos hay que preparar el estado muchas veces y medir muchas veces: con $N$ copias la incertidumbre de la probabilidad estimada baja como $1/\sqrt N$, así que para sacar tres cifras hay que repetir del orden de un millón de veces. Para reconstruir el punto de la esfera completo hay que medir en las tres bases X, Y y Z con muchas copias de cada una: es la **tomografía** (*quantum state tomography*). Con $n$ qubits la cantidad de números crece como $4^n$, y la tomografía se vuelve inviable muy pronto.

**No se puede clonar un estado desconocido.** Un computador clásico copia un bit sin esfuerzo: es lo que hace `a = b`. Para un qubit en un estado $|\psi\rangle$ **que no conoces**, no existe ninguna operación que produzca dos copias de $|\psi\rangle$. Es el **teorema de no clonación** (*no-cloning theorem*), de Wootters y Zurek y, de forma independiente, de Dieks, ambos de 1982. La idea de la demostración cabe en un párrafo. Una operación cuántica es lineal. Supón una máquina que, al recibir un qubit y un qubit en blanco, copiara: $|0\rangle|0\rangle \mapsto |0\rangle|0\rangle$ y $|1\rangle|0\rangle \mapsto |1\rangle|1\rangle$. Aplicada a $|+\rangle|0\rangle = (|0\rangle + |1\rangle)|0\rangle/\sqrt2$, la linealidad da $(|00\rangle + |11\rangle)/\sqrt2$, un estado distinto de la copia ideal $|+\rangle|+\rangle = (|00\rangle + |01\rangle + |10\rangle + |11\rangle)/2$ (con la notación $|01\rangle = |0\rangle \otimes |1\rangle$, que el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html) explica). La demostración completa y general, con el producto interno, está en el [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html).

Qué sí se puede: copiar un estado **que conoces** (basta prepararlo de nuevo con el mismo circuito), copiar un estado que sabes que es $|0\rangle$ o $|1\rangle$ (lo hace una compuerta CNOT, *controlled NOT*, «NO controlada», que ve el capítulo 4), y mover un estado desconocido de un lugar a otro destruyendo el original (la teleportación del capítulo 5). Las consecuencias están por todas partes: sin clonación no hay un «amplificador» de qubits como el de las señales clásicas, no se puede corregir errores sacando copias (el [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html) lo resuelve de otra manera), y por eso Eva, en BB84, no puede quedarse una copia sin dejar rastro.

## La idea clave

Un qubit es un punto de la esfera de Bloch: dos ángulos, $\theta$ para las probabilidades y $\varphi$ para la fase relativa, que solo se ve al medir en otra base. Medir es una pregunta de sí o no: la respuesta es al azar con la probabilidad de Born, y el estado queda en la respuesta. **Medir convierte amplitudes en probabilidades y se lleva el resto de la información.** El capítulo 3 estudia qué se puede hacer con el qubit *antes* de medirlo: las compuertas que lo giran.

## Pruébate

### Pruébate

- **Un qubit está en $0{,}6|0\rangle + 0{,}8|1\rangle$. ¿Qué probabilidad tiene cada resultado al medir en la base computacional y qué estado queda si sale 1?**
  Respuesta: $P(0) = 0{,}6^2 = 0{,}36$ y $P(1) = 0{,}8^2 = 0{,}64$. Si sale 1, el estado queda en $|1\rangle$.
- **¿Por qué $|\psi\rangle$ y $-|\psi\rangle$ son el mismo estado físico, pero $|+\rangle$ y $|-\rangle$ no?**
  Respuesta: $-|\psi\rangle = e^{i\pi}|\psi\rangle$ es una fase global y ninguna medición la distingue. En $|-\rangle = (|0\rangle - |1\rangle)/\sqrt2$ el signo es **relativo**: afecta solo a una amplitud y se nota al medir en la base $\{|+\rangle, |-\rangle\}$ (da $|-\rangle$ con certeza en lugar de $|+\rangle$).
- **¿Cuántos números reales hacen falta para describir un estado de un qubit y por qué?**
  Respuesta: Dos. Un vector de $\mathbb{C}^2$ tiene 4; la norma 1 quita uno y la fase global quita otro. Son $\theta$ y $\varphi$ de la esfera de Bloch.
- **¿Dónde están en la esfera $|0\rangle$, $|1\rangle$, $|+\rangle$ y $|{+i}\rangle$?**
  Respuesta: En $+z$ (polo norte), $-z$, $+x$ y $+y$ respectivamente. Los ortogonales son antípodas: $|1\rangle$ en $-z$, $|-\rangle$ en $-x$ y $|{-i}\rangle$ en $-y$.
- **Para el estado $\theta = \pi/3$, $\varphi = \pi/4$, ¿cuánto da $P(+)$ y cómo se calcula con el vector de Bloch?**
  Respuesta: $P(+) = (1 + x)/2 = (1 + 0{,}612)/2 = 0{,}8062$. En el producto interno: $\langle +|\psi\rangle = (\alpha + \beta)/\sqrt2 = 0{,}8624 + 0{,}25i$, cuyo módulo al cuadrado es $0{,}8062$.
- **¿Por qué no se puede determinar $\alpha$ y $\beta$ con una sola medición ni clonando el qubit para medir muchas copias?**
  Respuesta: Una medición entrega un bit, no dos números complejos; y clonar un estado desconocido es imposible (teorema de no clonación), así que cada copia hay que prepararla de nuevo con el mismo procedimiento. Si se tiene el procedimiento, no hace falta medir el estado: ya se conoce.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la polarización de un fotón y por qué se la usa como ejemplo de qubit?
   Pista: busca «photon polarization qubit Jones vector».
2. ¿Cuántas mediciones necesita la tomografía de $n$ qubits para un error dado, y cómo evitan el costo de $4^n$ las «sombras clásicas»?
   Pista: busca «classical shadows tomography Huang Kueng Preskill».
3. ¿Qué es un POVM y en qué se diferencia de una medición proyectiva como la de este capítulo?
   Pista: busca «POVM generalized measurement vs projective measurement».
4. ¿Qué dice la interpretación de muchos mundos de Everett sobre el colapso, y qué otras interpretaciones del problema de la medición existen?
   Pista: busca «measurement problem interpretations of quantum mechanics».
5. ¿Por qué la esfera de Bloch es la misma que la «esfera de Riemann» de los números complejos?
   Pista: busca «Bloch sphere Riemann sphere stereographic projection».

## Para saber más

### Para saber más

- [IBM Quantum Learning: Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information) · un curso gratuito con los mismos temas (un qubit, medición, Bloch), en inglés
- [Wootters y Zurek: A single quantum cannot be cloned (1982)](https://www.nature.com/articles/299802a0) · el artículo original del teorema de no clonación, en inglés
- [Quirk](https://algassert.com/quirk) · el simulador que se usa en las prácticas de navegador, gratuito y sin registro
- [NumPy: Generator](https://numpy.org/doc/stable/reference/random/generator.html) · la documentación del generador de números al azar que usa qubit.py, en inglés
