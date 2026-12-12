---
titulo: "Compuertas de un qubit"
curso: "Computación cuántica"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Compuertas de un qubit

*Antes de medir, un qubit se puede transformar, y todo lo que se le puede hacer es una matriz unitaria de 2 por 2. Este capítulo presenta las compuertas de un qubit (Pauli, Hadamard, S, T y las rotaciones), muestra que cada una es un giro de la esfera de Bloch del capítulo 2, enseña a leer y a multiplicar circuitos, y termina con la descomposición ZYZ, que prueba que esas pocas piezas bastan para llegar a cualquier punto de la esfera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: este capítulo agrega al simulador las compuertas de un qubit con su matriz y su trayectoria sobre la esfera, y un reto de llegar a un estado objetivo con el menor número de compuertas.*

## Matrices unitarias: conservan la norma y se pueden deshacer

Una **compuerta cuántica** (*quantum gate*) de un qubit es una matriz $U$ de $2 \times 2$ con entradas complejas que lleva el estado $|\psi\rangle$ al estado $U|\psi\rangle$. No toda matriz sirve: tiene que ser **unitaria** (*unitary*), es decir,

$$
U^\dagger U = I,
$$

donde $U^\dagger$ es la traspuesta conjugada. Esto equivale a dos cosas que ya conoces del capítulo 1. Conserva la norma: si $|\alpha|^2 + |\beta|^2 = 1$ antes, sigue valiendo 1 después, así que un estado válido siempre da otro estado válido. Y es reversible: la inversa es $U^{-1} = U^\dagger$, así que toda compuerta se puede deshacer aplicando su conjugada traspuesta.

Un ejemplo de comprobación: la matriz $\begin{pmatrix}1&1\\1&1\end{pmatrix}/2$ (la moneda justa) no es unitaria; su determinante es 0 y manda $|0\rangle$ y $|1\rangle$ al mismo estado, así que no hay manera de saber de cuál venía. La compuerta $H$ del capítulo 1 sí lo es.

> **Imagínalo así.** Piensa en girar un objeto rígido en el espacio, como un dado. Después del giro el dado tiene el mismo tamaño y la misma forma (conserva la norma), y siempre puedes devolverlo a su posición con el giro inverso (reversible). Las compuertas de un qubit son exactamente eso: giros rígidos de la esfera de Bloch. Lo que no hay son giros que aplasten el dado, y por eso la moneda justa no es una compuerta.

Una matriz unitaria de $2\times2$ tiene cuatro números complejos, pero la unitariedad impone condiciones: quedan **cuatro parámetros reales**, uno de los cuales es una fase global que nadie observa. Los tres restantes son los tres ángulos de un giro en el espacio, y de ahí viene la correspondencia con la esfera que sigue.

## Las compuertas de Pauli X, Y y Z

Las tres **matrices de Pauli** (*Pauli matrices*) son las compuertas más básicas:

$$
X = \begin{pmatrix}0&1\\1&0\end{pmatrix}, \qquad Y = \begin{pmatrix}0&-i\\i&0\end{pmatrix}, \qquad Z = \begin{pmatrix}1&0\\0&-1\end{pmatrix}.
$$

- **$X$** intercambia las dos amplitudes: $X|0\rangle = |1\rangle$ y $X|1\rangle = |0\rangle$. Es el **NOT** cuántico (*bit flip*, «inversión de bit»).
- **$Z$** deja $|0\rangle$ igual y cambia el signo de $|1\rangle$: $Z|1\rangle = -|1\rangle$. Es la «inversión de fase» (*phase flip*). Sobre $|0\rangle$ no se nota nada; sobre $|+\rangle$ lo convierte en $|-\rangle$.
- **$Y$** hace las dos cosas: $Y = iXZ$. Sobre $|0\rangle$ da $i|1\rangle$.

Cada una tiene el mismo efecto en la esfera: es un **giro de $180°$ alrededor de su eje**. $X$ gira alrededor del eje $x$, así que el polo norte pasa al sur; $Z$ gira alrededor del eje $z$, así que $|+\rangle$ en $+x$ pasa a $|-\rangle$ en $-x$; $Y$ gira alrededor del eje $y$. Las tres son sus propias inversas ($X^2 = Y^2 = Z^2 = I$): aplicarlas dos veces es dar una vuelta completa, que deja todo igual.

Propiedades que se usan siempre: $XY = iZ$, $YZ = iX$, $ZX = iY$, y se **anticonmutan**: $XZ = -ZX$. Que dos compuertas no conmuten quiere decir que el orden en que se aplican importa, y eso es lo que da riqueza a los circuitos.

*Diagrama: **Las compuertas de un qubit.** Una tarjeta por compuerta ($X$, $Y$, $Z$, $H$, $S$, $T$) con su símbolo del circuito, su matriz, el eje y el ángulo del giro y lo que hace con $|0\rangle$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-diagrama-1))

> **Laboratorio interactivo: Aplica compuertas a un qubit y mira su trayectoria sobre la esfera de Bloch y su matriz**
>
> Elige el estado inicial y pulsa compuertas: la esfera dibuja el arco que recorre el punto, a la derecha ves el circuito armado, la matriz del producto y el estado final. Prueba $X$ sobre $|0\rangle$, $Z$ sobre $|+\rangle$ y $H$ dos veces; después las rotaciones con el control de ángulo. «Deshacer» quita la última compuerta.
>
> Cada compuerta mueve el punto de la esfera con un giro; la línea roja es el camino exacto que recorre. Prueba H, S, H: no vuelve al mismo lugar. Prueba X y luego Y y luego Z, o H seguida de H: hay compuertas que se deshacen solas. La matriz U se arma multiplicando por la izquierda con cada compuerta nueva, y solo está definida salvo una fase global: cuando dos circuitos dan matrices que difieren en un factor de fase global, para la esfera son el mismo giro.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-lab-1

## Hadamard: entrar y salir de la superposición

La compuerta de **Hadamard** ya apareció en el capítulo 1:

$$
H = \frac{1}{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}, \qquad H|0\rangle = |+\rangle, \quad H|1\rangle = |-\rangle, \quad H|+\rangle = |0\rangle, \quad H|-\rangle = |1\rangle.
$$

Es la compuerta que **cambia entre la base $\{|0\rangle, |1\rangle\}$ y la base $\{|+\rangle, |-\rangle\}$**: lo que era certeza en una pasa a ser 50 % y 50 % en la otra y viceversa. En la esfera es un giro de $180°$ alrededor del eje que está a medio camino entre $x$ y $z$, de modo que intercambia los ejes $x$ y $z$ y manda $y$ a $-y$. Por eso, para medir en la base X, se aplica $H$ y se mide en Z, como se anticipó en el capítulo 2.

$H$ también es su propia inversa: $H^2 = I$. Y es la compuerta con la que se crean casi todas las superposiciones: se parte de $|0\rangle$, se aplica $H$ a cada qubit y salen todas las cadenas con la misma amplitud (el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html) lo hace con varios qubits).

## Las compuertas de fase S y T

Las compuertas de fase dejan $|0\rangle$ quieto y giran la fase de $|1\rangle$:

$$
S = \begin{pmatrix}1&0\\0&i\end{pmatrix}, \qquad T = \begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}.
$$

$S$ multiplica la amplitud de $|1\rangle$ por $i = e^{i\pi/2}$ (un cuarto de vuelta) y $T$, por $e^{i\pi/4}$ (un octavo). En la esfera son giros alrededor del eje $z$: $S$ de $90°$ y $T$ de $45°$. Se encadenan: $T^2 = S$, $S^2 = Z$ y $T^4 = Z$. Por eso $S$ también se llama $\sqrt Z$ y $T$, $\sqrt[4]{Z}$. Sus inversas son $S^\dagger$ y $T^\dagger$, giros en el sentido contrario.

Como son giros alrededor de $z$, sobre $|0\rangle$ y $|1\rangle$ **no hacen nada observable**: los polos están sobre el eje. Sobre $|+\rangle$ sí: $S|+\rangle = |{+i}\rangle$, el punto que estaba en $+x$ pasa a $+y$. Es la regla del capítulo 2 en acción: la fase relativa no se ve al medir en Z, pero cambia el estado.

*Diagrama: **Los giros de la esfera.** Tres esferas con la misma proyección del curso: $X$ (el polo norte baja al sur por un semicírculo), $S$ y $T$ y $Z$ (el punto del ecuador avanza $90°$, $45°$ y $180°$ alrededor de $z$) y $H$ (el eje de giro está entre $x$ y $z$; $|0\rangle$ llega a $|+\rangle$).* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-diagrama-2))

La compuerta $T$ merece una nota: es la compuerta «cara» de los computadores con corrección de errores, y los costos de los algoritmos se cuentan en cantidad de compuertas $T$ (el [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html) explica por qué). Con $H$ y $T$ se puede aproximar cualquier compuerta de un qubit, tan cerca como se quiera: [el capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html) lo desarrolla.

## Rotaciones Rx, Ry y Rz, y la descomposición ZYZ

Las compuertas anteriores son casos particulares de las **rotaciones** (*rotations*), que giran la esfera un ángulo $\theta$ cualquiera alrededor de un eje:

$$
R_x(\theta) = \begin{pmatrix}\cos\frac\theta2 & -i\sin\frac\theta2\\ -i\sin\frac\theta2 & \cos\frac\theta2\end{pmatrix},\quad R_y(\theta) = \begin{pmatrix}\cos\frac\theta2 & -\sin\frac\theta2\\ \sin\frac\theta2 & \cos\frac\theta2\end{pmatrix},\quad R_z(\theta) = \begin{pmatrix}e^{-i\theta/2} & 0\\ 0 & e^{i\theta/2}\end{pmatrix}.
$$

El ángulo $\theta/2$ aparece por la misma razón que en la esfera de Bloch: un giro de $360°$ de la esfera da $-I$, que es una fase global. $R_x(\pi)$, $R_y(\pi)$ y $R_z(\pi)$ son $X$, $Y$ y $Z$ salvo fase global; $R_z(\pi/2)$ es $S$ y $R_z(\pi/4)$ es $T$, también salvo fase global ($R_z$ pone $e^{-i\theta/2}$ en $|0\rangle$ en lugar de $1$).

La pregunta importante: ¿qué giros hacen falta para llegar a **cualquier** compuerta? La respuesta es la **descomposición ZYZ** (*ZYZ decomposition*): toda matriz unitaria de $2\times2$ se escribe

$$
U = e^{i\alpha}\,R_z(\beta)\,R_y(\gamma)\,R_z(\delta),
$$

con cuatro ángulos reales, y el primero es una fase global sin efecto observable. Dicho en la esfera: cualquier giro se logra con tres giros alrededor de $z$, de $y$ y de $z$. Para $H$ los ángulos son $\alpha = \pi/2$, $\beta = 0$, $\gamma = \pi/2$, $\delta = \pi$, es decir, $H = i\,R_y(\pi/2)\,R_z(\pi)$ (primero se aplica $R_z(\pi)$). Se puede verificar en el programa de abajo.

Consecuencia práctica: un chip con solo $R_z$ y $R_y$ (o $R_z$ y $\sqrt X$, que es lo que usan muchos chips superconductores) hace cualquier compuerta de un qubit. Y como cada compuerta es un punto de un espacio de tres ángulos, con $H$ y $T$ se puede llegar tan cerca como se quiera de cualquiera de ellos, aunque con muchas compuertas: el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html) cuenta cuántas.

*Diagrama: **Descomposición ZYZ de una compuerta.** Un bloque $U$ se reemplaza por $R_z(\delta)$, $R_y(\gamma)$, $R_z(\beta)$ y una fase global $e^{i\alpha}$. Debajo, los cuatro ángulos para $H$, $Y$, $X$ y $T$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-diagrama-4))

### Práctica (en la terminal): Comprueba con NumPy que las compuertas son unitarias y que HXH = Z

Usa la carpeta `cuantica` y su entorno virtual del capítulo 2. Crea el archivo `compuertas.py`:

```
# Windows (PowerShell)
Set-Location $HOME\cuantica
.venv\Scripts\Activate.ps1
notepad compuertas.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
nano compuertas.py
```

Pega este contenido y guarda:

```
import numpy as np

# Las compuertas de un qubit del capitulo 3, como matrices.
s2 = np.sqrt(2)
X = np.array([[0, 1], [1, 0]], dtype=complex)
Y = np.array([[0, -1j], [1j, 0]])
Z = np.array([[1, 0], [0, -1]], dtype=complex)
H = np.array([[1, 1], [1, -1]]) / s2
S = np.diag([1, 1j])
T = np.diag([1, np.exp(1j * np.pi / 4)])
I = np.eye(2)

def Rz(t): return np.diag([np.exp(-1j * t / 2), np.exp(1j * t / 2)])
def Ry(t): return np.array([[np.cos(t / 2), -np.sin(t / 2)], [np.sin(t / 2), np.cos(t / 2)]], dtype=complex)

# 1. Todas son unitarias: U^dagger U = I.
for nombre, U in [("X", X), ("Y", Y), ("Z", Z), ("H", H), ("S", S), ("T", T)]:
    print(nombre, "es unitaria:", np.allclose(U.conj().T @ U, I))

# 2. Identidades: HXH = Z, HZH = X, S*S = Z, T*T = S.
print("HXH = Z:", np.allclose(H @ X @ H, Z))
print("HZH = X:", np.allclose(H @ Z @ H, X))
print("SS = Z:", np.allclose(S @ S, Z))
print("TT = S:", np.allclose(T @ T, S))

# 3. Un circuito se lee de izquierda a derecha y se multiplica de derecha a izquierda.
ket0 = np.array([1, 0], dtype=complex)
circuito = T @ H            # primero H, despues T
print("T despues de H sobre |0>:", np.round(circuito @ ket0, 4))
print("HTH:", np.round(H @ T @ H, 4).tolist())

# 4. Descomposicion ZYZ de H: H = e^(i*pi/2) Rz(0) Ry(pi/2) Rz(pi).
U = np.exp(1j * np.pi / 2) * Rz(0) @ Ry(np.pi / 2) @ Rz(np.pi)
print("H = ZYZ:", np.allclose(U, H))

# 5. Una compuerta es un giro: el punto de Bloch de H|0> esta en +x.
def bloch(v): return np.round([np.vdot(v, M @ v).real for M in (X, Y, Z)], 4)
print("Bloch de H|0>:", bloch(H @ ket0))
print("Bloch de SH|0>:", bloch(S @ H @ ket0))
```

Y ejecútalo:

```
python compuertas.py
```

**Qué observar:** las seis compuertas imprimen `True` como unitarias, y también `HXH = Z`, `HZH = X`, `SS = Z` y `TT = S`. `T despues de H sobre |0>` da `[0.7071+0.j 0.5+0.5j]`: la misma amplitud de $|0\rangle$ y la de $|1\rangle$ girada $45°$. La matriz `HTH` tiene entradas complejas: no es ninguna de las compuertas de arriba, pero es unitaria (es una rotación de $45°$ alrededor del eje $x$, hasta una fase global). `H = ZYZ` da `True`: los tres ángulos del texto reconstruyen $H$. Los puntos de Bloch son $(1, 0, 0)$ para $H|0\rangle$ y $(0, 1, 0)$ para $SH|0\rangle$: $S$ giró el punto de $+x$ a $+y$. Cambia los ángulos en el punto 4 y mira qué compuerta sale.

## Circuitos: leer de izquierda a derecha y multiplicar de derecha a izquierda

Un **circuito cuántico** (*quantum circuit*) dibuja el tiempo de izquierda a derecha: un cable por qubit, las compuertas en el orden en que se aplican. Con convención del curso, el cable de arriba es el qubit 0. El circuito

$$
|0\rangle \ \to\ [H] \ \to\ [T] \ \to\ [H]
$$

se lee «primero $H$, después $T$, después $H$». Pero la **matriz** del circuito se escribe al revés, porque cada compuerta actúa sobre lo que está a su derecha en la fórmula:

$$
|\psi_\text{final}\rangle = H\,T\,H\,|0\rangle.
$$

La primera compuerta aplicada es la más cercana al ket. Es un error muy común escribir la matriz en el orden del dibujo. El orden importa porque las matrices no conmutan: $HT \neq TH$.

El producto $HTH$ se calcula una vez y se obtiene una matriz $2\times2$ que describe todo el circuito:

$$
HTH = \begin{pmatrix}0{,}854+0{,}354i & 0{,}146-0{,}354i\\ 0{,}146-0{,}354i & 0{,}854+0{,}354i\end{pmatrix}.
$$

Aplicada a $|0\rangle$ da $P(1) = |0{,}146-0{,}354i|^2 = 0{,}146$: un $14{,}6\,\%$ de probabilidad de medir 1, con el punto de Bloch en $(0;\,-0{,}707;\,0{,}707)$. Es el estado que el reto del laboratorio de más abajo pide como objetivo 6.

*Diagrama: **El mismo circuito de dos formas.** A la izquierda el circuito $H, T, H$ dibujado de izquierda a derecha; a la derecha, la multiplicación $H \cdot T \cdot H$ en el orden inverso, con la matriz resultante y el estado final. Las flechas marcan qué compuerta actúa primero.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-diagrama-3))

Dos reglas de álgebra que se usan todo el tiempo: una compuerta seguida de su inversa se cancela ($U^\dagger U = I$), y un **circuito inverso** se obtiene invirtiendo el orden y reemplazando cada compuerta por su inversa: la inversa de $HTH$ es $H\,T^\dagger H$.

### Práctica (en el navegador): Arma en Quirk el circuito H, T, H y compara su probabilidad con la de la matriz

En Quirk, la compuerta $T$ se llama $Z^{1/4}$ (la caja «Eighth Turns» de la barra de herramientas).

1. Abre [este circuito de Quirk](https://algassert.com/quirk#circuit={%22cols%22:[[%22H%22],[%22Z^%C2%BC%22],[%22H%22]]}): $H$, $T$ y $H$ sobre el primer cable.
2. Mira la burbuja de probabilidad y las dos flechas del cuadro de amplitudes finales.
3. Cambia el orden arrastrando la $T$ a la izquierda de la primera $H$: queda $T, H, H$.
4. Cambia la $T$ por una $S$ (caja «Quarter Turns»): $H, S, H$.

**Qué observar:** con $H, T, H$ la burbuja marca 14,6 %, el $0{,}146$ que salió de la matriz. Con $T, H, H$ marca 0 %: la $T$ no hace nada sobre $|0\rangle$ y las dos $H$ se cancelan, que es la prueba de que el orden importa. Con $H, S, H$ marca 50 %: es el mismo giro de $90°$ visto desde la base X.

## Identidades útiles: HXH = Z y HZH = X

Como $H$ intercambia los ejes $x$ y $z$, **conjugar por $H$** cambia $X$ por $Z$ y viceversa:

$$
HXH = Z, \qquad HZH = X, \qquad HYH = -Y.
$$

Una comprobación con matrices: $HXH = \tfrac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}1&1\\1&-1\end{pmatrix} = \tfrac12\begin{pmatrix}1&1\\-1&1\end{pmatrix}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, que da $\tfrac12\begin{pmatrix}2&0\\0&-2\end{pmatrix} = Z$. La interpretación geométrica: «girar alrededor de $x$ vistos desde la base $H$» es girar alrededor de $z$. Es el mismo principio que usa la medición en otras bases.

Otras identidades que conviene tener a mano:

- $X^2 = Y^2 = Z^2 = H^2 = I$;
- $S^2 = Z$, $T^2 = S$;
- $XZ = -ZX$ (anticonmutan);
- $HSH$ es una rotación de $90°$ alrededor de $x$, es decir, $\sqrt X$ salvo fase global;
- $ZXZ = -X$.

Estas identidades se usan para **simplificar circuitos**: cada par que se cancela es una compuerta menos, y en un computador real cada compuerta suma error. También se usan para trasladar un circuito entre conjuntos de compuertas: cualquier compuerta de la lista se escribe con $H$, $S$ y $T$ (aproximadamente), y el reto siguiente muestra cuántas hacen falta.

*Diagrama: **Identidades de un vistazo.** A la izquierda, los circuitos equivalentes: $HXH = Z$, $HZH = X$, $SS = Z$, $TT = S$ y $HH = I$. A la derecha, qué hace cada conjugación con los ejes de la esfera.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-diagrama-5))

> **Laboratorio interactivo: Llega al estado objetivo: un reto con el menor número de compuertas H, S y T**
>
> Elige un objetivo, parte siempre de $|0\rangle$ y llega a él usando solo $H$, $S$ y $T$. El simulador te dice cuántas compuertas usaste y cuál es el mínimo posible, que no es una opinión: sale de probar todas las secuencias de hasta 12 compuertas. Con $|+\rangle$ basta una ($H$); con $|{+i}\rangle$, dos ($H$ y $S$); con el punto $(0;\,-0{,}707;\,0{,}707)$ del objetivo 6, tres ($H$, $T$, $H$). Pista para los difíciles: $S$ y $T$ no mueven $|0\rangle$, y $H$ cambia el eje de giro. El último objetivo es un reto de verdad.
>
> Solo valen H, S y T, desde |0⟩. Dos pistas: S y T no cambian nada en el polo norte (solo giran alrededor del eje z, y |0⟩ está sobre él), y H cambia el eje de giro. El estado se compara salvo fase global: lo que cuenta es el punto de la esfera. El «mínimo» sale de una búsqueda que prueba todas las secuencias de hasta 12 compuertas, así que no es una opinión: nadie lo mejora con H, S y T.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/03-compuertas-de-un-qubit.html#03-lab-2

## La idea clave

Una compuerta de un qubit es una matriz unitaria de $2\times2$, y toda matriz así es un giro de la esfera de Bloch: $X$, $Y$ y $Z$ giran $180°$, $S$ y $T$ giran $90°$ y $45°$ alrededor de $z$, $H$ intercambia $x$ y $z$, y con tres giros $R_z$, $R_y$, $R_z$ se llega a cualquier otro. **Toda compuerta de un qubit es una rotación de la esfera de Bloch.** El capítulo 4 junta varios qubits, y con ellos aparecen las compuertas que ya no son giros de una esfera.

## Pruébate

### Pruébate

- **¿Por qué la matriz $\begin{pmatrix}1&1\\0&0\end{pmatrix}$ no puede ser una compuerta cuántica?**
  Respuesta: Porque no es unitaria: no conserva la norma (manda $|1\rangle$ a $|0\rangle$ y $|0\rangle$ también a $|0\rangle$) y no es reversible. Una compuerta debe poder deshacerse con $U^\dagger$.
- **¿Qué hace $X$ con $|0\rangle$, qué hace $Z$ con $|+\rangle$ y qué hace $S$ con $|0\rangle$?**
  Respuesta: $X|0\rangle = |1\rangle$; $Z|+\rangle = |-\rangle$; $S|0\rangle = |0\rangle$, sin cambio observable porque $|0\rangle$ está sobre el eje de giro.
- **¿Cuánto vale $HXH$ y por qué?**
  Respuesta: $Z$. $H$ intercambia los ejes $x$ y $z$ de la esfera, así que un giro de $180°$ alrededor de $x$, visto desde la base $H$, es un giro alrededor de $z$. También se comprueba multiplicando las matrices.
- **El circuito dibujado $H$, luego $T$, luego $S$, ¿cuál es su matriz y en qué orden se escribe?**
  Respuesta: $S\,T\,H$: la primera compuerta aplicada es la más cercana al ket, así que se escribe a la derecha.
- **¿Cuántos ángulos reales hacen falta para describir una compuerta de un qubit y cuál es su descomposición?**
  Respuesta: Tres, más una fase global sin efecto. La descomposición ZYZ es $U = e^{i\alpha}R_z(\beta)R_y(\gamma)R_z(\delta)$.
- **¿Por qué $T$ aplicada a $|1\rangle$ no cambia ninguna probabilidad, y cuándo sí se nota?**
  Respuesta: Porque solo multiplica la amplitud de $|1\rangle$ por $e^{i\pi/4}$, una fase. Se nota cuando la fase relativa entre las dos amplitudes importa, por ejemplo después de una $H$ y antes de otra.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la matriz identidad de Pauli y por qué $\{I, X, Y, Z\}$ es una base de todas las matrices de $2\times2$?
   Pista: busca «Pauli matrices basis of 2x2 Hermitian matrices».
2. ¿Qué dice el teorema de Solovay-Kitaev sobre cuántas compuertas $H$ y $T$ hacen falta para aproximar una compuerta con error $\varepsilon$?
   Pista: busca «Solovay-Kitaev theorem gate approximation».
3. ¿Qué experimento con neutrones permitió ver ese signo $-1$ de un giro de $360°$, y cómo se detecta si es una fase global?
   Pista: busca «neutron interferometry 4π spinor rotation».
4. ¿Por qué $R_x$, $R_y$ y $R_z$ son exponenciales de las matrices de Pauli, $e^{-i\theta X/2}$ y las otras, y qué es el generador de un giro?
   Pista: busca «rotation operator exponential Pauli matrix generator».
5. ¿Qué es un cuaternión y qué tiene que ver con las compuertas de un qubit?
   Pista: busca «SU(2) unit quaternions rotations».

## Para saber más

### Para saber más

- [IBM Quantum Learning: Quantum information (un qubit y sus operaciones)](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information) · el tratamiento equivalente en un curso gratuito, en inglés
- [Dawson y Nielsen: The Solovay-Kitaev algorithm](https://arxiv.org/abs/quant-ph/0505030) · una explicación clara de cómo aproximar compuertas con un conjunto finito, en inglés
- [Quirk](https://algassert.com/quirk) · el simulador donde se prueban estas compuertas en el navegador, gratuito y sin registro
