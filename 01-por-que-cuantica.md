---
titulo: "Por qué computación cuántica: de probabilidades a amplitudes"
curso: "Computación cuántica"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/computacion-cuantica/01-por-que-cuantica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
