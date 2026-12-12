---
titulo: "Tabla de contenido"
curso: "Computación cuántica"
url: https://aaramirez.github.io/computacion-cuantica/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
