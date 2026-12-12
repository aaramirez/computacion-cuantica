# Computación cuántica

> Qubits, compuertas y circuitos, entrelazamiento y medición, los algoritmos de Deutsch-Jozsa, Grover y Shor, la transformada cuántica de Fourier, el ruido y la corrección de errores, con un simulador de circuitos en el navegador.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/computacion-cuantica/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Un qubit

Qué cambia al pasar de probabilidades a amplitudes: el qubit, su medición y las compuertas que lo giran.

### 01. Por qué computación cuántica: de probabilidades a amplitudes

Bits, bits al azar y qubits, y la interferencia como la diferencia que importa.

- El bit determinista y el bit probabilístico como vector de probabilidades
- Matrices estocásticas: así evoluciona el azar clásico
- Amplitudes complejas y matrices unitarias: así evoluciona un qubit
- Interferencia: el interferómetro de Mach-Zehnder
- Historia: Feynman, Deutsch, Shor y Grover
- Lo que no es: ni paralelismo mágico ni un computador más rápido para todo
- El simulador que recorre el curso

**Laboratorios**

- Mach-Zehnder: pon o quita el segundo divisor de haz y mira cómo la interferencia manda todos los fotones a un detector
- Moneda clásica frente a moneda cuántica: aplica dos veces la misma operación y compara las probabilidades

**La idea clave:** Las probabilidades solo se suman; las amplitudes también se restan, y de eso vive la computación cuántica.

### 02. El qubit, la esfera de Bloch y la medición

La notación de Dirac, la fase global y relativa, la regla de Born y por qué medir destruye el estado.

- Notación de Dirac: kets, bras y producto interno
- |0⟩, |1⟩ y la superposición α|0⟩ + β|1⟩ con |α|² + |β|² = 1
- Fase global y fase relativa: qué se puede observar
- La esfera de Bloch: dos ángulos para un qubit
- La regla de Born y el colapso del estado
- Medir en otras bases: |+⟩, |−⟩ y el protocolo BB84 en una línea (a fondo en Criptografía)
- Lo que no se puede: leer las amplitudes y clonar un estado desconocido

**Laboratorios**

- Esfera de Bloch: mueve θ y φ y mira las amplitudes, las probabilidades y el punto en la esfera
- Mide mil veces: elige la base y mira cómo el histograma se acerca a la regla de Born

**La idea clave:** Medir convierte amplitudes en probabilidades y se lleva el resto de la información.

### 03. Compuertas de un qubit

Pauli, Hadamard, fase y rotaciones: cada compuerta es una matriz unitaria y un giro de la esfera.

- Matrices unitarias: conservan la norma y se pueden deshacer
- Las compuertas de Pauli X, Y y Z
- Hadamard: entrar y salir de la superposición
- Las compuertas de fase S y T
- Rotaciones Rx, Ry y Rz, y la descomposición ZYZ
- Circuitos: leer de izquierda a derecha y multiplicar de derecha a izquierda
- Identidades útiles: HXH = Z y HZH = X

**Laboratorios**

- Aplica compuertas a un qubit y mira su trayectoria sobre la esfera de Bloch y su matriz
- Llega al estado objetivo: un reto con el menor número de compuertas H, S y T

**La idea clave:** Toda compuerta de un qubit es una rotación de la esfera de Bloch.

## Parte 2 · Varios qubits

Con varios qubits el estado crece de forma exponencial y aparece el entrelazamiento, el recurso que no tiene equivalente clásico.

### 04. Varios qubits: producto tensorial y compuertas controladas

El espacio de 2ⁿ amplitudes, CNOT, Toffoli y los conjuntos universales de compuertas.

- El producto tensorial: |0⟩ ⊗ |1⟩ = |01⟩
- 2ⁿ amplitudes: por qué simular 50 qubits ya no cabe en la memoria
- CNOT y las compuertas controladas
- Toffoli y la computación clásica reversible
- Conjuntos universales: {H, T, CNOT} y el teorema de Solovay-Kitaev
- Profundidad, ancho y costo de un circuito

**Laboratorios**

- Agrega qubits al simulador y mira crecer el vector de estado y la memoria que necesita
- Arma un sumador reversible con Toffoli y CNOT y pruébalo con todas las entradas

**La idea clave:** El estado de n qubits vive en 2ⁿ dimensiones, pero solo se accede a él midiendo.

### 05. Entrelazamiento, la desigualdad de Bell y la teleportación

Estados que no se pueden describir por partes, la prueba de que no hay variables ocultas locales y dos protocolos que los usan.

- Estados separables y entrelazados
- Los cuatro estados de Bell y cómo prepararlos
- EPR y la desigualdad CHSH: el límite clásico 2 y el cuántico 2√2
- El teorema de no clonación, con su demostración
- Teleportación cuántica paso a paso
- Codificación superdensa: dos bits con un qubit
- Por qué el entrelazamiento no transmite información más rápido que la luz

**Laboratorios**

- El juego CHSH: juega con estrategias clásicas y con un par entrelazado y compara la tasa de victorias
- Teleporta un qubit: elige el estado, mira las mediciones de Alicia y las correcciones de Beto

**La idea clave:** El entrelazamiento es correlación sin descripción por partes: un recurso que se gasta en protocolos.

## Parte 3 · Algoritmos

De los oráculos de juguete a Grover y Shor: cómo se arma la interferencia para que la respuesta correcta sea la más probable.

### 06. Oráculos y primeros algoritmos: Deutsch-Jozsa, Bernstein-Vazirani y Simon

Problemas de consulta donde un circuito cuántico gana a cualquier algoritmo clásico.

- El modelo de consulta y el oráculo cuántico
- El retroceso de fase (*phase kickback*)
- Deutsch: una consulta en lugar de dos
- Deutsch-Jozsa: constante o balanceada
- Bernstein-Vazirani: leer una cadena oculta de una vez
- Simon: la primera ventaja exponencial y la semilla de Shor
- BQP y su relación con P, NP y PSPACE (la complejidad clásica está en Teoría de la computación)

**Laboratorios**

- Deutsch-Jozsa: elige la función del oráculo y mira cómo la interferencia deja la respuesta en el primer qubit
- Simon: corre el circuito varias veces y resuelve tú el sistema de ecuaciones que revela el período

**La idea clave:** Hadamard, oráculo, Hadamard: la estructura que convierte una propiedad global en una amplitud medible.

### 07. El algoritmo de Grover y la amplificación de amplitud

Buscar en N elementos con unas √N consultas, y por qué no se puede hacer mejor.

- La búsqueda no estructurada
- El oráculo de fase y la inversión sobre la media
- La geometría de Grover: una rotación en un plano
- Cuántas iteraciones: π/4 · √N y el peligro de pasarse
- Varias soluciones y número desconocido de soluciones
- La cota de Bennett, Bernstein, Brassard y Vazirani: Grover es óptimo
- Qué significa para las claves simétricas (detalle en Criptografía)

**Laboratorios**

- Grover paso a paso: mira las barras de amplitud invertirse y crecer en cada iteración
- La rotación en el plano: mueve el número de iteraciones y mira el vector acercarse y alejarse de la solución

**La idea clave:** Amplificar la amplitud buena con rotaciones pequeñas: ganancia cuadrática, no exponencial.

### 08. La transformada cuántica de Fourier y la estimación de fase

La transformada de Fourier sobre amplitudes con n² compuertas y su uso para leer autovalores.

- La transformada discreta de Fourier en una línea
- La QFT como circuito: Hadamard, rotaciones controladas e intercambios
- Por qué la QFT no acelera calcular la DFT de un vector de datos
- Autovectores y autovalores de un unitario
- Estimación de fase cuántica (QPE)
- Precisión y probabilidad de éxito

**Laboratorios**

- La QFT de un estado periódico: elige el período y mira los picos en el histograma de salida
- Estimación de fase: mueve la fase oculta y el número de qubits de lectura y mira la precisión

**La idea clave:** La QFT convierte un período escondido en amplitudes en un pico que se puede medir.

### 09. El algoritmo de Shor

Factorizar reduciendo a encontrar el orden de un número, y lo que eso significa para RSA.

- De factorizar a encontrar el orden: la reducción clásica
- Exponenciación modular como circuito
- Encontrar el orden con estimación de fase
- Fracciones continuas: del resultado medido al período
- Factorizar 15 y 21 a mano
- Logaritmo discreto y curvas elípticas
- Cuántos qubits harían falta para RSA-2048, y la criptografía poscuántica (en Criptografía)

**Laboratorios**

- Shor para N = 15: elige la base a, corre el circuito, lee la medición y saca los factores con fracciones continuas
- El período de aˣ mod N: grafica la secuencia y mira cómo la QFT lo encuentra

**La idea clave:** Reducir un problema difícil a encontrar un período, y encontrar períodos es lo que la QFT hace bien.

## Parte 4 · Máquinas reales

El ruido arruina los cálculos largos: cómo se describe, cómo se corrige y qué tan lejos está el hardware de hoy.

### 10. Ruido, decoherencia y matrices de densidad

Estados mixtos, canales cuánticos y los tiempos T1 y T2 que limitan un cálculo.

- Estados puros y mixtos: la matriz de densidad
- La bola de Bloch: los estados mixtos están adentro
- Canales cuánticos y operadores de Kraus
- Inversión de bit, inversión de fase, despolarización y amortiguamiento
- Decoherencia: los tiempos T1 y T2
- Fidelidad y errores de compuerta y de lectura

**Laboratorios**

- Sube el ruido despolarizante y mira el punto de Bloch hundirse hacia el centro
- El circuito de Grover con ruido: aumenta la tasa de error y mira desaparecer la ventaja

**La idea clave:** El ruido convierte un estado puro en una mezcla; cada compuerta y cada microsegundo cuentan.

### 11. Corrección de errores cuánticos

Proteger un qubit sin medirlo: del código de repetición al código de superficie y el teorema del umbral.

- Por qué no basta copiar: no clonación y errores continuos
- El código de repetición de tres qubits y la medición del síndrome
- El código de Shor de nueve qubits
- El formalismo de estabilizadores y el código de Steane
- El código de superficie: qubits en una rejilla
- Tolerancia a fallas y el teorema del umbral
- Qubits físicos y qubits lógicos: el costo de proteger (los códigos clásicos están en Teoría de la información)

**Laboratorios**

- Código de repetición: inyecta un error, mide el síndrome y corrige sin tocar el estado codificado
- Código de superficie: pon errores en la rejilla, mira los síndromes encendidos y empareja para corregir
- El umbral: mueve la tasa de error física y la distancia del código y mira la tasa de error lógica

**La idea clave:** Medir el síndrome, no el estado: se aprende qué error hubo sin aprender qué se calculaba.

### 12. El hardware actual y sus límites

Superconductores, iones, átomos neutros y fotones, la era NISQ y lo que la computación cuántica no va a hacer.

- Los criterios de DiVincenzo
- Circuitos superconductores, iones atrapados, átomos neutros y fotones
- Conectividad, compilación y transpilación de circuitos
- La era NISQ: algoritmos variacionales (VQE y QAOA) y sus límites
- Ventaja cuántica: los experimentos de muestreo y la discusión sobre ellos
- Simulación de sistemas cuánticos: química y materiales
- Lo que no va a hacer: acelerar todo, reemplazar la nube o resolver NP-completos

**Laboratorios**

- Transpila un circuito a un chip con conectividad limitada y mira cuántos SWAP agrega y cuánto crece la profundidad
- VQE de juguete: ajusta los ángulos de un circuito para minimizar la energía de una molécula de dos niveles

**Prácticas**

- Abre Quirk, el simulador público en el navegador, arma el circuito de Bell y compáralo con el del curso. Qué observar: las mismas correlaciones en los dos y el estado que muestra cada uno
- Instala Qiskit en un entorno virtual y corre Grover en el simulador local con y sin un modelo de ruido. Qué observar: cómo cambia el histograma de mediciones

**La idea clave:** La ventaja cuántica depende del problema y de la tasa de error: no es un computador más rápido para todo.

---

# Por qué computación cuántica: de probabilidades a amplitudes

*Un computador cuántico no prueba todas las respuestas a la vez: guarda un vector de números complejos que se pueden sumar y restar, y programa el cálculo para que las respuestas malas se cancelen. Este capítulo parte del bit, pasa al bit al azar y llega al qubit para mostrar qué cambia exactamente, lo comprueba con un interferómetro que se puede armar y desarmar en pantalla, cuenta de dónde viene la idea y qué no es, y presenta el simulador que recorre todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html.

El material de Computación está en proceso de curado: puede tener errores.

*Hilo del curso: este capítulo estrena el simulador con dos piezas, un interferómetro de Mach-Zehnder que se arma y desarma en pantalla y una moneda clásica puesta junto a una moneda cuántica.*

## El bit determinista y el bit probabilístico como vector de probabilidades

Se repite mucho que un computador cuántico «prueba todas las respuestas a la vez». No es así, y por eso este capítulo empieza por lo que sí se sabe: cómo se describe un bit. Un **bit** (*bit*) vale 0 o 1. Con un nombre mínimo para no repetir: escribimos $|0\rangle$ para el vector $\begin{pmatrix}1\\0\end{pmatrix}$ y $|1\rangle$ para $\begin{pmatrix}0\\1\end{pmatrix}$. Se leen «ket cero» y «ket uno»; el [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html) explica esta notación. Por ahora son solo nombres de dos columnas. Un bit determinista es siempre una de las dos.

Un **bit probabilístico** (*probabilistic bit*) es un bit del que solo se conocen los pesos: vale 0 con probabilidad $p_0$ y 1 con probabilidad $p_1$. Se guarda como el **vector de probabilidades** (*probability vector*)

$$
p = \begin{pmatrix}p_0\\p_1\end{pmatrix}, \qquad p_0 \ge 0,\quad p_1 \ge 0,\quad p_0 + p_1 = 1.
$$

Una moneda justa es $(1/2,\,1/2)$; una moneda trucada, $(0{,}25,\,0{,}75)$. Los bits deterministas son los dos casos extremos, $(1, 0)$ y $(0, 1)$. Con $n$ bits al azar el vector tiene $2^n$ entradas, una por cada cadena posible de ceros y unos, y también suman 1.

> **Imagínalo así.** Piensa en una moneda tapada con un vaso. Mientras no levantas el vaso, la moneda ya es cara o cruz: lo único que no sabes eres tú. El vector de probabilidades es una nota sobre tu ignorancia, y cambia al levantar el vaso (de $(1/2, 1/2)$ pasa a $(1, 0)$) porque tú aprendiste algo, no porque la moneda haya cambiado.

Esa última observación es la diferencia de fondo con lo que viene. En el bit probabilístico el vector describe lo que sabes; el valor real ya existe aunque lo ignores. Fíjate también en que describir $n$ bits al azar ya exige $2^n$ números, así que que «el estado crezca exponencialmente» no es lo que distingue a lo cuántico: la distribución de $n$ monedas también lo hace (las distribuciones de probabilidad están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html)). Lo que distingue a lo cuántico es qué se puede hacer con esos números.

*Diagrama: **Tres clases de bit.** El bit determinista es una columna con un 1 y un 0. El bit probabilístico es una columna de pesos no negativos que suman 1. El qubit es una columna de dos números complejos (dibujados como flechas del plano complejo, con el color de su fase) cuyos módulos al cuadrado suman 1. Debajo de cada uno, el tipo de matriz que puede cambiarlo.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-diagrama-1))

Una cosa más antes de seguir: la palabra **qubit** (*quantum bit*, bit cuántico) viene de «quantum» y «bit». La RAE (Real Academia Española) registra *cúbit*; aquí usamos *qubit*, como la literatura técnica, en redonda y con plural «qubits».

## Matrices estocásticas: así evoluciona el azar clásico

¿Cómo cambia un bit probabilístico? Con una **matriz estocástica** (*stochastic matrix*): una matriz de entradas no negativas cuyas columnas suman 1. Cada columna dice «si estaba en este estado, ahora estará en cada uno de los otros con estas probabilidades». Al multiplicarla por un vector de probabilidades sale otro vector de probabilidades.

Tres ejemplos de dos estados:

- el **NOT**: $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, que cambia 0 por 1 con certeza;
- una **moneda justa**: $M = \begin{pmatrix}1/2&1/2\\1/2&1/2\end{pmatrix}$, que deja el bit en 0 o 1 con probabilidad $1/2$ sin importar de dónde venía;
- un **ruido** que invierte el bit con probabilidad $0{,}1$: $\begin{pmatrix}0{,}9&0{,}1\\0{,}1&0{,}9\end{pmatrix}$.

Aplicar dos pasos es multiplicar dos matrices, y aquí aparece la propiedad que importa. Si arrancas en $|0\rangle = (1, 0)$ y aplicas la moneda justa:

$$
M\begin{pmatrix}1\\0\end{pmatrix} = \begin{pmatrix}1/2\\1/2\end{pmatrix}, \qquad M\begin{pmatrix}1/2\\1/2\end{pmatrix} = \begin{pmatrix}1/2\\1/2\end{pmatrix}.
$$

La segunda moneda no cambia nada: $M^2 = M$. El azar clásico **olvida** de dónde venía, y no hay manera de «deshacerlo». Las matrices estocásticas sirven para modelar cadenas de Markov, ruido y caminatas al azar, y tienen todas el mismo defecto desde nuestro punto de vista: solo **mezclan pesos no negativos**. Un peso nunca puede restar a otro. Lo único que puede pasar con las probabilidades es que se repartan.

Dos observaciones útiles para después. La primera: muchas matrices estocásticas no se pueden invertir (la moneda justa tiene determinante cero), así que el azar clásico no es reversible. La segunda: una matriz estocástica conserva la **suma** de las entradas del vector (siempre 1), y esa es la regla que define qué es un estado válido.

## Amplitudes complejas y matrices unitarias: así evoluciona un qubit

Un **qubit** reemplaza los pesos no negativos por **amplitudes** (*amplitudes*): números complejos $\alpha$ y $\beta$ con una sola condición,

$$
|\alpha|^2 + |\beta|^2 = 1.
$$

El estado es $\alpha|0\rangle + \beta|1\rangle = \begin{pmatrix}\alpha\\\beta\end{pmatrix}$, y se llama **superposición** (*superposition*) cuando las dos son distintas de cero. Un número complejo se puede ver como una flecha en el plano: tiene un **módulo** (el largo, $|\alpha|$) y una **fase** (*phase*, el ángulo con el eje horizontal). La probabilidad de medir 0 es $|\alpha|^2$ y la de medir 1 es $|\beta|^2$: es la regla de Born, que el [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html) desarrolla. Dos amplitudes distintas pueden dar las mismas probabilidades: $1/\sqrt2$ y $-1/\sqrt2$ tienen el mismo módulo, pero apuntan en sentidos opuestos. Y esa diferencia, que ninguna probabilidad registra, es lo que se aprovecha.

¿Cómo cambia un qubit? Con una **matriz unitaria** (*unitary matrix*): una matriz compleja $U$ que cumple $U^\dagger U = I$, es decir, que conserva la norma $|\alpha|^2 + |\beta|^2$ (las matrices unitarias, el producto interno y los autovalores se tratan en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html); aquí solo se usan). Dos consecuencias:

- **Es reversible**: $U^{-1} = U^\dagger$. Todo lo que hace una compuerta cuántica se puede deshacer.
- **Admite números negativos y complejos**: no está obligada a tener entradas no negativas.

La compuerta que usamos desde ahora es la **compuerta de Hadamard** (*Hadamard gate*), que se escribe $H$:

$$
H = \frac{1}{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}.
$$

Aplicada a $|0\rangle$ da $|+\rangle = (|0\rangle + |1\rangle)/\sqrt2$, un estado con 50 % y 50 % de probabilidad, igual que la moneda justa. Pero aplícala otra vez:

$$
H\,|{+}\rangle = \frac{1}{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\frac{1}{\sqrt2}\begin{pmatrix}1\\1\end{pmatrix} = \frac12\begin{pmatrix}1+1\\1-1\end{pmatrix} = \begin{pmatrix}1\\0\end{pmatrix}.
$$

La segunda componente es $\tfrac12 - \tfrac12 = 0$: dos contribuciones de signo contrario se **cancelan**. Es la **interferencia** (*interference*), y es el efecto que las probabilidades clásicas no pueden producir. Con la misma operación aplicada dos veces, la moneda clásica sigue en 50 % y 50 %, y la moneda cuántica vuelve a $|0\rangle$ con probabilidad 1.

*Diagrama: **La misma operación dos veces.** Arriba, la matriz estocástica $M$ con $1/2$ en cada entrada: después de una aplicación y de dos queda en $(1/2, 1/2)$. Abajo, la compuerta de Hadamard: después de una aplicación queda en $(1/\sqrt2, 1/\sqrt2)$ y después de dos vuelve a $(1, 0)$, porque en la segunda componente $1/2 - 1/2 = 0$.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-diagrama-3))

> **Laboratorio interactivo: Moneda clásica frente a moneda cuántica: aplica dos veces la misma operación y compara las probabilidades**
>
> Elige el estado inicial y pulsa «Aplicar la moneda»: a la izquierda ves el vector de probabilidades de la moneda clásica; a la derecha, las amplitudes de la cuántica (el color es la fase, que el cap. 2 explica) y el histograma de 1000 mediciones. Con los datos por defecto, la tabla de abajo ya trae los dos primeros pasos: la clásica queda en 0,5 y 0,5 y la cuántica vuelve a $|0\rangle$. Activa el signo menos (la compuerta Z) antes de cada moneda y mira qué pasa con la cuántica en el segundo paso: llega a $|1\rangle$ con probabilidad 1. La clásica no tiene equivalente.
>
> La moneda clásica es la matriz estocástica con 1/2 en cada entrada; la cuántica es la compuerta de Hadamard. Aplicadas una vez dan lo mismo (50 % y 50 %). Aplicadas dos veces se separan: la clásica sigue en 50/50 porque ya olvidó de dónde venía, y la cuántica vuelve al punto de partida con probabilidad 1. Activa el signo menos y la cuántica llega a |1⟩: la clásica no tiene nada equivalente, porque una probabilidad no puede ser negativa.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-lab-2

Un comentario sobre qué es y qué no es «lo cuántico» aquí. No se está afirmando que una moneda se vuelva mágica. Se está afirmando que el modelo de cálculo cambia: los estados son vectores de amplitudes complejas y las operaciones son unitarias. Lo demás del curso (compuertas, entrelazamiento, algoritmos) sale de ese cambio de reglas. La física detrás, de la que aquí no hace falta nada más, dice que esas son las reglas de la naturaleza a escala atómica.

## Interferencia: el interferómetro de Mach-Zehnder

Hay un experimento que muestra la interferencia con luz y se puede reproducir con la compuerta de la sección anterior. El **interferómetro de Mach-Zehnder** (*Mach-Zehnder interferometer*) tiene un **divisor de haz** (*beam splitter*), un cristal semiplateado que deja pasar la mitad de la luz y refleja la otra mitad; dos espejos; un segundo divisor; y dos **detectores** (*detectors*), $D_0$ y $D_1$. Se envía **un fotón** (*photon*, la partícula de luz) a la vez.

Con un solo divisor (el segundo quitado) cada detector mira un brazo. El fotón llega a $D_0$ o a $D_1$, 50 % y 50 %, como una moneda. Eso sugiere que cada fotón «eligió» un brazo. Pero pon el segundo divisor y los dos brazos se juntan otra vez: **todos** los fotones llegan a $D_0$ y ninguno a $D_1$. Si cada fotón hubiera elegido un brazo, el segundo divisor lo mandaría a $D_0$ o a $D_1$ al azar, y saldría 50 % y 50 % otra vez. No sale. Y no cambia si envías los fotones de uno en uno, tan separados en el tiempo que dos nunca coinciden: el fotón interfiere consigo mismo.

> **Imagínalo así.** Piensa en dos piedras que caen a la vez en una piscina. Cada una levanta olas circulares. Donde dos crestas se encuentran, el agua sube el doble; donde una cresta se encuentra con un valle, el agua queda quieta. La suma de las alturas, con signo, es lo que decide cuánto se mueve el agua. En el interferómetro, el «agua» es la amplitud de cada ruta, y la probabilidad es qué tan fuerte se mueve en el detector.

Las amplitudes explican el resultado. Llama $|0\rangle$ al brazo de abajo y $|1\rangle$ al de arriba. El primer divisor es una compuerta de Hadamard: deja al fotón en $(|0\rangle + |1\rangle)/\sqrt2$, con amplitud $1/\sqrt2$ en cada brazo. El segundo divisor mezcla otra vez. Hacia $D_0$ llegan dos rutas, cada una con amplitud $\tfrac1{\sqrt2}\cdot\tfrac1{\sqrt2} = \tfrac12$, que **se suman**: $\tfrac12 + \tfrac12 = 1$. Hacia $D_1$ llegan otras dos con amplitudes $\tfrac12$ y $-\tfrac12$, que se **cancelan**. Probabilidades: $1^2 = 100\,\%$ en $D_0$ y $0^2 = 0\,\%$ en $D_1$. Si las rutas fueran probabilidades se sumarían $\tfrac14 + \tfrac14 = \tfrac12$ en cada detector. Las amplitudes se suman antes de elevar al cuadrado, y de ahí sale la diferencia.

Un detalle honesto: en el aparato real las reflexiones introducen factores de fase (un divisor simétrico se describe con $\frac1{\sqrt2}\begin{pmatrix}1&i\\i&1\end{pmatrix}$, no con $H$), así que qué detector se ilumina depende de cómo se midan los caminos. Elegimos las fases para que sea $D_0$; el efecto físico (cancelación o suma) es el mismo.

Ahora pon un **desfasador** (*phase shifter*) en el brazo de arriba, un vidrio que retrasa la onda un ángulo $\varphi$. La amplitud de ese brazo se multiplica por $e^{i\varphi}$ y el segundo divisor da

$$
\left(\frac{1+e^{i\varphi}}{2},\ \frac{1-e^{i\varphi}}{2}\right), \qquad P(D_0) = \left|\frac{1+e^{i\varphi}}{2}\right|^2 = \cos^2\frac{\varphi}{2}.
$$

Con $\varphi = 0°$ todo va a $D_0$; con $\varphi = 180°$, todo a $D_1$; con $90°$, mitad y mitad. Cambiar un ángulo en un brazo mueve los fotones de un detector a otro sin que nada «pase» por el otro brazo en forma de partícula: es la interferencia de ondas de probabilidad.

*Diagrama: **Interferómetro de Mach-Zehnder.** Arriba, con los dos divisores: las rutas hacia $D_0$ tienen amplitudes $1/2$ y $1/2$ y suman 1; las rutas hacia $D_1$ tienen $1/2$ y $-1/2$ y suman 0. Abajo, sin el segundo divisor, cada detector queda sobre un brazo y recibe el 50 %. El brillo de las líneas indica la probabilidad de cada tramo.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-diagrama-2))

> **Laboratorio interactivo: Mach-Zehnder: pon o quita el segundo divisor de haz y mira cómo la interferencia manda todos los fotones a un detector**
>
> Con el segundo divisor puesto y $\varphi = 0°$ lanza 1000 fotones: llegan 1000 a D0 y 0 a D1. Quita el segundo divisor: 480 y 520 (la semilla está fija, así que siempre salen esos números). Vuelve a ponerlo y mueve $\varphi$: la probabilidad de D0 es $\cos^2(\varphi/2)$ y el panel de amplitudes muestra cómo la suma pasa de constructiva a destructiva. Con «Un fotón» envías de a uno y ves cómo se va armando el histograma.
>
> Con el segundo divisor puesto y φ = 0° las dos rutas hacia D1 se cancelan y todos los fotones llegan a D0. Quita el segundo divisor: 50 % y 50 %, como si cada fotón hubiera elegido un brazo. Pon el divisor otra vez y mueve φ: la probabilidad de D0 sigue cos²(φ/2). Los 1000 fotones usan una semilla fija, así que los conteos por defecto son siempre los mismos.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-lab-1

### Práctica (en el navegador): Haz interferencia en Quirk, un simulador cuántico público del navegador

**Quirk** (`https://algassert.com/quirk`) es un simulador de circuitos gratuito, sin registro y sin instalar nada, de Craig Gidney. Las dos compuertas $H$ del circuito hacen de los dos divisores de haz.

1. Abre [este circuito de Quirk](https://algassert.com/quirk#circuit={%22cols%22:[[%22H%22],[%22H%22]]}): un cable (el primero, arriba) con dos compuertas $H$ seguidas.
2. Mira a la derecha del circuito: la burbuja «Chance» dice «Off» (probabilidad de medir 1 igual a 0) y el cuadro de amplitudes finales muestra un círculo lleno en $|0\rangle$.
3. Arrastra la segunda $H$ fuera del circuito (o pulsa «Undo»): ahora el cable queda en la mitad, y la burbuja marca 50 %.
4. Abre [este otro](https://algassert.com/quirk#circuit={%22cols%22:[[%22H%22],[%22Z%22],[%22H%22]]}): $H$, $Z$, $H$. La compuerta $Z$ cambia el signo de la amplitud de $|1\rangle$, lo que hace de desfasador de $180°$.

**Qué observar:** con $H, H$ el qubit vuelve a $|0\rangle$ con probabilidad 1: los dos caminos hacia $|1\rangle$ se cancelan, como en $D_1$. Con una sola $H$ quedan 50 % y 50 %. Con $H, Z, H$ la probabilidad de $|1\rangle$ es 100 %: el signo cambió qué rutas se suman. Quirk dibuja el primer qubit arriba, como el simulador del curso; con un solo qubit no importa el orden de los bits.

## Historia: Feynman, Deutsch, Shor y Grover

La idea no nació para romper claves. Nació de una pregunta de física. En 1980 **Paul Benioff** describió una máquina de Turing cuyo funcionamiento obedece las leyes de la mecánica cuántica. En 1981 **Richard Feynman** dio una charla (publicada en 1982 como «Simulating Physics with Computers») con una observación muy concreta: simular un sistema cuántico de $n$ partículas en un computador clásico necesita guardar unos $2^n$ números, y eso se vuelve imposible muy pronto. Su propuesta fue invertir el razonamiento: si la naturaleza hace ese cálculo sin esfuerzo, construyamos un computador que use los mismos recursos. Los sistemas que no se pueden simular eficientemente en un computador clásico se pueden simular en uno cuántico: ese es todavía hoy el primer uso que tienen en mente casi todos los grupos (química y materiales; el [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html) vuelve sobre él).

En 1985 **David Deutsch** definió la **máquina de Turing cuántica** (*quantum Turing machine*): el modelo universal de cálculo cuántico, equivalente en poder a las unitarias que usamos. Un año antes, en 1984, **Bennett y Brassard** habían publicado el protocolo **BB84**, la primera aplicación de lo cuántico a algo práctico (acordar claves, que se explica a fondo en [Criptografía](https://aaramirez.github.io/criptografia/12-poscuantica.html)). Había otra idea más vieja, la «codificación conjugada» de **Stephen Wiesner**, escrita hacia 1970 y publicada en 1983, el antecedente de BB84.

Faltaban los algoritmos. En 1992 **Deutsch y Jozsa** dieron el primer problema (artificial) en el que un circuito cuántico responde con exactitud usando exponencialmente menos consultas que cualquier algoritmo clásico determinista; en 1993 **Bernstein y Vazirani** lo afinaron, y en 1994 **Simon** dio otro, con una estructura de período que inspiró el golpe siguiente. En 1994 **Peter Shor** presentó el algoritmo que **factoriza números enteros y calcula logaritmos discretos en tiempo polinomial**: convirtió un tema de especialistas en un problema de seguridad (qué cae con Shor se resume en [Criptografía, cap. 12](https://aaramirez.github.io/criptografia/12-poscuantica.html)). En 1996 **Lov Grover** mostró que buscar en una lista sin estructura de $N$ elementos cuesta del orden de $\sqrt N$ consultas, no $N$: una ganancia cuadrática.

Entre medio apareció la objeción más seria: ¿cómo se protege un cálculo tan frágil del ruido? En 1995 y 1996 **Shor** y **Steane** dieron los primeros códigos de corrección de errores cuánticos, y en 1997 **Kitaev** el código tórico, el abuelo del código de superficie. En 2000 **David DiVincenzo** listó los criterios que debe cumplir un hardware, y en 2001 un grupo de IBM y Stanford (Vandersypen y otros) factorizó 15 con una máquina de resonancia magnética nuclear de siete qubits, un hito pequeño pero real. Desde entonces el campo pasó de los experimentos de laboratorio a los chips.

*Diagrama: **Una línea de tiempo.** De la propuesta de simular la física (1980-1982) a los algoritmos de los noventa (Deutsch-Jozsa, Shor, Grover), la corrección de errores (1995-1997) y los primeros chips que se sacan de los laboratorios (2019 y 2024), con las últimas estimaciones de qubits necesarios para romper RSA-2048.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-diagrama-4))

La era actual la bautizó **John Preskill** en 2018 con la sigla **NISQ** (*noisy intermediate-scale quantum*, cuántico ruidoso de escala intermedia): máquinas de unos 50 a unos cientos de qubits que todavía no corrigen errores. En 2019 el chip **Sycamore** de Google (53 qubits) hizo un cálculo de muestreo que su equipo dijo que un supercomputador clásico tardaría miles de años en simular; IBM respondió que con otro método serían días, y los métodos clásicos posteriores bajaron aún más el tiempo. En 2020 el experimento óptico **Jiuzhang** hizo algo parecido con fotones. En diciembre de 2024 el chip **Willow** de Google (105 qubits) mostró que, al agrandar un código de corrección de errores, el error lógico **baja** en lugar de subir: el primer resultado «por debajo del umbral» a esa escala. En cuanto a qué se necesita para romper **RSA** (*Rivest-Shamir-Adleman*, cifrado de clave pública) con claves de 2048 bits: en 2019 Gidney y Ekerå estimaron unos 20 millones de qubits ruidosos y 8 horas; en 2025 Gidney bajó la cifra a menos de un millón de qubits y menos de una semana. Los chips más grandes tienen hoy del orden de cien a mil qubits físicos. El [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html) resume dónde estamos.

## Lo que no es: ni paralelismo mágico ni un computador más rápido para todo

Con lo que ya sabes se pueden desmontar tres ideas muy repetidas.

**«Prueba todas las respuestas a la vez.»** Una superposición de $n$ qubits tiene $2^n$ amplitudes, y es cierto que un circuito las transforma todas con una sola pasada. Pero al **medir** se obtiene **una** cadena de $n$ bits, al azar, con probabilidad $|\text{amplitud}|^2$. Si no hicieras nada más, medir te daría una respuesta al azar, tan útil como tirar monedas. El arte de un algoritmo cuántico es **organizar la interferencia** para que las amplitudes de las respuestas incorrectas se cancelen y la de la correcta se refuerce antes de medir (eso hace Grover en el [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html)). Además, aunque el estado tenga $2^n$ amplitudes, un resultado de medición solo entrega $n$ bits: la **cota de Holevo** (*Holevo bound*) dice que $n$ qubits no pueden transmitir más de $n$ bits clásicos.

**«Es más rápido para todo.»** No. Las ganancias conocidas son específicas. Shor es una ganancia **exponencial** para factorizar (aunque no se ha demostrado que no exista un algoritmo clásico rápido); Grover es **cuadrática** y se sabe que es óptima; simular sistemas cuánticos es el caso original. Para los problemas **NP-completos** (*NP-complete*, los más difíciles de la clase **NP**, la de los problemas cuya solución se comprueba en tiempo polinomial; la clase **P** reúne los que también se resuelven en ese tiempo) no se espera una ganancia exponencial: en 1997 **Bennett, Bernstein, Brassard y Vazirani** demostraron que con un **oráculo** (*oracle*, una caja negra que solo responde consultas) la búsqueda no puede hacerse en menos de $\sim\sqrt N$ consultas (la clase de problemas que resuelve un computador cuántico en tiempo polinomial con error acotado se llama **BQP** (*bounded-error quantum polynomial time*), y se compara con P y NP en el [capítulo 6](https://aaramirez.github.io/computacion-cuantica/06-primeros-algoritmos.html); la complejidad clásica está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html)).

**«Va a reemplazar mi computador.»** Tampoco. No acelera un servidor web, un procesador de texto ni una base de datos, y tiene costos propios: hay que **cargar los datos** en amplitudes (el problema de la carga de datos), hay que enfriar los chips superconductores cerca del cero absoluto, y hay que corregir errores con muchos qubits físicos por cada qubit útil. Lo razonable es verlo como un **acelerador** para problemas con la estructura correcta, junto a los procesadores y las **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico) de hoy.

> **Un caso real.** **Cómo lo ve un operador de nube.** Los operadores de nube que ofrecen acceso a computadores cuánticos los presentan como un servicio de laboratorio: se mandan circuitos pequeños, se pagan o se usan con cuota gratuita, y vuelven histogramas de mediciones, no resultados de producción. Cuando el área de ciberseguridad de una empresa lee «computación cuántica», casi siempre se refiere a lo contrario de un servicio: a que dentro de unos años una máquina grande rompa la criptografía de clave pública, y de ahí la urgencia de migrar (el tema de [Criptografía, cap. 12](https://aaramirez.github.io/criptografia/12-poscuantica.html)). Es un buen resumen del estado actual: casi nada práctico hoy, mucha planificación.

## El simulador que recorre el curso

Un simulador de circuitos cuánticos recorre todo el curso y se arma capítulo a capítulo. Cada laboratorio es un fragmento independiente, pero todos comparten la misma apariencia y el mismo cálculo por dentro. Son cuatro vistas del mismo estado:

1. **El circuito**: cables horizontales, uno por qubit, con el rótulo $q_0$ arriba; las compuertas son cuadrados con su letra; el punto negro es el control de una compuerta controlada; el medidor es una compuerta de medición.
2. **Las amplitudes**: una barra por estado base, con rótulo como $|101\rangle$; el **largo** es el módulo $|\alpha|$ y el **color** es la fase, con una rueda de leyenda (fase 0 en rojo, $\pi/2$ en verde amarillento, $\pi$ en cian). Ya lo viste en los laboratorios de este capítulo.
3. **El histograma** de 1000 mediciones, con una semilla fija: los mismos datos dan siempre los mismos conteos (por ejemplo, 1000 mediciones de $|+\rangle$ dan 480 ceros y 520 unos).
4. **La esfera de Bloch**, que desde el [capítulo 2](https://aaramirez.github.io/computacion-cuantica/02-qubit-y-medicion.html) muestra el estado de un qubit como un punto.

Las convenciones son las mismas en todos los capítulos. El qubit 0 es el cable de **arriba** y el bit de la **izquierda** del ket: en $|q_0 q_1 \ldots q_{n-1}\rangle$, aplicar $X$ al primero de dos qubits da $|10\rangle$. Es el orden de Nielsen y Chuang; **Qiskit** (la biblioteca de IBM, que se usa desde el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html)) usa el orden contrario, y ahí se explica. Los números llevan coma decimal en el texto.

*Diagrama: **El simulador del curso.** Arriba a la izquierda, el circuito; debajo, las amplitudes con su color de fase y el histograma de 1000 tiros; a la derecha, la esfera de Bloch de un qubit. La franja de abajo dice qué capítulo agrega cada pieza.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html#01-diagrama-5))

Qué no es este curso: no enseña física cuántica (no hace falta), y la matemática de álgebra lineal que usa se repasa en una línea cuando aparece. Qué sí es: el modelo de cálculo, con un simulador a mano para jugar con él. Si quieres más práctica, el simulador **Quirk** de arriba es el compañero ideal (gratuito, en el navegador): ya lo usaste; el [capítulo 12](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html) le dedica una práctica propia.

### Práctica (en el navegador): Lee las vistas del simulador en Quirk con un qubit en $|+\rangle$

Quirk muestra en el mismo circuito tres de las cuatro vistas de este curso: la probabilidad, la esfera de Bloch y las amplitudes.

1. Abre [este circuito](https://algassert.com/quirk#circuit={%22cols%22:[[%22H%22]]}): una sola compuerta $H$ sobre el primer cable.
2. A la derecha, la burbuja «Chance» marca 50 %: es el histograma, en versión de una sola barra.
3. El globo pequeño es la esfera de Bloch del cable; la flecha apunta hacia un costado (el eje $x$).
4. El cuadro de «Final amplitudes» tiene dos círculos de igual tamaño; cada uno tiene una flecha: su dirección es la fase.
5. Agrega a la derecha de la $H$ una compuerta $S$ y después una $T$ (están en la caja de herramientas de arriba: arrastra cada una hasta el cable) y mira qué se mueve y qué no.

**Qué observar:** con $H$ las dos amplitudes tienen igual tamaño y la misma fase, y el punto de Bloch queda sobre el eje $x$. Al agregar $S$ y $T$ la probabilidad sigue en 50 % (el tamaño de las amplitudes no cambia), pero la flecha de la segunda amplitud gira y el punto de Bloch recorre el ecuador. Esa es la diferencia entre módulo y fase que el capítulo 2 hace explícita; una $S$ sola sobre $|0\rangle$ no cambiaría nada visible.

## La idea clave

Las probabilidades de la vida diaria solo se suman: dar más caminos hacia un resultado nunca lo hace menos probable. Las amplitudes de un qubit son números complejos que **también se restan**, y un circuito cuántico se diseña para que los caminos hacia las respuestas equivocadas se cancelen. **Las probabilidades solo se suman; las amplitudes también se restan, y de eso vive la computación cuántica.** El capítulo 2 da el modelo del qubit con todo detalle: cómo se escribe, cómo se dibuja en la esfera de Bloch y qué pasa exactamente al medirlo.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un bit probabilístico en $(1/2, 1/2)$ y un qubit en $(|0\rangle + |1\rangle)/\sqrt2$, si al medirlos los dos dan 50 % y 50 %?**
  Respuesta: Que el bit probabilístico ya vale 0 o 1 y el vector solo registra lo que ignoras, mientras que las amplitudes del qubit se pueden combinar de nuevo con una operación unitaria. Aplicar $H$ otra vez devuelve el qubit a $|0\rangle$ con probabilidad 1; aplicar la moneda otra vez al bit probabilístico lo deja en 50 % y 50 %.
- **¿Por qué una matriz estocástica no puede producir interferencia?**
  Respuesta: Porque sus entradas son no negativas y las probabilidades solo se suman: una ruta hacia un resultado no puede restar a otra. Las amplitudes pueden ser negativas o complejas, y por eso las rutas pueden cancelarse.
- **En el Mach-Zehnder con los dos divisores y $\varphi = 0°$, ¿qué probabilidad tiene $D_1$ y por qué?**
  Respuesta: Cero. Las dos rutas hacia $D_1$ llegan con amplitudes $1/2$ y $-1/2$ y se cancelan: $(1/2 - 1/2)^2 = 0$. Las dos hacia $D_0$ valen $1/2$ y $1/2$ y suman 1.
- **¿Cuánto vale $P(D_0)$ en el interferómetro si el desfasador es de $90°$?**
  Respuesta: $\cos^2(45°) = 1/2$: la mitad de los fotones llega a cada detector.
- **¿Por qué «probar todas las respuestas a la vez» es una descripción engañosa?**
  Respuesta: Porque medir da una sola cadena de bits al azar; lo que importa es que la interferencia refuerce la respuesta correcta antes de medir. Además, $n$ qubits solo entregan $n$ bits clásicos al medirlos.
- **¿Qué ventaja tiene el algoritmo de Grover frente a la búsqueda clásica y qué ventaja tiene el de Shor?**
  Respuesta: Grover busca en $N$ elementos con unas $\sqrt N$ consultas (una ganancia cuadrática, óptima); Shor factoriza en tiempo polinomial (una ganancia exponencial respecto de los mejores algoritmos clásicos conocidos).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el experimento de Elitzur y Vaidman (la «prueba de bombas»), y qué dice sobre el fotón que interfiere consigo mismo?
   Pista: busca «Elitzur-Vaidman bomb tester».
2. ¿Qué relación hay entre la clase BQP y la ventaja práctica de un computador cuántico, y por qué estar en BQP no basta para ganarle a un clásico?
   Pista: busca «BQP quantum advantage practical end-to-end speedup».
3. ¿Cómo se demuestra la cota de Holevo, y qué papel tiene la matriz densidad en la prueba?
   Pista: busca «Holevo bound proof von Neumann entropy accessible information».
4. ¿Cómo se calcula la matriz de un divisor de haz real a partir de la conservación de la energía, y por qué sale con unidades imaginarias?
   Pista: busca «beam splitter unitary matrix derivation energy conservation phase».

## Para saber más

### Para saber más

- [Feynman: Simulating Physics with Computers (1982)](https://link.springer.com/article/10.1007/BF02650179) · el artículo que propone el computador cuántico, en inglés
- [Shor: Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/abs/quant-ph/9508027) · el artículo original, en inglés
- [Grover: A fast quantum mechanical algorithm for database search](https://arxiv.org/abs/quant-ph/9605043) · el artículo de 1996, en inglés
- [Preskill: Quantum Computing in the NISQ era and beyond](https://arxiv.org/abs/1801.00862) · el artículo que nombró la era actual, en inglés
- [Qiskit / IBM Quantum Learning: Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information) · un curso gratuito de los mismos temas, en inglés
- [Quirk](https://algassert.com/quirk) · el simulador de circuitos del navegador, gratuito y sin registro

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

---

# El algoritmo de Shor

*Factorizar un número grande es difícil para un computador clásico y es lo que protege a RSA, el cifrado de clave pública más extendido. En 1994 Peter Shor mostró que un computador cuántico lo hace en tiempo polinomial. El truco tiene dos mitades: una reducción clásica, que convierte factorizar en encontrar el período de aˣ mod N, y una mitad cuántica, que encuentra ese período con la estimación de fase y la QFT del capítulo anterior. En este capítulo demuestras la reducción, armas el circuito para factorizar 15 y 21, lees el resultado con fracciones continuas (un método para hallar la fracción de denominador pequeño más cercana a un número) y calculas cuántos qubits harían falta para romper RSA-2048.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/09-shor.html.

El material de Computación está en proceso de curado: puede tener errores.

Hilo del curso: con la [transformada de Fourier cuántica (QFT) y la estimación de fase](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html) el simulador ya sabe leer una fase escondida. Este capítulo las conecta con aritmética modular y obtiene el algoritmo que dio origen al campo. Los dos laboratorios factorizan 15 y 21 simulando de verdad los qubits del circuito.

## De factorizar a encontrar el orden: la reducción clásica

Factorizar $N = p\,q$ (dos primos grandes) es lo que protege a RSA (Rivest, Shamir y Adleman, el cifrado de clave pública más extendido), como se vio en [Criptografía](https://aaramirez.github.io/criptografia/07-rsa.html). Hasta hoy no se conoce un algoritmo clásico eficiente. Shor (1994, [artículo](https://arxiv.org/abs/quant-ph/9508027)) mostró que no hace falta factorizar directamente: basta resolver otro problema, que un computador cuántico sí resuelve bien.

Elige un número $a$ entre 2 y $N-1$ con $\gcd(a, N) = 1$: el **máximo común divisor** (mcd, *greatest common divisor*, que en las fórmulas se escribe $\gcd$) de $a$ y $N$ es 1. Las potencias $a^0, a^1, a^2, \ldots \bmod N$ terminan por repetirse, y la sucesión es **periódica**. El **orden** (*order*) de $a$ módulo $N$ es el menor $r > 0$ con $a^r \equiv 1 \pmod N$. (Repaso de congruencias en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html) y [teoría de números](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html).)

Con $N = 15$ y $a = 7$: $7^0, 7^1, 7^2, 7^3, 7^4 = 1, 7, 4, 13, 1$ módulo 15. La sucesión se repite cada $r = 4$.

> **Imagínalo así.** Un reloj de $N$ horas: multiplicas una y otra vez por $a$ y miras dónde cae la manecilla. Tarde o temprano vuelve a la hora 1, y la cantidad de pasos que tarda es el orden. Averiguarlo a mano exige recorrer el ciclo, que puede tener unos $N$ pasos (exponencial en los dígitos de $N$); la parte cuántica lo mide de una vez, como se mide la frecuencia de una nota sin recorrer cada vibración.

El orden da los factores con este argumento. Si $r$ es par, $a^r - 1 = (a^{r/2} - 1)(a^{r/2} + 1)$ es múltiplo de $N$. Si además $a^{r/2} \not\equiv \pm 1$, entonces $N$ divide al producto pero no a ningún factor, así que cada primo de $N$ queda repartido y $\gcd(a^{r/2} \pm 1, N)$ son factores propios.

**Teorema 9.1** (Reducción de factorizar a encontrar el orden). Sea $N$ impar compuesto y $a$ con $\gcd(a, N) = 1$ y orden $r$.

1. Si $r$ es par y $a^{r/2} \not\equiv -1 \pmod N$, entonces $\gcd(a^{r/2} - 1, N)$ y $\gcd(a^{r/2} + 1, N)$ son factores no triviales de $N$.
2. Si $N$ no es potencia de un primo y $a$ se elige al azar entre los coprimos con $N$, esa condición se cumple con probabilidad de al menos $1/2$.

**Demostración · [Teorema 9.1](https://aaramirez.github.io/computacion-cuantica/09-shor.html#c9-reduccion).** *Parte 1.* Sea $x = a^{r/2}$. Por definición de orden, $x^2 = a^r \equiv 1$, luego $N \mid (x-1)(x+1)$. Como $r/2 < r$ y $r$ es el menor exponente positivo con $a^r \equiv 1$, se tiene $x \not\equiv 1$, y por hipótesis $x \not\equiv -1$. Entonces $N \nmid (x-1)$ y $N \nmid (x+1)$. Sea $g = \gcd(x-1, N)$. Si $g = 1$, de $N \mid (x-1)(x+1)$ saldría $N \mid (x+1)$ (lema de Euclides generalizado), contradicción; si $g = N$, entonces $N \mid x-1$, también contradicción. Luego $1 < g < N$. Lo mismo para $\gcd(x+1, N)$.

*Parte 2.* Escribe $N = p_1^{e_1}\cdots p_k^{e_k}$ con $k \ge 2$ primos impares distintos. Por el teorema chino del resto, elegir $a$ al azar módulo $N$ equivale a elegir $a_i$ al azar e independientes módulo cada $p_i^{e_i}$. Sea $r_i$ el orden de $a_i$, así que $r = \mathrm{mcm}(r_i)$, y sea $d_i$ el exponente de 2 en $r_i$.

*Afirmación:* si $r$ es impar o $a^{r/2} \equiv -1 \pmod N$, entonces todos los $d_i$ son iguales. Si $r$ es impar, cada $r_i \mid r$ es impar y todos $d_i = 0$. Si $a^{r/2} \equiv -1$, entonces $a_i^{r/2} \equiv -1 \not\equiv 1 \pmod{p_i^{e_i}}$ (porque $p_i$ es impar), de modo que $r_i \nmid r/2$ pero $r_i \mid r$: $r_i$ contiene todas las potencias de 2 de $r$, y $d_i$ es el exponente de 2 en $r$ para todo $i$.

Falta acotar la probabilidad de que todos los $d_i$ coincidan. El grupo de unidades módulo $p_1^{e_1}$ es cíclico de orden par $\varphi_1$, con $2^{s}$ la mayor potencia de 2 que lo divide ($s \ge 1$). En un grupo cíclico, exactamente la mitad de los elementos (los que no son cuadrados) tienen $d_1 = s$, y los demás tienen $d_1 < s$. Fija $a_2, \ldots, a_k$: eso fija un valor $D = d_2$. La probabilidad de que $d_1 = D$ es $\tfrac12$ si $D = s$, es $\le \tfrac12$ si $D < s$ (ese valor comparte con otros la mitad restante) y $0$ si $D > s$. Luego la probabilidad de la afirmación es $\le \tfrac12$, y la de que sirva el $a$ elegido es $\ge \tfrac12$. $\blacksquare$

∎

Lo que sigue es un algoritmo con cuatro pasos y solo uno cuántico:

1. Elegir $a$ al azar. Si $\gcd(a, N) > 1$, ya hay un factor y se termina (con $N$ de 2048 bits es casi imposible que ocurra).
2. **Encontrar el orden $r$ de $a$ módulo $N$** (el paso cuántico).
3. Si $r$ es impar o $a^{r/2} \equiv -1$, volver al paso 1: la probabilidad de fallar es $\le 1/2$, así que bastan unos pocos intentos.
4. Calcular $\gcd(a^{r/2} \pm 1, N)$: son los factores.

*Diagrama: **El algoritmo de Shor de punta a punta.** A la izquierda, la parte clásica: elegir $a$ y comprobar $\gcd(a, N) = 1$. En el centro, el único paso cuántico, con la estimación de fase aplicada a la multiplicación por $a$ módulo $N$ y la medición de un $y$. A la derecha, de nuevo clásica: las fracciones continuas convierten $y/2^t$ en un candidato a $r$ y los $\gcd$ dan los factores. Si el candidato falla, la flecha verde vuelve a empezar.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-diagrama-1))

*Diagrama: **El ciclo de $7^x \bmod 15$.** Las potencias de 7 módulo 15 son $1, 7, 4, 13$ y luego repiten: el orden es $r = 4$. Con $x = r/2 = 2$ se tiene $7^2 = 49 \equiv 4$, que no es $\pm1$, y $\gcd(4-1, 15) = 3$ y $\gcd(4+1, 15) = 5$ dan los factores.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-diagrama-2))

## Exponenciación modular como circuito

El paso cuántico necesita implementar la compuerta $U_a$ que multiplica por $a$ módulo $N$:

$$
U_a\,|x\rangle = |a\,x \bmod N\rangle \qquad (0 \le x < N).
$$

Es una permutación de los estados $|0\rangle, \ldots, |N-1\rangle$ (invertible porque $\gcd(a, N) = 1$), y por tanto unitaria. Se escribe $x$ con $n = \lceil \log_2 N \rceil$ qubits (para $N = 15$, 4 qubits, el **registro de trabajo**, *work register*: los qubits donde vive $x$).

Lo que se necesita para la estimación de fase es $U_a^{2^j}$ controlada, para $j = 0, \ldots, t-1$. Y aquí el truco: $U_a^{2^j} = U_{a^{2^j} \bmod N}$, y el número $a^{2^j} \bmod N$ se calcula **clásicamente**, elevando al cuadrado $j$ veces módulo $N$, antes de armar el circuito. Para $a = 7$ y $N = 15$: $7, 4, 1, 1, \ldots$ ($7^2 = 49 \equiv 4$, $4^2 = 16 \equiv 1$, y después sigue 1). Con ese valor cada compuerta es una multiplicación modular controlada por un número conocido.

Cada una se arma con sumas modulares controladas, y estas con sumadores reversibles: un circuito de unas $O(n^2)$ compuertas por multiplicación con las técnicas escolares, o $O(n \log n)$ con las rápidas. Se necesitan $t \approx 2n$ multiplicaciones controladas, así que el circuito entero tiene del orden de $n^3$ compuertas con las técnicas más simples (Shor demostró polinomial; hoy hay circuitos con $O(n^2 \log n)$). Para $n = 2048$, el orden de $10^{10}$ compuertas, no $2^{2048}$: ahí está la ventaja exponencial.

Para 15, en la práctica, las compuertas controladas son pequeñas: $U_7$ y $U_4$ (de 4 qubits) y las demás, la identidad. Los laboratorios y la práctica de este capítulo las construyen como permutaciones.

*Diagrama: **El circuito de Shor para $N = 15$ y $a = 7$.** Ocho qubits de lectura ($t = 8$, porque $2^8 = 256 > 15^2$) y cuatro de trabajo, en $|0001\rangle = |1\rangle$. Con el orden del curso, $q_0$ (arriba) es el bit más significativo: tras una Hadamard, el qubit de lectura $q_k$ controla $U^{2^{7-k}}$, es decir, $q_0$ controla $U^{2^7}$ y $q_7$ (abajo) controla $U^{2^0}$. Como $7^{2^j} \bmod 15 = 7, 4, 1, 1, \ldots$ para $j = 0, 1, 2, \ldots$, $q_7$ multiplica por 7, $q_6$ por 4 y $q_0$ a $q_5$ por 1 (la identidad). Después, la QFT inversa sobre la lectura y la medición de los ocho qubits da un $y$. (El script de Qiskit de la práctica usa el orden contrario, el de Qiskit, con $q_0$ como bit menos significativo.)* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-diagrama-3))

## Encontrar el orden con estimación de fase

Aquí se aplica el [capítulo 8](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html). La compuerta $U_a$ es unitaria y tiene autovectores explícitos. Para cada $s = 0, \ldots, r-1$ define

$$
|u_s\rangle = \frac{1}{\sqrt{r}} \sum_{k=0}^{r-1} e^{-2\pi i\,sk/r}\,|a^k \bmod N\rangle .
$$

Al aplicar $U_a$, el estado $|a^k\rangle$ pasa a $|a^{k+1}\rangle$ y, como $a^r \equiv 1$, el último vuelve al primero. Reindexando la suma,

$$
U_a|u_s\rangle = \frac{1}{\sqrt r}\sum_{k} e^{-2\pi i\,sk/r}\,|a^{k+1}\rangle = e^{2\pi i\,s/r}\,|u_s\rangle,
$$

un autovector de fase $\varphi = s/r$. Una QPE (*quantum phase estimation*, estimación de fase) sobre $U_a$ y $|u_s\rangle$ daría una estimación de $s/r$ y de ella se leería $r$. El problema: **no se sabe preparar $|u_s\rangle$**, pues requiere conocer $r$. La salida elegante es que no hace falta:

$$
\frac{1}{\sqrt r}\sum_{s=0}^{r-1}|u_s\rangle = |1\rangle .
$$

(Las fases de la suma cancelan salvo para $k = 0$.) Entonces, el estado trivial $|1\rangle = |0\ldots01\rangle$ del registro de trabajo es una superposición uniforme de los $|u_s\rangle$, y la QPE medirá $s/r$ para un $s$ **al azar** entre $0$ y $r-1$, cada uno con probabilidad $1/r$. Basta con ese $s/r$ para recuperar $r$, como se ve en la sección siguiente.

Con $t$ qubits de lectura, el resultado de la medición $y$ está cerca de $2^t\,s/r$: la distribución de probabilidades es la de la estimación de fase, con picos cerca de los múltiplos de $2^t/r$. Con $N = 15$, $a = 7$ ($r = 4$) y $t = 8$: $2^8/4 = 64$ y los picos son **exactos** en $y = 0, 64, 128, 192$, cada uno con probabilidad $1/4$ (corresponden a $s = 0, 1, 2, 3$). Con $N = 21$, $a = 2$ ($r = 6$) y $t = 9$, 6 no divide a 512 y los picos son aproximados, como en la fase $1/3$ del capítulo 8.

> **Laboratorio interactivo: Shor para N = 15: mide el circuito completo, mira los picos y factoriza con lo que sale**
>
> El laboratorio simula de verdad los 12 qubits del circuito de Shor para N = 15 y a = 7 (8 de lectura y 4 de trabajo). Pulsa «Medir una vez» para obtener un y como en un computador cuántico, o «1000 mediciones» para ver el histograma: cuatro picos en 0, 64, 128 y 192, de probabilidad 1/4. Mira la tabla de fracciones continuas y los máximos comunes divisores: con y = 64 o 192 sale r = 4 y los factores 3 y 5; con y = 128 sale r = 2, que falla, y con y = 0 sale r = 1. Cambia la base a o pasa a N = 21 (14 qubits).
>
> El circuito está simulado entero con el núcleo del curso: H en los qubits de lectura, la multiplicación modular controlada por a^(2^j) (la parte que en un computador real cuesta casi todas las compuertas), la QFT inversa y la medición del registro de lectura. Con N = 15 y a = 7 salen 0, 64, 128 y 192, cada uno con probabilidad 1/4. Las fracciones continuas convierten y/2ᵗ en un candidato a orden r; solo sirve si aʳ ≡ 1, r es par y a^(r/2) ≢ −1 (mod N). «Medir una vez» usa un generador con semilla fija: el orden de los resultados es siempre el mismo. Con a = 14 (o cualquier a con mcd(a, N) > 1) no hace falta el computador cuántico.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-lab-1

## Fracciones continuas: del resultado medido al período

La medición da $y$, y se sabe que $y/2^t \approx s/r$ para algún $s$. Hay que **recuperar $r$**, que es el denominador de $s/r$ (en su forma irreducible; ver el aviso al final). Lo clave es que $s/r$ **no** es una fracción cualquiera: tiene denominador $r < N$, y las fracciones con denominador pequeño son muy separadas. Entre dos fracciones distintas $s/r$ y $s'/r'$ con $r, r' < N$:

$$
\left|\frac{s}{r} - \frac{s'}{r'}\right| = \frac{|s r' - s' r|}{r r'} \ge \frac{1}{r r'} > \frac{1}{N^2}.
$$

Si $t$ se elige con $2^t \ge N^2$, la distancia $|y/2^t - s/r| \le 1/2^{t+1} < 1/(2N^2)$ garantiza que $s/r$ es la **única** fracción con denominador menor que $N$ en ese entorno. Y por el teorema de Legendre, toda fracción $s/r$ con $|y/2^t - s/r| < 1/(2r^2)$ es una **convergente** del desarrollo en fracción continua de $y/2^t$ (se calculan con el algoritmo de Euclides). En Python se obtiene con `Fraction(y, 2**t).limit_denominator(N - 1)`.

Ejemplo con $N = 15$, $t = 8$: $y = 64 \to 64/256 = 1/4 \to r = 4$. $y = 192 \to 3/4 \to r = 4$. $y = 128 \to 1/2 \to$ candidato $r = 2$, pero $7^2 = 49 \equiv 4 \ne 1$: **falla**. Y $y = 0 \to 0/1 \to r = 1$, que tampoco sirve.

El aviso: si $\gcd(s, r) > 1$, la fracción $s/r$ reducida tiene un denominador menor que $r$ (con $y = 128$, $s = 2$ y $r = 4$, el denominador es 2). Entonces, el candidato $r'$ divide a $r$ y se prueba con **múltiplos** $2r', 3r', \ldots$ (el candidato $r'$ es correcto si $a^{r'} \equiv 1$). En promedio, bastan unas pocas mediciones: la probabilidad de que $s$ sea coprimo con $r$ es del orden de $1/\ln\ln r$ (porque $\varphi(r)/r \ge c/\ln\ln r$ para una constante $c$, con $\varphi$ la función de Euler).

*Diagrama: **Cuatro picos y sus fracciones continuas ($N = 15$, $a = 7$).** Los valores posibles de $y$ son $0, 64, 128$ y $192$, cada uno con probabilidad $1/4$; sus fracciones $y/256$ son $0$, $1/4$, $1/2$ y $3/4$, con candidatos a orden $r = 1, 4, 2, 4$. Solo $64$ y $192$ dan $r = 4$ y los factores $3 \times 5$; con $128$ y $0$ hay que repetir. En promedio, dos de cada cuatro mediciones sirven. (El eje no está a escala.)* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-diagrama-4))

## Factorizar 15 y 21 a mano

**$N = 15$, $a = 7$.** Gracias al ciclo $1, 7, 4, 13$: $r = 4$, par. $7^{2} = 49 \equiv 4$, no es $-1 \equiv 14$. $\gcd(4-1, 15) = \gcd(3, 15) = 3$ y $\gcd(4+1, 15) = \gcd(5, 15) = 5$. Así, $15 = 3 \times 5$. Las bases coprimas con 15 son $2, 4, 7, 8, 11, 13, 14$: de ellas, $2, 7, 8, 13$ tienen orden 4 y $4, 11, 14$ orden 2; $a = 14 \equiv -1$ da $a^{r/2} = 14 \equiv -1$, que **falla**. Las demás dan $3 \times 5$. (Bases como 3, 5, 6 o 9 comparten un factor con 15 y el $\gcd$ ya basta.)

**$N = 21$, $a = 2$.** Las potencias de 2 módulo 21: $2, 4, 8, 16, 11, 1$: el orden es $r = 6$, par. $2^3 = 8$, no es $-1 \equiv 20$. $\gcd(8-1, 21) = \gcd(7, 21) = 7$ y $\gcd(8+1, 21) = \gcd(9, 21) = 3$. Así, $21 = 3 \times 7$. Con $t = 9$ ($2^9 = 512 > 21^2 = 441$) los picos de $y$ están cerca de $512\,s/6$, es decir $0, 85, 171, 256, 341$ y $427$ (probabilidades $0{,}1667$ para $0$ y $256$, $0{,}114$ para los otros cuatro). Las fracciones continuas dan $y = 85 \to 1/6$ ✓ y $427 \to 5/6$ ✓: $r = 6$. Pero $171 \to 1/3$ ✗ y $341 \to 2/3$ ✗ dan $r = 3$, que falla ($2^3 = 8 \ne 1$); con el múltiplo $2 \cdot 3 = 6$ sí funciona. $y = 256 \to 1/2$ ✗ y $y = 0$ ✗ dan 2 y 1.

*Diagrama: **Shor con $N = 21$ y $a = 2$ ($r = 6$, $t = 9$).** Los seis picos de la distribución de $y$ están en $0, 85, 171, 256, 341$ y $427$. Los de $85$ y $427$ dan $r = 6$ directamente; los de $171$ y $341$ dan $r = 3$, que se corrige con el múltiplo $2 \cdot 3$; el de $256$ da $r = 2$ y el de $0$ da $r = 1$. En total, los seis picos reúnen $0{,}7893$ de la probabilidad y el resto se reparte entre sus vecinos.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-diagrama-5))

> **Laboratorio interactivo: El período de aˣ mod N: mira la sucesión repetirse y su espectro tener picos**
>
> Elige N, la base a y los qubits de lectura t. Arriba ves la sucesión aˣ mod N, que se repite cada r pasos; abajo, la distribución de probabilidad de la lectura, con picos cerca de los múltiplos de 2ᵗ/r. Con N = 15 y a = 7: r = 4 y picos exactos en 0, 64, 128 y 192. Con N = 21 y a = 2: r = 6 y seis picos aproximados. Prueba bases con orden impar o con aᵏ ≡ −1 para ver cuándo falla la reducción, y t pequeño para ver cuándo no alcanza la resolución.
>
> Medir el registro de trabajo deja el registro de lectura en la superposición uniforme de los x en los que aˣ mod N valió ese valor, que son x₀, x₀ + r, x₀ + 2r…: un peine de período r. La QFT inversa (el circuito del capítulo 8, sobre t qubits) lo convierte en picos cerca de los múltiplos de 2ᵗ/r. Con N = 15 y a = 7 el período es 4 y los picos son exactos (0, 64, 128, 192); con N = 21 y a = 2 el período es 6, no divide a 512 y los picos quedan «borrosos» pero a la vista. Cambiar el valor medido solo desplaza el peine: no cambia el espectro. Más qubits de lectura afinan los picos.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/09-shor.html#09-lab-2

### Práctica (en la terminal): Encuentra órdenes, fracciones continuas y factores con Python puro, y comprueba las tablas del capítulo

Sin Qiskit: en la carpeta `cuantica` (como en el [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html)), crea `orden.py`. Hace clásicamente lo que la mitad clásica del algoritmo hace con el $y$ medido.

```
from fractions import Fraction
from math import gcd

def orden(a, N):
    """Menor r > 0 con a^r = 1 (mod N), probando uno por uno (solo para N chicos)."""
    x, r = a % N, 1
    while x != 1:
        x = x * a % N
        r += 1
    return r

def candidato(y, t, N):
    """Fracciones continuas: el denominador (menor que N) de la fracción más cercana a y/2^t."""
    return Fraction(y, 2 ** t).limit_denominator(N - 1).denominator

def factores(a, N, r):
    """Devuelve (p, q) si r sirve, o None si hay que volver a medir."""
    if pow(a, r, N) != 1 or r % 2:
        return None
    x = pow(a, r // 2, N)
    if x == N - 1:
        return None
    p = gcd(x - 1, N)
    return (p, N // p) if 1 < p < N else None

print("Órdenes módulo 15:", {a: orden(a, 15) for a in range(2, 15) if gcd(a, 15) == 1})
print("Órdenes módulo 21:", {a: orden(a, 21) for a in range(2, 21) if gcd(a, 21) == 1})
print()
print("N = 15, a = 7, t = 8 (las mediciones del laboratorio):")
for y in (0, 64, 128, 192):
    r = candidato(y, 8, 15)
    print(f"  y = {y:3d}  y/256 = {y / 256:.4f}  r = {r}  factores: {factores(7, 15, r)}")
print("N = 21, a = 2, t = 9:")
for y in (85, 171, 256, 341, 427):
    r = candidato(y, 9, 21)
    print(f"  y = {y:3d}  y/512 = {y / 512:.4f}  r = {r}  factores: {factores(2, 21, r)}")
```

```
python orden.py
```

**Qué observar:** módulo 15, las bases $2, 7, 8, 13$ tienen orden 4 y $4, 11, 14$ orden 2; módulo 21, las bases $2, 5, 10, 11, 17, 19$ tienen orden 6. Con $N = 15$ solo $y = 64$ y $192$ dan factores (3, 5). Con $N = 21$ solo $y = 85$ y $427$ (orden 6, factores 7 y 3); en $y = 171$ el candidato es 3, que falla, pero su múltiplo $2 \cdot 3 = 6$ sirve: prueba `factores(2, 21, 6)`. Cambia la base a $14$ con $N = 15$: el orden es 2 y $14 \equiv -1$, así que falla.

### Práctica (en la terminal): Corre el algoritmo de Shor completo para 15 en el simulador de Qiskit

Esta práctica usa Qiskit, que instaló el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html), en la carpeta `cuantica`. Primero entra a la carpeta y activa el entorno virtual (si no lo tienes, créalo con `python -m venv .venv` y ejecuta `pip install qiskit qiskit-aer`):

```
# Windows (PowerShell)
Set-Location "$HOME\cuantica"
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
```

Crea `shor.py`: el circuito del capítulo (8 qubits de lectura y 4 de trabajo, con cada $U_{a^{2^j}}$ como una compuerta unitaria controlada) y la lectura con fracciones continuas. Ojo con el orden: en este script el qubit de lectura $j$ controla $U^{2^j}$ (el orden de Qiskit, con $q_0$ como bit menos significativo), al revés que la figura del circuito; y las cadenas de resultados de Qiskit ponen $q_0$ a la **derecha**. El valor $y$ que sale es el mismo.

```
import math
from fractions import Fraction

import numpy as np
from qiskit import QuantumCircuit, transpile
from qiskit.circuit.library import QFTGate
from qiskit.circuit.library import UnitaryGate
from qiskit_aer import AerSimulator

N, A, T = 15, 7, 8   # número a factorizar, base y qubits de lectura (2^8 = 256 > N^2)

def mult_mod(m, n_qubits=4):
    """Matriz de la permutación |x> -> |m*x mod N> (con x < N; los demás estados quedan fijos)."""
    dim = 2 ** n_qubits
    u = np.zeros((dim, dim))
    for x in range(dim):
        u[(m * x) % N if x < N else x, x] = 1
    return u

def controlada(u):
    """U controlada por un qubit. Convención de Qiskit: el control es el qubit menos significativo."""
    dim = u.shape[0]
    c = np.zeros((2 * dim, 2 * dim))
    for x in range(dim):
        c[2 * x, 2 * x] = 1                 # control en 0: no pasa nada
        for y in range(dim):
            c[2 * y + 1, 2 * x + 1] = u[y, x]   # control en 1: se aplica U
    return c

def circuito():
    qc = QuantumCircuit(T + 4, T)
    qc.x(T)                          # el registro de trabajo empieza en |0001> = 1 (qubit T es el menos significativo)
    qc.h(range(T))
    for j in range(T):
        u = mult_mod(pow(A, 2 ** j, N))
        qc.append(UnitaryGate(controlada(u)), [j] + list(range(T, T + 4)))
    qc.append(QFTGate(T).inverse(), range(T))
    qc.measure(range(T), range(T))
    return qc

def orden_desde_medicion(y):
    """Fracciones continuas: el denominador (menor que N) de la fracción más cercana a y/2^T."""
    return Fraction(y, 2 ** T).limit_denominator(N - 1).denominator

if __name__ == "__main__":
    sim = AerSimulator(seed_simulator=42)
    conteos = sim.run(transpile(circuito(), sim), shots=1000).result().get_counts()
    print("mediciones (y) y sus conteos:")
    for bits, c in sorted(conteos.items(), key=lambda kv: int(kv[0], 2)):
        y = int(bits, 2)
        r = orden_desde_medicion(y)
        factores = ""
        if r % 2 == 0 and pow(A, r, N) == 1 and pow(A, r // 2, N) != N - 1:
            factores = f"-> mcd({A**(r//2)-1}, {N}) = {math.gcd(A**(r//2)-1, N)}, mcd({A**(r//2)+1}, {N}) = {math.gcd(A**(r//2)+1, N)}"
        print(f"  y = {y:3d}  y/256 = {y/256:.4f}  r candidato = {r}  {factores}  ({c} veces)")
```

```
python shor.py
```

**Qué observar:** solo aparecen cuatro valores de $y$: $0, 64, 128$ y $192$, cada uno cerca de 250 de 1000 (con la semilla 42: 220, 270, 259 y 251). Con $y = 64$ y $y = 192$ el candidato es $r = 4$ y las líneas muestran `mcd(48, 15) = 3` y `mcd(50, 15) = 5`; con $y = 128$ sale $r = 2$ y con $y = 0$ sale $r = 1$, sin factores. Cambia `A` a 2 u 8 (orden 4 también) o a 4 (orden 2, picos en 0 y 128). El simulador guarda $2^{12}$ amplitudes: por eso con $N = 2048$ bits no se puede simular, y por eso importa la máquina cuántica real.

## Logaritmo discreto y curvas elípticas

La misma idea resuelve otros problemas con estructura periódica oculta. El **logaritmo discreto** (*discrete logarithm*): dados $g$ y $h = g^x \bmod p$, hallar $x$. Es lo que protege a Diffie-Hellman (el intercambio de claves) y a DSA (*Digital Signature Algorithm*, una firma digital) ([Criptografía](https://aaramirez.github.io/criptografia/06-diffie-hellman.html)). Shor lo resuelve con **dos** registros de lectura, evaluando $f(u, v) = g^u h^{-v} \bmod p$: esa función es periódica en la dirección $(u, v) \to (u + x, v + 1)$, y una QFT de dos variables y un poco de álgebra dan $x$. Lo mismo, de manera idéntica en estructura, con la suma de puntos de una **curva elíptica** (ECDLP, *elliptic curve discrete logarithm problem*, la base de ECDSA, la firma digital con curvas elípticas, y de ECDH, el intercambio de claves con curvas elípticas; capítulo de [curvas elípticas](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html)). Roetteler, Naehrig, Svore y Lauter ([artículo](https://arxiv.org/abs/1706.06752)) estiman que una curva sobre un campo de $n$ bits se rompe con no más de $9n + 2\lceil \log_2 n \rceil + 10$ qubits lógicos: para $n = 256$ son unos 2330.

El patrón general es el **problema del subgrupo oculto** (*hidden subgroup problem*) abeliano: una función que es constante en las clases de un subgrupo y distinta fuera; la QFT sobre el grupo lo revela. Factorizar, logaritmo discreto en cualquier grupo, Simon, y en cierto modo Deutsch-Jozsa, son casos del mismo problema. Lo que **no** se sabe es hacerlo para grupos no abelianos (donde estaría el isomorfismo de grafos y algunos problemas de retículos): por eso los retículos son la base de la criptografía poscuántica.

## Cuántos qubits harían falta para RSA-2048, y la criptografía poscuántica (en Criptografía)

Todo lo anterior es matemática exacta. Lo que falta es la ingeniería: los qubits **lógicos** (los del algoritmo) se construyen con muchos qubits **físicos** con corrección de errores, que el [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html) explica. Dos estimaciones públicas, ambas de Craig Gidney:

- **Gidney y Ekerå (2019)** ([artículo](https://arxiv.org/abs/1905.09749)): RSA-2048 en unas 8 horas con unos **20 millones** de qubits físicos ruidosos, con error de $10^{-3}$ por compuerta.
- **Gidney (2025)** ([artículo](https://arxiv.org/abs/2505.15917)): con mejores circuitos y códigos, **menos de un millón** de qubits físicos y **menos de una semana**.

Ambas dicen lo mismo en otras palabras: hay una distancia grande entre las máquinas de hoy, con cientos o pocos miles de qubits físicos y errores aún altos, y los millones que haría falta. Una factorización como $15 = 3 \times 5$ en una máquina real es una demostración, no un ataque, y varios resultados históricos «factorizaron» 15 usando conocimiento previo de la respuesta para simplificar el circuito (Smolin, Smith y Vargo, [«Pretending to factor large numbers on a quantum computer»](https://arxiv.org/abs/1301.7007)); por eso el circuito de este capítulo es completo, sin atajos. Sobre cuánto falta para una máquina así, este curso no cita máquinas concretas de 2025 o 2026, porque cambian rápido: consulta la fuente primaria del fabricante.

Que haya una distancia no hace que sea cosa para después. Quien guarda hoy tráfico cifrado con RSA o con Diffie-Hellman puede descifrarlo cuando exista la máquina («**cosechar ahora, descifrar después**», *harvest now, decrypt later*). La respuesta es migrar a la **criptografía poscuántica** (*post-quantum cryptography*): algoritmos de clave pública basados en retículos y en hash, que no tienen un período que Shor pueda leer, estandarizados por el NIST (*National Institute of Standards and Technology*, de Estados Unidos). Los plazos y el estado de la migración están en [Criptografía, capítulo 12](https://aaramirez.github.io/criptografia/12-poscuantica.html) (y en NIST IR 8547); no se repiten aquí. Dos recordatorios del [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html): la parte simétrica (AES, *Advanced Encryption Standard*, el cifrado estándar de clave compartida, y las funciones hash) solo pierde la mitad de sus bits por Grover; y el [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html) muestra, con ruido, por qué un circuito tan profundo como el de Shor no corre en las máquinas actuales.

> **Un caso real.** Un operador FTTH de la región quiere saber qué en su red depende de RSA, Diffie-Hellman o curvas elípticas: los certificados de sus portales, las VPN (*virtual private network*, redes privadas virtuales) entre sedes, la firma del firmware de los equipos de abonado, el acceso de administración a los equipos de red. Hace un **inventario criptográfico**: lista qué algoritmo y qué tamaño de clave usa cada servicio y cuánto tiempo debe seguir siendo secreto lo que protege. Lo que dura 20 años (contratos, datos de abonados) ya está en riesgo de «cosechar ahora, descifrar después»; lo que dura una sesión, no. Con esa lista se decide qué migrar primero y qué pedirle a cada proveedor.

## La idea clave

Factorizar $N$ se reduce a encontrar el orden $r$ de un $a$ al azar: si $r$ es par y $a^{r/2} \not\equiv -1$, los $\gcd(a^{r/2} \pm 1, N)$ son factores, y eso ocurre con probabilidad de al menos $1/2$. El orden se mide con la estimación de fase sobre «multiplicar por $a$ módulo $N$», partiendo del estado $|1\rangle$, que es una mezcla uniforme de autovectores de fase $s/r$; la lectura $y/2^t$ está cerca de algún $s/r$, y las fracciones continuas recuperan $r$. Con $N = 15$ y $a = 7$ los picos están en $0, 64, 128, 192$ y $r = 4$; con $N = 21$ y $a = 2$, $r = 6$. **Reducir un problema difícil a encontrar un período, y encontrar períodos es lo que la QFT hace bien**: ese es el algoritmo de Shor, y por eso RSA y las curvas elípticas, pero no AES, están en riesgo cuántico.

## Pruébate

### Pruébate

- **¿Por qué $a = 14$ no sirve para factorizar 15?**
  Respuesta: Su orden es 2 y $a^{r/2} = 14 \equiv -1 \pmod{15}$: el máximo común divisor con $a^{r/2} + 1 = 15$ es 15 y con $a^{r/2} - 1 = 13$ es 1, ninguno es un factor propio.
- **¿Qué orden tiene 2 módulo 21 y qué factores da?**
  Respuesta: $r = 6$; $2^3 = 8$ y $\gcd(7, 21) = 7$, $\gcd(9, 21) = 3$.
- **¿Por qué se toma $2^t \ge N^2$?**
  Respuesta: Para que $y/2^t$ se acerque a $s/r$ a menos de $1/(2N^2)$, y como dos fracciones distintas con denominador menor que $N$ distan más que $1/N^2$, la fracción $s/r$ queda determinada de manera única.
- **Con $N = 15$, $a = 7$ y $y = 128$, ¿qué sale y qué haces?**
  Respuesta: $128/256 = 1/2$, candidato $r = 2$; como $7^2 = 49 \equiv 4 \ne 1$, no sirve: se repite la medición (o se prueban múltiplos de 2).
- **¿Por qué no hace falta preparar un autovector de $U_a$?**
  Respuesta: Porque $|1\rangle$ es la suma uniforme de los $r$ autovectores, y la estimación de fase colapsa a uno de ellos al azar, con probabilidad $1/r$ cada uno.
- **¿Por qué se calcula $a^{2^j} \bmod N$ de forma clásica?**
  Respuesta: Porque es un número conocido de antemano: la compuerta $U_a^{2^j}$ es simplemente $U_{a^{2^j} \bmod N}$, una multiplicación por una constante, y así el circuito no repite $2^j$ veces la compuerta.
- **¿Qué parte de la criptografía queda a salvo de Shor y por qué?**
  Respuesta: La simétrica y los hashes (con claves más largas, por Grover) y la poscuántica basada en retículos o hash: no tienen un período oculto de tipo grupo abeliano que la QFT pueda leer.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona el circuito de Beauregard para Shor con $2n + 3$ qubits y qué costo en compuertas tiene?
   Pista: busca «Beauregard circuit for Shor's algorithm using 2n+3 qubits».
2. ¿Qué hace Ekerå con el logaritmo discreto de exponente corto y por qué baja el costo de Shor?
   Pista: busca «Ekerå Håstad short discrete logarithm quantum».
3. ¿Cómo se prueba que la probabilidad de que $\gcd(s, r) = 1$ es del orden de $1/\ln\ln r$?
   Pista: busca «Euler totient lower bound r over log log r».
4. ¿Qué factorizaciones experimentales se han hecho de 15 y 21 y cuáles usaron atajos?
   Pista: busca «Shor 15 experiment compiled version Smolin Smith Vargo».
5. ¿Qué es el problema del subgrupo oculto no abeliano y por qué hay esperanza de resolverlo para retículos?
   Pista: busca «non-abelian hidden subgroup problem lattice cryptography».

## Para saber más

### Para saber más

- [Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/abs/quant-ph/9508027) · Shor, 1994, el artículo original, en inglés
- [How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits](https://arxiv.org/abs/1905.09749) · Gidney y Ekerå, 2019
- [How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917) · Gidney, 2025
- [Quantum resource estimates for computing elliptic curve discrete logarithms](https://arxiv.org/abs/1706.06752) · Roetteler, Naehrig, Svore y Lauter, 2017
- [Circuit for Shor's algorithm using 2n+3 qubits](https://arxiv.org/abs/quant-ph/0205095) · Beauregard, el circuito con pocos qubits
- [Pretending to factor large numbers on a quantum computer](https://arxiv.org/abs/1301.7007) · Smolin, Smith y Vargo, por qué «factorizar 15» en el laboratorio no prueba mucho
- [Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms) · curso de IBM Quantum Learning, con Shor en Qiskit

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

---

# El hardware actual y sus límites

*Casi todos los capítulos anteriores trabajaron con un simulador perfecto (salvo los dos últimos, que le agregaron ruido y corrección de errores). Este mira la máquina de verdad: qué hace falta para construir un computador cuántico (los criterios de DiVincenzo), cómo lo intentan cuatro familias de tecnología (circuitos superconductores, iones atrapados, átomos neutros y fotones), por qué un chip con conectividad limitada obliga a agregar compuertas SWAP, qué se puede hacer hoy con máquinas ruidosas de cientos de qubits (la era NISQ y los algoritmos variacionales), qué significa «ventaja cuántica» y qué discusión rodea a los experimentos que la reclaman, y para qué podría servir de verdad la simulación de moléculas. Termina con lo que la computación cuántica **no** va a hacer, que importa tanto como lo que sí.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html.

El material de Computación está en proceso de curado: puede tener errores.

Este es el capítulo donde las cuentas de los anteriores se miden contra la realidad. Del [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html) viene el presupuesto de errores: con 0,5 % por compuerta, la mitad de la fidelidad se pierde en unas 138 compuertas. Del [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html) viene el precio de arreglarlo: cientos o miles de qubits físicos por cada qubit lógico. Aquí se ve qué ofrece cada tecnología, qué se puede hacer **hoy**, antes de la corrección de errores, y qué no se hará nunca.

## Los criterios de DiVincenzo

En el año 2000, David DiVincenzo escribió la lista más citada de lo que tiene que cumplir un computador cuántico físico ([artículo](https://arxiv.org/abs/quant-ph/0002077)). Son **cinco criterios** para computar, más **dos** para comunicar:

1. **Qubits bien definidos y escalables.** Un sistema de dos niveles que se pueda caracterizar con precisión, y que se pueda agrandar a muchos.
2. **Inicialización.** Poder llevar todos los qubits a un estado simple, como $|00\ldots0\rangle$, con fidelidad alta.
3. **Coherencia larga.** Tiempos de decoherencia ($T_1$ y $T_2$ del [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html)) mucho más largos que el tiempo de una compuerta.
4. **Un conjunto universal de compuertas.** Rotaciones de un qubit y una compuerta de dos qubits como la CNOT (*controlled-NOT*, NOT controlado), con error bajo ([capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html)).
5. **Medición de qubits específicos.** Poder leer cada qubit sin molestar a los otros.
6. y 7. **Comunicación:** convertir qubits estáticos en voladores y transmitirlos sin perder el estado. Importan para redes cuánticas y para conectar módulos.

> **Imagínalo así.** Es como la lista de requisitos para abrir un restaurante: una cocina con espacio para crecer (qubits escalables), una cocina limpia al abrir (inicialización), ingredientes que no se echen a perder mientras cocinas (coherencia), un repertorio completo de técnicas (compuertas universales), poder probar cada plato sin desarmar los demás (medición) y, si abres sucursales, un camión que lleve la comida sin dañarla (comunicación). Faltar a **uno solo** basta para que el restaurante no funcione, y los intentos reales casi siempre tropiezan con la coherencia o con la escala.

Los criterios 3 y 4 pesan más, y se resumen en un cociente: **cuántas compuertas caben en el tiempo de coherencia**. Si una compuerta de dos qubits dura 40 ns y $T_2 = 80$ µs, caben unas 2000; si dura 200 µs y $T_2$ es de un segundo, caben unas 5000. No importa tanto el número absoluto como el **cociente** y, sobre todo, la **fidelidad** de cada compuerta, que es el número que usa el presupuesto de errores del capítulo 10.

*Diagrama: **Los siete criterios de DiVincenzo.** Cinco criterios para computar (qubits escalables, inicialización, coherencia larga, compuertas universales y medición) y dos para comunicar (convertir qubits estáticos en voladores y transmitirlos sin perderlos). Cada criterio lleva una pregunta; la de coherencia es «¿cuántas compuertas caben antes de que el qubit olvide?». Los criterios 3 y 4 resaltan porque son los que más limitan hoy.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-diagrama-1))

## Circuitos superconductores, iones atrapados, átomos neutros y fotones

Ninguna tecnología gana en todos los criterios. Cuatro familias corren programas, cada una con un compromiso distinto:

- **Circuitos superconductores** (*superconducting circuits*). El qubit es un circuito eléctrico diminuto (un **transmón**, *transmon*: el tipo de circuito superconductor más usado como qubit) grabado sobre un chip, que se enfría cerca del cero absoluto en un **refrigerador de dilución** (*dilution refrigerator*, un criostato que mezcla dos isótopos de helio para llegar a milésimas de kelvin) para que no tenga resistencia. Las compuertas se hacen con pulsos de microondas y son **muy rápidas** (decenas de nanosegundos), pero los qubits viven **poco** (decenas a cientos de microsegundos, como el $T_1 = 100$ µs del capítulo 10) y cada uno solo habla con sus vecinos del chip. Son la tecnología de Google y de IBM. En el experimento Willow del [capítulo 11](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html), un ciclo de corrección dura **1,1 µs**.
- **Iones atrapados** (*trapped ions*). El qubit es un nivel de energía de un átomo cargado, suspendido en el vacío con campos eléctricos y manejado con láseres. Son **idénticos por naturaleza** (todos los átomos de un elemento son iguales), tienen coherencia larga y fidelidades de dos qubits que llegaron a 99,9 % ([Ballance y otros, 2016](https://arxiv.org/abs/1512.04600)). El precio es la **velocidad**: las compuertas son miles de veces más lentas que en los superconductores. A cambio, en una cadena corta cada ion puede interactuar con casi cualquier otro (**conectividad casi total**).
- **Átomos neutros** (*neutral atoms*). Átomos sin carga sujetos por «pinzas» de luz láser, reacomodables a voluntad; las compuertas de dos qubits aprovechan la interacción entre átomos excitados a niveles muy altos (de Rydberg). Escalan bien: se armó una matriz de **6100 átomos** atrapados con coherencia larga ([Manetsch y otros](https://arxiv.org/abs/2403.12021)), que es una prueba de escala del arreglo, no un procesador con cómputo universal demostrado sobre todos esos átomos. Las fidelidades de dos qubits llegaron a 99,5 % ([Evered y otros, 2023](https://arxiv.org/abs/2304.05420)), y un experimento de Harvard y colaboradores usó **280 qubits físicos para 48 qubits lógicos** con un código de detección de errores ([Bluvstein y otros](https://arxiv.org/abs/2312.03982)): una prueba de concepto, no una máquina con corrección completa.
- **Fotones** (*photonics*). El qubit es una partícula de luz, que viaja por guías de onda y casi no decohiere. Pero los fotones **no interactúan entre sí**: las compuertas de dos qubits se arman con mediciones y fallan con cierta probabilidad, y el principal enemigo es la **pérdida** de fotones. Hoy sirven más para comunicar (redes cuánticas) y para experimentos de muestreo que para computar con compuertas.

*Diagrama: **Mapa de las cuatro tecnologías.** Una tabla con cuatro columnas (superconductores, iones, átomos neutros y fotones) y cuatro filas: cómo es un qubit, qué tan rápidas son las compuertas, cuánta conectividad hay y el principal obstáculo. Superconductores: rápidos y con vecinos cercanos, con coherencia corta. Iones: lentos y casi todos con todos. Átomos neutros: lentos y reacomodables, muy escalables. Fotones: sin interacción entre ellos, con la pérdida como obstáculo.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-diagrama-2))

Una advertencia sobre las comparaciones: «tener 1000 qubits» dice **poco** si los errores son altos y la conectividad escasa. Importan la fidelidad de las compuertas de dos qubits, cuántos qubits se pueden usar a la vez y cuántas compuertas seguidas se logran antes de que la señal se pierda. La comparación honesta no es entre cifras de «qubits» sino entre **qubits lógicos útiles**, y hoy son muy pocos. Los procesadores más grandes, con cómputo demostrado, tienen del orden de cien a mil qubits físicos (los 6100 átomos de arriba son una matriz de átomos atrapados, no un chip de ese tamaño que compute con todos); ningún anuncio, de ninguna tecnología, equivale todavía a los **millones de qubits físicos** que piden las estimaciones del [capítulo 9](https://aaramirez.github.io/computacion-cuantica/09-shor.html) para factorizar RSA-2048 (el cifrado de clave pública del capítulo 9; unos 20 millones de qubits y 8 horas según Gidney y Ekerå en 2019; menos de un millón y menos de una semana según Gidney en 2025). Es lo que dice [Criptografía, cap. 12](https://aaramirez.github.io/criptografia/12-poscuantica.html).

## Conectividad, compilación y transpilación de circuitos

En el simulador del curso, una CNOT entre $q_0$ y $q_5$ cuesta lo mismo que una entre $q_0$ y $q_1$. En un chip real **no**: cada qubit solo hace compuertas de dos qubits con sus **vecinos** (el *grafo de acoplamiento*: una línea, una rejilla, un anillo; los iones son la excepción cercana al «todos con todos»). Si un algoritmo pide una CNOT entre dos qubits que no son vecinos, el compilador tiene que **acercarlos**.

El truco es la compuerta **SWAP**, que intercambia el estado de dos qubits vecinos y se construye con **tres CNOT**:

$$
\mathrm{SWAP} = \mathrm{CNOT}_{ab}\;\mathrm{CNOT}_{ba}\;\mathrm{CNOT}_{ab}.
$$

Para hacer una CNOT entre dos qubits a distancia $d$ (cuántos saltos los separan) hacen falta $d-1$ SWAP, es decir $3(d-1)$ CNOT adicionales, y los SWAP además mueven los qubits de lugar, así que hay que **llevar la cuenta** de dónde quedó cada qubit lógico. Cada CNOT extra es una oportunidad de error, y cada capa extra es más tiempo para decoherer.

La **transpilación** (*transpilation*) es el proceso completo: traducir un circuito a las compuertas nativas del chip (por ejemplo `cx` y rotaciones), asignar cada qubit lógico a uno físico (el *layout*), insertar los SWAP necesarios (el *routing*) y optimizar. Encontrar la mejor asignación es un problema difícil, y los compiladores usan heurísticas.

*Diagrama: **Una CNOT a distancia 3 en un chip en línea.** Cuatro qubits en línea, $q_0$ a $q_3$, y un circuito que pide una CNOT entre $q_0$ y $q_3$. Primero dos SWAP acercan el estado de $q_0$ hasta $q_2$ (cada SWAP se dibuja con sus tres CNOT); luego la CNOT se aplica entre vecinos. Costo: una CNOT pedida se convierte en $2 \times 3 + 1 = 7$ CNOT.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-diagrama-3))

El laboratorio muestra el efecto con seis qubits:

> **Laboratorio interactivo: Transpila un circuito a un chip con conectividad limitada y mira cuántos SWAP agrega y cuánto crece la profundidad**
>
> Elige un circuito de seis qubits y una conectividad (línea, anillo, rejilla de $2 \times 3$ o completa). El laboratorio coloca las compuertas una por una con una ruta voraz y muestra el chip con el qubit lógico que hay en cada nodo. Compara con el chip completo (cero SWAP): la estrella en la línea agrega 4 SWAP y triplica con creces las compuertas de dos qubits (de 5 a 17), mientras que la cadena en la línea no agrega ninguno, porque cada compuerta cae entre vecinos. Con tres CNOT por SWAP, el error crece más rápido que la cantidad de SWAP.
>
> Cada qubit lógico empieza en el qubit físico del mismo número. Una compuerta de dos qubits solo se puede aplicar entre vecinos: si no lo son, el compilador mueve el primer qubit hacia el segundo por el camino más corto con SWAP (la ruta voraz, sin optimizar la colocación inicial). Un SWAP cuenta como tres CNOT. La profundidad cuenta solo las compuertas de dos qubits, que son las lentas y ruidosas (la QFT de este laboratorio cuenta cada fase controlada como una compuerta). Un compilador real, como el de Qiskit, elige mejor la colocación inicial y reordena compuertas, así que obtiene menos SWAP que este algoritmo simple.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-lab-1

Lo mismo con una herramienta real. El compilador de Qiskit suele dar **mejores** resultados que el del laboratorio, porque elige mejor la colocación inicial:

### Práctica (en la terminal): Transpila circuitos a un chip en línea con Qiskit y cuenta compuertas y profundidad

Necesitas la carpeta `cuantica` con su entorno virtual y Qiskit (`pip install qiskit`; ya lo tienes si hiciste el [capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html)). El script compara un circuito en estrella y la transformada de Fourier cuántica (QFT, *quantum Fourier transform*) de cinco qubits ([capítulo 8](https://aaramirez.github.io/computacion-cuantica/08-fourier-y-estimacion-de-fase.html)) en un chip con todos los qubits conectados y en uno con conexiones solo en línea. Crea `transpilar.py`:

```
"""Cuanto cuesta la conectividad limitada: el mismo circuito en un chip completo y en una linea."""
from qiskit import QuantumCircuit, transpile
from qiskit.synthesis import synth_qft_full
from qiskit.transpiler import CouplingMap

N = 5

def ghz_estrella(n):
    qc = QuantumCircuit(n)
    qc.h(0)
    for j in range(1, n):
        qc.cx(0, j)                      # el qubit 0 habla con todos
    return qc

def qft(n):
    return synth_qft_full(n, do_swaps=False).decompose()

def medir(qc, red):
    t = transpile(qc, basis_gates=["u", "cx"], coupling_map=red,
                  optimization_level=1, seed_transpiler=42)
    return t.count_ops().get("cx", 0), t.size(), t.depth()

if __name__ == "__main__":
    circuitos = {"GHZ en estrella": ghz_estrella(N), "QFT de 5 qubits": qft(N)}
    redes = {"completa": CouplingMap.from_full(N), "linea": CouplingMap.from_line(N)}
    print(f"{'circuito':17s} {'red':9s} {'CNOT':>5s} {'compuertas':>11s} {'profundidad':>12s}")
    for nombre, qc in circuitos.items():
        for rn, red in redes.items():
            cx, tot, prof = medir(qc, red)
            print(f"{nombre:17s} {rn:9s} {cx:5d} {tot:11d} {prof:12d}")
```

Ejecútalo:

```
# Windows (PowerShell)
cd $HOME\cuantica
.venv\Scripts\Activate.ps1
python transpilar.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 transpilar.py
```

Qué observar: con Qiskit 2.6 y `seed_transpiler=42` sale esto (con otra versión los números pueden variar un poco).

```
circuito          red        CNOT  compuertas  profundidad
GHZ en estrella   completa      4           5            5
GHZ en estrella   linea        10          11           11
QFT de 5 qubits   completa     20          47           29
QFT de 5 qubits   linea        38          65           44
```

La estrella pide 4 CNOT, todas desde $q_0$, y en la línea el compilador agrega SWAP hasta llegar a 10: más del doble, y una profundidad que pasa de 5 a 11. La QFT de cinco qubits (20 CNOT, porque cada fase controlada son dos) casi se **duplica** (38) y su profundidad crece de 29 a 44. Cambia `CouplingMap.from_line(N)` por `CouplingMap.from_ring(N)` y compara. El costo de la conectividad es una de las razones por las que los chips no se pueden comparar solo por la cantidad de qubits.

## La era NISQ: algoritmos variacionales (VQE y QAOA) y sus límites

En 2018 John Preskill llamó **NISQ** (*Noisy Intermediate-Scale Quantum*, «cuántico ruidoso de escala intermedia») a la etapa en que estamos ([artículo](https://arxiv.org/abs/1801.00862)): máquinas de 50 a unos cientos de qubits, **sin corrección de errores** y con errores de compuerta de 0,1 % a 1 %. Con el presupuesto de errores del capítulo 10 ya se sabe lo que eso permite: circuitos de **unos cientos de compuertas** antes de que la señal se pierda. No alcanza para Shor, que necesita miles de millones.

Los **algoritmos variacionales** (*variational algorithms*) nacieron para sacar algo de esa limitación. La idea es **repartir el trabajo**: un circuito cuántico **corto** (con parámetros ajustables, el *ansatz*) prepara un estado y mide una cantidad; una computadora **clásica** mira el resultado y ajusta los parámetros, y el ciclo se repite hasta que el valor deja de mejorar.

- **VQE** (*Variational Quantum Eigensolver*, Peruzzo y otros, 2014; [artículo](https://arxiv.org/abs/1304.3061)). Busca la **energía más baja** de una molécula. Se apoya en el **principio variacional**: la energía de cualquier estado de prueba es **mayor o igual** que la del estado de menor energía, así que minimizar la energía del estado de prueba acerca a la solución. El **hamiltoniano** (*Hamiltonian*, el operador que da la energía del sistema) se escribe como una suma de productos de Pauli, $H = \sum_k c_k P_k$, y cada término se mide por separado.
- **QAOA** (*Quantum Approximate Optimization Algorithm*, Farhi, Goldstone y Gutmann, 2014; [artículo](https://arxiv.org/abs/1411.4028)). Busca soluciones aproximadas de problemas de optimización combinatoria, alternando capas de dos tipos de compuertas con ángulos que se ajustan. Tiene el mismo ciclo clásico-cuántico que VQE.

El gradiente se puede medir en el mismo chip con la **regla de desplazamiento de parámetro** (*parameter shift*): para una rotación de ángulo $\theta$,

$$
\frac{dE}{d\theta} = \frac{E(\theta + \pi/2) - E(\theta - \pi/2)}{2},
$$

y se mide corriendo el circuito dos veces.

*Diagrama: **El ciclo de un algoritmo variacional.** A la izquierda, el chip cuántico: prepara el estado con un circuito corto de ángulos $\theta$ y mide los términos del hamiltoniano. A la derecha, la computadora clásica: suma las energías medidas, calcula cómo cambiarlas y propone nuevos ángulos. Una flecha vuelve del lado clásico al cuántico. Debajo, la cuenta: cada vuelta cuesta muchos tiros por término.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-diagrama-4))

El laboratorio hace el ciclo completo con un solo qubit, para ver el mecanismo sin la maquinaria:

> **Laboratorio interactivo: VQE de juguete: ajusta los ángulos de un circuito para minimizar la energía de una molécula de dos niveles**
>
> Una «molécula» de dos niveles con $H = E_0 I + aZ + bX + cY$ (números inventados) y un circuito de dos ángulos. El gradiente se mide con la regla de desplazamiento de parámetro. El estado base exacto tiene energía $-0{,}84159$. Prueba con tiros infinitos y con 100: con pocos tiros el optimizador no baja del ruido de muestreo.
>
> Molécula de dos niveles (un qubit) con el hamiltoniano H = E0·I + a·Z + b·X + c·Y, con E0 = −0,40, a = 0,35, b = 0,25 y c = 0,10 (números de juguete, no una molécula real). El circuito de prueba es Ry(θ) y luego Rz(φ) sobre |0⟩, y la energía es E(θ, φ) = E0 + a·cos θ + sin θ·(b·cos φ + c·sin φ). El gradiente usa la regla de desplazamiento de parámetro (parameter shift): dE/dθ = [E(θ + π/2) − E(θ − π/2)] / 2, que se mide con el mismo circuito corrido dos veces. Con pocos tiros cada energía sale con ruido de muestreo y el optimizador se menea alrededor del mínimo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-lab-2

Los **límites** son reales, y el ciclo clásico-cuántico los hereda:

- **Ruido de muestreo.** Cada energía se estima con un número finito de tiros, y la precisión mejora solo como $1/\sqrt{\text{tiros}}$. Para la precisión que se pide en química hacen falta muchísimos tiros por iteración.
- **Mesetas áridas** (*barren plateaus*). En muchos circuitos de prueba, el gradiente se hace **exponencialmente pequeño** con el número de qubits ([McClean y otros, 2018](https://arxiv.org/abs/1803.11173)), y el optimizador no tiene hacia dónde ir. Escoger un ansatz que lo evite es un tema abierto.
- **Ruido del dispositivo.** Los errores de compuerta cambian el estado y el valor que se mide; ajustar los ángulos puede compensar una parte, pero no todo.
- **Sin ventaja demostrada.** Según las fuentes primarias que cita este curso, no hay una demostración de que un algoritmo variacional en una máquina ruidosa le gane a lo mejor que hace un computador clásico en un problema útil (si hay anuncios posteriores, consulta la fuente del fabricante). Siguen siendo una forma de **explorar** qué hacen estas máquinas, no una aplicación probada.

## Ventaja cuántica: los experimentos de muestreo y la discusión sobre ellos

La **ventaja cuántica** (*quantum advantage*; antes se decía *quantum supremacy*, «supremacía») es el punto en que una máquina cuántica hace una tarea que ningún computador clásico puede hacer en un tiempo razonable. La prueba más fácil de diseñar es un problema **inútil pero difícil de simular**: muestrear las salidas de un circuito aleatorio.

- **Google Sycamore, 2019** ([*Nature* 574, 505](https://www.nature.com/articles/s41586-019-1666-5)). Un chip superconductor de 53 qubits corrió circuitos aleatorios y muestreó sus salidas en unos 200 segundos, un cálculo que Google estimó en unos 10 000 años para el mejor supercomputador clásico de entonces. La fidelidad total del circuito era bajísima, de alrededor de 0,2 %: el presupuesto de errores del capítulo 10 en acción, que se aceptó: la fidelidad se estimó con **XEB** (*cross-entropy benchmarking*), una cantidad que compara las salidas medidas con las que predice una simulación.
- **La respuesta de IBM** ([artículo](https://arxiv.org/abs/1910.09534)). Un grupo de IBM argumentó que, usando también el disco del supercomputador, la simulación clásica tomaba **días**, no milenios. Después, otros grupos simularon circuitos de Sycamore con redes de tensores en un pequeño clúster de 60 GPU (*graphics processing unit*, tarjeta gráfica), con una fidelidad mayor que la del experimento ([Pan y Zhang](https://arxiv.org/abs/2103.03074)).
- **Jiuzhang, 2020** ([artículo](https://arxiv.org/abs/2012.01625)). Un experimento con **fotones** (**muestreo de bosones gaussianos**, *Gaussian boson sampling*: se inyecta luz en una red de espejos y se registra en qué salidas aparecen los fotones, una distribución muy difícil de calcular clásicamente) que detectó hasta 76 fotones, basado en la idea de Aaronson y Arkhipov ([artículo](https://arxiv.org/abs/1011.3245)).

La lección no es que los experimentos fueran falsos, sino que la **ventaja es una frontera móvil**: los algoritmos clásicos mejoran cuando aparece un desafío, y los experimentos con mucho ruido son los más fáciles de alcanzar clásicamente. Pasó algo parecido con una propuesta de aceleración exponencial para sistemas de recomendación, que se **desmontó** con un algoritmo clásico inspirado en ella ([Tang, 2018](https://arxiv.org/abs/1807.04271)), y con un experimento de IBM de 2023 sobre «utilidad» en un chip con ruido ([Kim y otros](https://www.nature.com/articles/s41586-023-06096-3)), que simulaciones clásicas con redes de tensores reprodujeron ([Tindall y otros](https://arxiv.org/abs/2306.14887)).

Tres cosas hay que separar al leer un titular:

1. **Muestreo contra utilidad.** Un problema construido para ser difícil de simular no tiene aplicación; si sirve para algo útil es otra pregunta.
2. **Ventaja contra el mejor clásico.** Tiene que compararse con el mejor algoritmo clásico, no con uno ingenuo, y esa comparación se puede quedar vieja.
3. **Con o sin corrección de errores.** Las ventajas más sólidas (Shor, simulación de materia) esperan a los qubits lógicos.

*Diagrama: **Dónde se espera ventaja.** Tres zonas: problemas donde se espera ventaja con corrección de errores (factorizar, simular química grande), problemas donde se discute (muestreo, optimización variacional, aprendizaje) y problemas donde casi seguro no hay ventaja general (acelerar todo, resolver problemas NP-completos, reemplazar la nube). Los problemas **NP** (*nondeterministic polynomial time*) son aquellos cuya respuesta se verifica rápido, en tiempo polinomial; los **NP-completos** son los más difíciles de esa clase, y de ninguno se conoce cómo hallar la respuesta así de rápido. Cada zona lleva ejemplos.* ([ver el diagrama](https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html#12-diagrama-5))

## Simulación de sistemas cuánticos: química y materiales

La idea original de Feynman en 1981 ([capítulo 1](https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html)) fue simular sistemas cuánticos con otro sistema cuántico. Un solo electrón de una molécula tiene dos estados; con $n$ electrones el estado vive en $2^n$ dimensiones, y la simulación clásica exacta se vuelve imposible muy pronto. Un computador cuántico **habla el mismo idioma**: $n$ qubits representan $n$ de esos niveles sin explosión.

Las aplicaciones más estudiadas son:

- **Química.** Energías de moléculas y de reacciones: catalizadores, baterías, fertilizantes. El caso estrella es la **nitrogenasa**, la enzima que fija nitrógeno y cuyo centro activo (FeMoco) resiste a los métodos clásicos ([Reiher y otros, 2017](https://arxiv.org/abs/1605.03590)). Las estimaciones de recursos para ese tipo de problema con corrección de errores, como la de [Lee y otros, 2021](https://arxiv.org/abs/2011.03494), hablan de **millones de qubits físicos** y días de cálculo: son cuentas, no demostraciones.
- **Materiales y física.** Modelos de electrones en materiales (superconductividad a alta temperatura, magnetismo). La simulación de **dinámica** (cómo evoluciona un sistema en el tiempo) es el caso en que la ventaja se espera más clara.

Una razón de cautela: los métodos clásicos **también mejoran** (redes de tensores, teoría del funcional de la densidad), y algunos problemas considerados difíciles se simularon bien. La ventaja de la simulación cuántica existe en teoría y en estimaciones, y se espera para las moléculas **más grandes y correlacionadas**; el hardware que lo logre necesita corrección de errores a escala.

## Lo que no va a hacer: acelerar todo, reemplazar la nube o resolver NP-completos

Los titulares exageran, y este curso termina con una lista de cosas que la computación cuántica **no** hace:

- **No acelera todo.** Solo da ventaja en problemas con **estructura** que un algoritmo cuántico pueda explotar (periodicidad en Shor, simulación de sistemas cuánticos). Para la búsqueda sin estructura, Grover da una mejora **cuadrática** y no se puede hacer mejor ([capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html); [Bennett y otros, 1997](https://arxiv.org/abs/quant-ph/9701001)).
- **No resuelve los problemas NP-completos de forma eficiente** (hasta donde se sabe). Se cree que la clase de problemas que resuelve un computador cuántico en tiempo polinomial con error acotado, **BQP** (*bounded-error quantum polynomial time*), no contiene a los NP-completos; y Grover solo baja de $2^n$ a $2^{n/2}$, que sigue siendo exponencial. Ver [Teoría de la computación, cap. 11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html) y [cap. 12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html). La idea de «probar todas las respuestas a la vez» es un error: la medición solo da **una** salida.
- **No reemplaza al computador ni a la nube.** No es mejor para abrir una página, correr una base de datos o servir una aplicación, tareas dominadas por mover datos y no por una estructura matemática. Los computadores cuánticos serán **aceleradores** especializados al lado de los clásicos, a los que se llega por la nube, como una GPU.
- **No rompe todo el cifrado.** Rompe la criptografía de clave pública de hoy (RSA, el cifrado de clave pública más extendido; curvas elípticas; Diffie-Hellman) y debilita la simétrica a la mitad de los bits ([Criptografía, cap. 12](https://aaramirez.github.io/criptografia/12-poscuantica.html)): la respuesta es migrar a algoritmos poscuánticos.
- **No es magia con los datos.** Cargar un vector grande de datos clásicos en un estado cuántico cuesta tanto como leerlo, y por eso muchas «aceleraciones» de aprendizaje de máquina se desvanecen al contar la entrada y la salida.
- **No llega mañana.** Pasar de cientos de qubits ruidosos a millones de físicos o miles de lógicos es una ingeniería enorme. Nadie sabe cuándo, y la corrección de errores avanza por pasos: el chip Willow mostró el primer paso necesario (error lógico que baja al agrandar el código), no la meta.

> **Imagínalo así.** Un telescopio espacial no es un mejor telescopio terrestre: es un instrumento para mirar lo que desde la Tierra no se puede ver. Un computador cuántico será igual: no corre más rápido los mismos programas, sino que hace posibles unas pocas tareas con estructura cuántica (factorizar, simular una molécula) que un computador clásico no puede, y para todo lo demás seguiremos usando los de siempre.

Dos prácticas cierran la parte técnica del curso. La primera es corta y en el navegador: compara el circuito de Bell con el del [capítulo 5](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html).

### Práctica (en el navegador): Arma el circuito de Bell en Quirk y compáralo con el del curso

**Quirk** (`https://algassert.com/quirk`) es el simulador público, gratuito y sin registro, de Craig Gidney. Aquí se usa para ver el circuito de Bell del capítulo 5 con otra herramienta.

1. Abre [este circuito de Quirk](https://algassert.com/quirk#circuit={%22cols%22:[[%22H%22],[%22%E2%80%A2%22,%22X%22]]}): una $H$ sobre el primer cable y una CNOT con el control (el punto) en el primer cable y el objetivo (la X rodeada por un círculo) en el segundo. Si prefieres armarlo a mano, arrastra la $H$ al primer cable y la CNOT desde la caja de herramientas.
2. A la derecha, el cuadro «Final amplitudes» muestra una casilla por cada estado base de dos qubits. Solo dos tienen un círculo lleno: las de $|00\rangle$ y $|11\rangle$, del mismo tamaño y con la misma fase.
3. Agrega una medición al final de cada cable (el icono del medidor, en la caja de herramientas) y mira que los dos cables siempre marcan lo mismo.
4. Abre el [laboratorio de Bell del capítulo 4](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html), arma $H$ y CNOT, y compara.

**Qué observar:** las **mismas correlaciones** en los dos simuladores: $P(00) = P(11) = 0{,}5$ y cero para $|01\rangle$ y $|10\rangle$, es decir, el estado $\frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$. Lo que cambia es la **forma de mostrarlo**: Quirk dibuja las amplitudes como círculos con una flecha de fase en lugar de barras con color, y su primer qubit va arriba, como en el curso. En el estado de Bell el orden de los bits no importa; en estados como $|01\rangle$ conviene comprobar cuál cable es cuál.

La segunda vuelve a Qiskit y reúne tres capítulos en una sola corrida: el Grover del [capítulo 7](https://aaramirez.github.io/computacion-cuantica/07-grover.html), el ruido del [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html) y la conectividad de este capítulo.

### Práctica (en la terminal): Corre Grover en el simulador local con y sin ruido, y en un chip de conectividad en línea

Con la misma carpeta `cuantica`, Qiskit y el simulador local (`pip install qiskit qiskit-aer`; ya los tienes si hiciste el [capítulo 10](https://aaramirez.github.io/computacion-cuantica/10-ruido-y-decoherencia.html)). El script **importa el circuito y el modelo de ruido de `grover_ruido.py`**, el archivo de la práctica del capítulo 10: déjalo en la misma carpeta. Es el Grover de tres qubits con $|101\rangle$ marcado y dos iteraciones, con ruido despolarizante: $p_2$ en cada compuerta de dos qubits y $p_2/10$ en las de uno. Lo corre en un chip con todos los qubits conectados y en uno con conexiones en línea ($q_0$–$q_1$–$q_2$). Crea `grover_chip.py`:

```
"""Grover de 3 qubits (|101>, 2 iteraciones): simulador ideal, con ruido y con ruido en un chip en linea."""
from qiskit import transpile
from qiskit.transpiler import CouplingMap
from qiskit_aer import AerSimulator

from grover_ruido import BASE, MARCADO, grover, modelo_de_ruido   # el circuito y el ruido del capitulo 10

def correr(red, p2):
    qc = transpile(grover(2), basis_gates=BASE, coupling_map=red,
                   optimization_level=1, seed_transpiler=42)
    sim = AerSimulator(noise_model=modelo_de_ruido(p2)) if p2 else AerSimulator()
    cuentas = sim.run(qc, shots=1000, seed_simulator=42).result().get_counts()
    return qc, cuentas

if __name__ == "__main__":
    redes = {"completa": CouplingMap.from_full(3), "linea": CouplingMap.from_line(3)}
    print("chip      ruido p2   CNOT  profundidad   |101> de 1000")
    for nombre, red in redes.items():
        for p2 in (0, 0.005, 0.02):
            qc, c = correr(red, p2)
            print(f"{nombre:9s} {p2:8.3f}  {qc.count_ops().get('cx', 0):5d}  {qc.depth():10d}   {c.get(MARCADO, 0):11d}")
    _, c = correr(redes["linea"], 0.005)
    print("histograma (linea, p2 = 0,005):", dict(sorted(c.items())))
```

Ejecútalo (con el entorno virtual activo):

```
# Windows (PowerShell)
cd $HOME\cuantica
.venv\Scripts\Activate.ps1
python grover_chip.py

# macOS y Linux
cd ~/cuantica
source .venv/bin/activate
python3 grover_chip.py
```

Qué observar: con Qiskit 2.6 y Aer 0.18, y semilla fija, sale esta tabla.

```
chip      ruido p2   CNOT  profundidad   |101> de 1000
completa     0.000     24          63           963
completa     0.005     24          63           866
completa     0.020     24          63           624
linea        0.000     45          96           963
linea        0.005     45          96           800
linea        0.020     45          96           488
```

Sin ruido el histograma tiene una barra alta en `101` (963 de 1000; la probabilidad teórica es 94,5 %). Con ruido, las otras siete barras dejan de ser casi cero, porque cada error reparte probabilidad entre los demás estados. Y en la línea el circuito necesita **45 CNOT en vez de 24**: la Toffoli entre $q_0$ y $q_2$ pide SWAP, y a igual error por compuerta quedan 800 aciertos y no 866 (con $p_2 = 2\,\%$, 488 y no 624). Es el costo de la conectividad **medido** con el simulador. Cambia `grover(2)` por `grover(1)` o `grover(3)` en la función `correr` y mira cómo se mueve el punto en que el ruido supera lo que gana el algoritmo.

## La idea clave

La ventaja cuántica depende **del problema y de la tasa de error**: no es un computador más rápido para todo. Cada tecnología de hardware (superconductores, iones, átomos neutros, fotones) cumple distinto los criterios de DiVincenzo, y la conectividad limitada agrega compuertas SWAP que el ruido castiga. Mientras no haya corrección de errores a escala, la era NISQ ofrece **experimentos** y exploración (algoritmos variacionales, muestreo), no aplicaciones comprobadas; y cuando llegue, la ventaja se espera en pocos problemas con estructura: factorizar, simular moléculas y materiales. Para todo lo demás, el computador clásico seguirá siendo la herramienta.

## Pruébate

### Pruébate

- **¿Cuál de los criterios de DiVincenzo pesa más para los circuitos superconductores, y por qué?**
  Respuesta: La **coherencia**: los qubits viven decenas a cientos de microsegundos, y lo que importa es cuántas compuertas caben en ese tiempo. Se compensa con compuertas muy rápidas (decenas de nanosegundos) y de fidelidad alta.
- **¿Qué tecnología tiene conectividad casi total y cuál es su costo?**
  Respuesta: Los **iones atrapados**: casi cada ion puede interactuar con casi cualquier otro de la cadena, y la fidelidad es muy alta, pero las compuertas son miles de veces más lentas que en los superconductores y escalar la trampa es difícil.
- **Una CNOT entre dos qubits a distancia 4 en un chip en línea, ¿cuántas CNOT cuesta en total?**
  Respuesta: Hacen falta $d - 1 = 3$ SWAP, de tres CNOT cada uno, y luego la CNOT: $3 \cdot 3 + 1 = 10$ CNOT (y los qubits quedan movidos de lugar).
- **¿Por qué VQE es un algoritmo «híbrido»?**
  Respuesta: Porque reparte el trabajo: el chip cuántico prepara un estado de prueba y mide la energía, y una computadora clásica ajusta los ángulos con esos números hasta minimizarla. El circuito cuántico es corto, para caber en una máquina ruidosa.
- **¿Por qué la respuesta de IBM a Sycamore (2019) no significa que el experimento fuera falso?**
  Respuesta: Porque cuestionó el **tiempo clásico** estimado (días, no 10 000 años), no la medición. La ventaja cuántica es una frontera móvil que los algoritmos clásicos pueden recorrer, y exige compararse con el mejor método clásico disponible.
- **¿Por qué un computador cuántico no resuelve los problemas NP-completos «probando todas las respuestas a la vez»?**
  Respuesta: Porque al medir se obtiene **una** sola salida, con probabilidades que dependen de la interferencia. Habría que hacer que las respuestas correctas se refuercen, y para los NP-completos no se conoce cómo (Grover solo da mejora cuadrática, que sigue siendo exponencial).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se conectan entre sí varios chips cuánticos (los criterios 6 y 7 de DiVincenzo) y qué es una interconexión cuántica?
   Pista: busca «quantum interconnect modular quantum computer entanglement distribution».
2. ¿Qué es la trotterización y cuántas compuertas cuesta simular la evolución de un hamiltoniano durante un tiempo dado?
   Pista: busca «Trotter-Suzuki product formula Hamiltonian simulation gate count».
3. ¿Qué son los qubits topológicos y por qué se espera que tengan menos errores?
   Pista: busca «topological qubit Majorana anyons Kitaev».
4. ¿Qué mide el volumen cuántico, cómo se calcula y qué límites tiene frente a otras pruebas de rendimiento?
   Pista: busca «quantum volume definition IBM mirror circuits benchmarking limits».
5. ¿Qué plazos dan los fabricantes para llegar a qubits lógicos útiles, y qué parte de esos plazos se puede comprobar?
   Pista: busca «quantum hardware roadmap logical qubits» y lee la fuente primaria de cada empresa, no la noticia.

## Para saber más

### Para saber más

- [The Physical Implementation of Quantum Computation](https://arxiv.org/abs/quant-ph/0002077) · DiVincenzo, 2000, los siete criterios
- [Quantum Computing in the NISQ era and beyond](https://arxiv.org/abs/1801.00862) · Preskill, 2018, el artículo que bautizó la era
- [Quantum supremacy using a programmable superconducting processor](https://www.nature.com/articles/s41586-019-1666-5) · Arute y otros, Nature, 2019, Sycamore
- [Quantum error correction below the surface code threshold](https://arxiv.org/abs/2408.13687) · Google Quantum AI, 2024, el chip Willow
- [Logical quantum processor based on reconfigurable atom arrays](https://arxiv.org/abs/2312.03982) · Bluvstein y otros, el experimento con átomos neutros
- [Strong quantum computational advantage using a superconducting quantum processor](https://arxiv.org/abs/2106.14734) · Wu y otros, 2021, otro muestreo con superconductores (Zuchongzhi)
- [Barren plateaus in quantum neural network training landscapes](https://arxiv.org/abs/1803.11173) · McClean y otros, 2018
- [Strengths and Weaknesses of Quantum Computing](https://arxiv.org/abs/quant-ph/9701001) · Bennett, Bernstein, Brassard y Vazirani, 1997, por qué Grover es óptimo
