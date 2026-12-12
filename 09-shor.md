---
titulo: "El algoritmo de Shor"
curso: "Computación cuántica"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/computacion-cuantica/09-shor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
