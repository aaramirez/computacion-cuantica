---
titulo: "El hardware actual y sus límites"
curso: "Computación cuántica"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/computacion-cuantica/12-hardware-y-limites.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
