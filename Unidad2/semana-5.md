[← Capítulo 5](05-semana-04-circuitos-aritmeticos.md) · [Índice](../README.md) · [Capítulo 7 →](07-proyecto-integrador.md)

# 6 · Selección y codificación de datos

**Unidad 1 · Semana 5** — *Decodificador, codificador, multiplexor (MUX), demultiplexor (DEMUX) y decodificador BCD a 7 segmentos.*

> 📌 **Alcance de este resumen.** Recoge únicamente el contenido teórico y técnico de la semana. No incluye actividades de aula (talleres, tickets de salida, dinámicas en parejas ni cronogramas de laboratorio). Todos los **ejemplos resueltos son originales** de este libro y no provienen de las diapositivas; se marcan con 🧪.

## 🎯 Objetivo

> Diseñar circuitos combinacionales con **bloques funcionales** (decodificador, codificador, MUX, DEMUX y BCD a 7 segmentos) y **decidir cuándo convienen frente a las compuertas**. *(R1 · Unidad 1)*

```mermaid
flowchart TD
    B["Bloques funcionales"] --> C["Convertir representaciones"]
    B --> E["Encaminar datos"]
    C --> DEC["Decodificador<br/>número → una línea"]
    C --> COD["Codificador<br/>una línea → número"]
    E --> MUX["MUX<br/>varias → una"]
    E --> DEM["DEMUX<br/>una → varias"]
    DEC --> F["Implementar funciones<br/>sin simplificar"]
    MUX --> F
    DEC --> D7["BCD → 7 segmentos"]
    DEM -. "mismo circuito" .- DEC
```

---

## 6.1 Visión general: cuatro bloques, dos parejas

| Pareja | Bloque | Qué hace | Entradas → salidas | CI típico |
|---|---|---|---|---|
| **Convertir representaciones** | **Decodificador** | número → **una** línea activa | n → 2ⁿ | 74LS138 |
| | **Codificador** | una línea activa → número | 2ⁿ → n | 74LS148 |
| **Encaminar datos** | **MUX** (multiplexor) | **varias** entradas → una salida | 2ⁿ datos + n selecciones → 1 | 74LS153, 74LS151 |
| | **DEMUX** (demultiplexor) | **una** entrada → varias salidas | 1 dato + n selecciones → 2ⁿ | 74LS138 |

> 💡 **En cada pareja, un bloque hace lo contrario del otro.** Decodificador ↔ codificador; MUX ↔ DEMUX.

> 🔎 **Analogías originales para recordarlos:**
> - *Decodificador:* el tablero de una **farmacia de turnos** que, al recibir el número 3, enciende solo la luz del mostrador 3.
> - *Codificador:* los **botones de un control remoto**: cada tecla es una línea y el control envía su número.
> - *MUX:* una **mesa de mezclas** con un deslizador que decide cuál micrófono llega al parlante.
> - *DEMUX:* un **conmutador de red** que reparte un mismo flujo hacia uno solo de varios puertos.

---

## 6.2 Decodificador: número → una línea

Con **n entradas** se obtienen **2ⁿ salidas**, y **siempre hay una sola salida activa**.

Decodificador de 2 a 4 (entradas `B A`, salidas `Y0…Y3`):

| B | A | Nº | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 2 | 0 | 0 | 1 | 0 |
| 1 | 1 | 3 | 0 | 0 | 0 | 1 |

```mermaid
flowchart LR
    B([B]) --> D["Decodificador<br/>2 a 4"]
    A([A]) --> D
    D --> Y0([Y0 = B'·A'])
    D --> Y1([Y1 = B'·A])
    D --> Y2([Y2 = B·A'])
    D --> Y3([Y3 = B·A])
```

### Cada salida es un minitérmino

| Salida | Vale 1 solo cuando… | Expresión | Minitérmino |
|:-:|---|:-:|:-:|
| Y0 | B = 0 y A = 0 | `B'·A'` | m0 |
| Y1 | B = 0 y A = 1 | `B'·A` | m1 |
| Y2 | B = 1 y A = 0 | `B·A'` | m2 |
| Y3 | B = 1 y A = 1 | `B·A` | m3 |

Como toda función es una **OR de minitérminos** (semana 2), el decodificador ya los entrega hechos:

$$\textbf{Decodificador + OR = cualquier función lógica}$$

> 🧪 **Ejemplo resuelto 6.1 — una XOR con un decodificador 2 a 4**
> 1. `B ⊕ A` vale 1 en las filas 1 y 2 → `B ⊕ A = m1 + m2`.
> 2. Se conectan `Y1` e `Y2` a una OR: `F = Y1 + Y2`.
> 3. Verificación con `B = 1, A = 1` → solo `Y3 = 1` → `Y1 + Y2 = 0` ✓ (iguales → XOR = 0).
> 4. Con `B = 0, A = 1` → `Y1 = 1` → `F = 1` ✓.

### El integrado 74LS138 (decodificador de 3 a 8)

- Entradas `A, B, C` (**C es el bit más significativo**) y salidas `Y0'…Y7'`.
- Salidas **activas en bajo**: la línea elegida vale **0** y las demás **1**. El apóstrofo (`Y2'`) indica *activo en bajo*.
- Tres **habilitaciones**: `G1`, `G2A'`, `G2B'`.

> 🧪 **Ejemplo resuelto 6.2 — leer las salidas del 138**
> Si `CBA = 110` (el 6) y el chip está habilitado: `Y6' = 0` y `Y0', Y1', Y2', Y3', Y4', Y5', Y7' = 1`.
> Es decir, el patrón `Y7'…Y0'` = `1011 1111`.

### Las habilitaciones: el interruptor general

El 74LS138 trabaja **solo si `G1 = 1` y `G2A' = 0` y `G2B' = 0`**. Internamente: `E = G1 · G2A · G2B` (una AND de 3 entradas que enciende o apaga todo el chip).

| G1 | G2A' | G2B' | Estado | Salidas |
|:-:|:-:|:-:|---|---|
| 1 | 0 | 0 | **Habilitado** | Decodifica: una en 0 |
| 0 | x | x | Deshabilitado | Todas en 1 |
| x | 1 | x | Deshabilitado | Todas en 1 |
| x | x | 1 | Deshabilitado | Todas en 1 |

*(x = no importa.)*

> ⚠️ **Entradas flotantes.** En TTL una entrada sin conectar se lee como **1**. Una `G2A'` o `G2B'` flotante **deshabilita** el chip.

> 🧪 **Ejemplo resuelto 6.3 — chip «mudo»**
> Un estudiante conecta `G1 = 5 V`, `G2A' = GND` y deja `G2B'` al aire. Aunque `CBA` cambie, todas las salidas se quedan en 1 y ningún LED enciende.
> **Diagnóstico:** `G2B'` flotante = 1 → `E = 1·0'·1' = 0` → chip deshabilitado.
> **Solución:** conectar `G2B'` a GND.

---

## 6.3 Codificador: una línea → número

Es el **inverso** del decodificador.

| Línea activa | B | A |
|:-:|:-:|:-:|
| I0 | 0 | 0 |
| I1 | 0 | 1 |
| I2 | 1 | 0 |
| I3 | 1 | 1 |

Ecuaciones del codificador simple de 4 líneas: `B = I2 + I3` y `A = I1 + I3`.

> ⚠️ **Problema:** si se activan **dos líneas a la vez**, el codificador simple da un código sin sentido.

> 🧪 **Ejemplo resuelto 6.4 — falla del codificador simple**
> Se activan `I1` e `I2` a la vez: `B = 1 + 0 = 1` y `A = 1 + 0 = 1` → sale `11`, el código de **I3**, que ni siquiera está presionada.

### Codificador con prioridad · 74LS148

| Característica | Detalle |
|---|---|
| Regla | Si hay varias entradas activas, **gana la de número mayor** |
| Entradas | Activas en bajo: la presionada vale **0** (`I0'…I7'`) |
| Salidas | El número sale **invertido** (`A2'A1'A0'`) |
| `GS'` | `GS' = 0` significa «hay una entrada activa» |

```mermaid
flowchart LR
    I["I0'…I7'<br/>(activas en bajo)"] --> E148["74LS148<br/>codificador con prioridad"]
    E148 --> S["A2' A1' A0'<br/>(número invertido)"]
    E148 --> GS["GS'<br/>(0 = hay entrada activa)"]
```

> 🧪 **Ejemplo resuelto 6.5 — prioridad en el 148**
> Se presionan a la vez `I1'` e `I4'` (ambas en 0).
> 1. Gana la de mayor número: el **4** = `100`.
> 2. La salida va invertida: `A2'A1'A0' = 011`.
> 3. `GS' = 0` (hay entrada activa).
> Para recuperar el número real basta pasar `011` por tres inversores (74LS04): `100` = 4 ✓.

---

## 6.4 Multiplexor (MUX): varias entradas → una salida

Las **selecciones** `S` eligen cuál de las entradas de datos pasa a la salida `Y`.

| S1 | S0 | Sale por Y |
|:-:|:-:|:-:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

$$Y = S_1'S_0'I_0 + S_1'S_0 I_1 + S_1 S_0' I_2 + S_1 S_0 I_3$$

```mermaid
flowchart LR
    I0([I0]) --> M["MUX 4:1"]
    I1([I1]) --> M
    I2([I2]) --> M
    I3([I3]) --> M
    S1([S1]) --> M
    S0([S0]) --> M
    M --> Y([Y])
```

- **74LS153:** dos MUX 4:1 en un mismo chip.
- **74LS151:** un MUX 8:1.
- Un MUX de 2ⁿ entradas necesita **n** selecciones.

> 🧪 **Ejemplo resuelto 6.6 — qué sale por Y**
> Con `S1S0 = 01` y `I3I2I1I0 = 1011`:
> 1. `S1S0 = 01` selecciona `I1`.
> 2. En `1011` (escrito `I3 I2 I1 I0`): `I3 = 1, I2 = 0, I1 = 1, I0 = 1`.
> 3. Por tanto **Y = I1 = 1**.
> Con la ecuación: `0'·1·I1 = I1 = 1` y los otros tres productos valen 0 ✓.

---

## 6.5 Demultiplexor (DEMUX): una entrada → varias salidas

El dato `D` se copia a **una sola** salida, elegida por las selecciones; **las demás quedan fijas en 0**.

| D | S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 1 |
| 0 | x | x | 0 | 0 | 0 | 0 |

Ecuaciones: `Y0 = D·S1'·S0'`, `Y1 = D·S1'·S0`, `Y2 = D·S1·S0'`, `Y3 = D·S1·S0`.

> 🧪 **Ejemplo resuelto 6.7 — DEMUX 1:4**
> Con `S1S0 = 11` y `D = 1`: `Y3 = 1·1·1 = 1` y `Y0 = Y1 = Y2 = 0`. Si `D` pasa a 0, también `Y3 = 0`: la salida elegida **sigue al dato**.

### Un decodificador con habilitación es un DEMUX

Un decodificador con habilitación `E` y un DEMUX tienen **la misma tabla**: la habilitación `E` hace el papel del dato `D`, y las entradas de selección son las entradas de dirección.

| En el decodificador | En el DEMUX |
|---|---|
| Entrada de habilitación `E` | Dato `D` |
| Entradas `A, B, C` | Selecciones |
| Salidas `Y` | Salidas del demultiplexor |

### El 74LS138 como DEMUX

- Se fija la dirección `CBA` y el **dato entra por `G1`** (con `G2A' = G2B' = 0`).
- La salida seleccionada `Yk'` cambia al ritmo de `G1`; las demás **nunca cambian**.
- Como las salidas son activas en bajo, `Yk'` queda **invertida** respecto al dato.

| G1 (dato) | Estado | Yk' seleccionada | Demás salidas |
|:-:|---|:-:|:-:|
| 1 | Habilitado | 0 | 1 |
| 0 | Deshabilitado | 1 | 1 |

> 🧪 **Ejemplo resuelto 6.8 — repartir una señal a un solo destino**
> Se fija `CBA = 011` y se aplica en `G1` una señal de reloj.
> - `G1 = 1` → habilitado → `Y3' = 0`.
> - `G1 = 0` → deshabilitado → `Y3' = 1`.
> Un LED conectado a `Y3'` (ánodo a +5 V con resistencia y cátodo a la salida) **parpadea al ritmo del reloj**, y los LED de `Y0'`, `Y1'`, `Y2'`, `Y4'…Y7'` permanecen apagados. *(Un LED con cátodo a la salida enciende cuando la salida vale 0.)*

---

## 6.6 Decodificador BCD a 7 segmentos

Entra un número en **BCD** (4 bits `DCBA`) y se encienden los segmentos `a…g` que dibujan el dígito. CI: **74LS47**, **74LS48**, **CD4511**.

```text
        a
      ─────
   f │     │ b
     │  g  │
      ─────
   e │     │ c
     │     │
      ─────
        d
```

Tabla de verdad *(1 = segmento encendido, cátodo común)*:

| N | DCBA | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |

> 🧪 **Ejemplo resuelto 6.9 — completar los dígitos 7, 8 y 9** *(cátodo común, 1 = encendido)*
>
> | N | DCBA | a | b | c | d | e | f | g | Segmentos encendidos |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
> | 7 | 0111 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | a, b, c |
> | 8 | 1000 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | todos |
> | 9 | 1001 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | a, b, c, d, f, g |
>
> Para un display de **ánodo común** los valores se **invierten** (el segmento enciende con 0): el 7 sería `abcdefg = 0001111` y el 9, `0000100`.

### Ánodo común vs. cátodo común

| | **Ánodo común** | **Cátodo común** |
|---|---|---|
| Terminal común | a **+5 V** | a **GND** |
| El segmento enciende con | **0** | **1** |
| Decodificador | **74LS47** | 74LS48 / CD4511 |

**Resistencias:** `R = (V_fuente − V_LED) / I_LED`. Se usa **una resistencia por segmento (7)**, nunca una sola en el común (el brillo cambiaría según cuántos segmentos estén encendidos).

> 🧪 **Ejemplo resuelto 6.10 — dimensionar la resistencia**
> LED con `V_LED = 1,8 V`, corriente deseada `15 mA`, fuente de 5 V:
> `R = (5 − 1,8) / 0,015 ≈ 213 Ω` → se elige el valor comercial **220 Ω**.
> Comprobación: `I = 3,2 V / 220 Ω ≈ 14,5 mA` ✓.

---

## 6.7 Implementar una función: cuatro formas

Una misma función se puede construir de **cuatro formas**. Se ilustran con una función propia:

$$H(A,B,C) = \Sigma m(1, 4, 5, 6)$$

| Fila | A | B | C | H |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | **1** |
| 2 | 0 | 1 | 0 | 0 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | **1** |
| 5 | 1 | 0 | 1 | **1** |
| 6 | 1 | 1 | 0 | **1** |
| 7 | 1 | 1 | 1 | 0 |

### Forma 1 · Compuertas

Hay que **simplificar primero**.

| A \ BC | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **0** | 0 | 🟩 1 | 0 | 0 |
| **1** | 🟧 1 | 🟩🟧 1 | 0 | 🟧 1 |

- 🟩 `{m1, m5}` → `B'C` · 🟧 `{m4, m6}` → `AC'` (bordes enrollados). `m5` y `m4` quedan cubiertos por los dos grupos.

$$H = B'C + AC'$$

Circuito: 2 inversores, 2 AND y 1 OR → **3 circuitos integrados** (74LS04, 74LS08, 74LS32).

### Forma 2 · MUX 8:1 como lector de tablas

`A, B, C` van a las **selecciones** (eligen la **fila**) y en cada entrada se pone el valor de `H` de esa fila. **No hay que simplificar nada.**

| Entrada | I0 | I1 | I2 | I3 | I4 | I5 | I6 | I7 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Valor | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| Conexión | GND | 5 V | GND | GND | 5 V | 5 V | 5 V | GND |

Comprobación: `ABC = 101` → fila 5 → pasa `I5 = 1` → `H = 1` ✓. `ABC = 111` → `I7 = 0` → `H = 0` ✓.

### Forma 3 · MUX 4:1 con variable residual

Hay 3 variables pero solo 2 selecciones: **`A, B` eligen una pareja de filas y `C` entra por los datos**. Cada entrada solo puede ser `0`, `1`, `C` o `C'`.

| AB | Filas | H con C = 0 | H con C = 1 | H se comporta… | Entrada |
|:-:|:-:|:-:|:-:|---|:-:|
| 00 | 0 y 1 | 0 | 1 | igual a C | `I0 = C` |
| 01 | 2 y 3 | 0 | 0 | siempre 0 | `I1 = 0` |
| 10 | 4 y 5 | 1 | 1 | siempre 1 | `I2 = 1` |
| 11 | 6 y 7 | 1 | 0 | al revés de C | `I3 = C'` |

Comprobación: `ABC = 111` → `AB = 11` elige `I3 = C' = 0` → `H = 0` ✓. `ABC = 001` → `I0 = C = 1` → `H = 1` ✓.
Cuesta **1 integrado (74LS153) + 1 inversor**.

### Forma 4 · 74LS138 + una NAND

El 138 entrega los 8 minitérminos; se toman los de las filas con `H = 1`: `Y1', Y4', Y5', Y6'`. Son activas en bajo, así que `H = 1` si **alguna** vale 0 → eso es una **NAND**:

$$H = \overline{Y_1' \cdot Y_4' \cdot Y_5' \cdot Y_6'}$$

```mermaid
flowchart LR
    A([A]) --> D["74LS138"]
    B([B]) --> D
    C([C]) --> D
    D -->|"Y1'"| N["NAND de 4<br/>entradas"]
    D -->|"Y4'"| N
    D -->|"Y5'"| N
    D -->|"Y6'"| N
    N --> H([H])
```

> ⚠️ **Conexión de variables:** `C` del chip es el **bit más significativo**. Conecta el MSB de tu función (aquí `A`) a la entrada `C` del 138, y el LSB (aquí `C`) a la entrada `A` del 138.

Comprobación: `ABC = 101` (fila 5) → `Y5' = 0` → la NAND recibe un 0 → `H = 1` ✓. `ABC = 011` (fila 3) → solo `Y3' = 0`, que no entra → NAND de `1,1,1,1` = `0` → `H = 0` ✓.

> 🔎 **Variante (aporte del libro).** Como `Yi'` es el **maxitérmino** `Mi`, también se puede tomar `H = AND(Y0', Y2', Y3', Y7')` (las filas donde `H = 0`). Conviene la NAND cuando hay **pocos 1** y la AND cuando hay **pocos 0**.

### ¿Cuál conviene?

| Forma | ¿Simplificar? | Integrados | Si la función cambia… |
|---|:-:|:-:|---|
| 1 · Compuertas | **Sí** | 3 o más | Rediseñar todo |
| 2 · MUX 8:1 | No | 1 | Cambiar cables de datos |
| 3 · MUX 4:1 | No | 1 + inversor | Cambiar cables de datos |
| 4 · 138 + NAND | No | 2 | Cambiar qué salidas entran a la NAND |

> 💡 Los bloques funcionales cambian **«pensar el circuito» por «conectar la tabla»**.

### Generalización: función de 4 variables con un MUX 8:1

Regla: una función de **n** variables cabe en un MUX de **2ⁿ⁻¹** entradas, dejando la última variable como **residual** (`0`, `1`, `X` o `X'`).

> 🧪 **Ejemplo resuelto 6.11 — `P(A,B,C,D) = Σm(1, 3, 6, 9, 10, 14)` con un 74LS151**
> `A, B, C` a las selecciones; cada entrada depende de `D` (parejas de filas `2k, 2k+1`):
>
> | ABC | Filas | P con D=0 | P con D=1 | Entrada |
> |:-:|:-:|:-:|:-:|:-:|
> | 000 | 0, 1 | 0 | 1 | `I0 = D` |
> | 001 | 2, 3 | 0 | 1 | `I1 = D` |
> | 010 | 4, 5 | 0 | 0 | `I2 = 0` |
> | 011 | 6, 7 | 1 | 0 | `I3 = D'` |
> | 100 | 8, 9 | 0 | 1 | `I4 = D` |
> | 101 | 10, 11 | 1 | 0 | `I5 = D'` |
> | 110 | 12, 13 | 0 | 0 | `I6 = 0` |
> | 111 | 14, 15 | 1 | 0 | `I7 = D'` |
>
> Comprobación: `ABCD = 1010` (m10) → `ABC = 101` elige `I5 = D' = 1` → `P = 1` ✓. `ABCD = 0111` (m7) → `I3 = D' = 0` → `P = 0` ✓ (7 no está en la lista).

---

## 6.8 Encadenar bloques: un ejemplo completo

Los bloques se combinan para formar sistemas. Ejemplo **propio** de una botonera de 8 pulsadores con visualización del número:

```mermaid
flowchart LR
    T["Pulsador k<br/>Ik' = 0"] --> C148["74LS148<br/>codificador"]
    C148 -->|"A2'A1'A0'<br/>(invertido)"| INV["74LS04<br/>3 inversores"]
    INV -->|"número real"| D47["74LS47<br/>BCD → 7 seg"]
    D47 --> DISP["Display<br/>ánodo común"]
    C148 -->|"GS'"| EN["Habilita otro bloque"]
```

> 🧪 **Ejemplo resuelto 6.12 — se presiona el pulsador 3**
> 1. `I3' = 0` (los demás en 1) → el 148 codifica el 3 = `011`.
> 2. La salida va invertida: `A2'A1'A0' = 100`, y `GS' = 0`.
> 3. Tres inversores 74LS04 devuelven `011`.
> 4. El 47 recibe `DCBA = 0011` (`D` se fija en 0, pues el 148 solo entrega 3 bits).
> 5. Como el display es de **ánodo común**, el 47 pone en **0** los segmentos `a, b, c, d, g` y el display muestra **3**.

> 🔎 **Por qué se cuida cada inversión:** el 148 invierte el número, el 47 enciende con 0 y el 138 entrega salidas activas en bajo. Antes de medir en el laboratorio conviene **predecir** el nivel esperado en cada punto.

---

## 6.9 Errores típicos y buenas prácticas de montaje

| Tema | Qué recordar |
|---|---|
| **Entradas flotantes** | En TTL se leen como 1: conectar todas las entradas; usar *pull-up* de **10 kΩ** cuando se necesite un 1 estable |
| **Habilitaciones** | 138: `G1 = 1`, `G2A' = G2B' = 0` · 153 y 148: la habilitación (enable) va en **0** |
| **Activo en bajo** | 148, 138 y 47 **invierten**: predecir antes de medir |
| **Alimentación** | Pin **16 a +5 V** y pin **8 a GND** en los integrados DIP-16 (138, 148, 153, 47); en el 74LS04 (DIP-14) son el pin **14** y el pin **7**; un capacitor de **0,1 µF** por integrado |
| **Resistencias de LED** | Una por LED o segmento |

> 🧪 **Ejemplo resuelto 6.13 — aplicar la lista**
> *Síntoma:* un MUX 74LS153 siempre muestra la salida en 0 aunque cambien `S1S0`.
> *Revisión:* su habilitación (`1G'`) está sin conectar → flota en 1 → MUX deshabilitado → `Y = 0`.
> *Solución:* llevar `1G'` a GND.

---

## 6.10 Resumen

| Situación | Bloque | Integrado |
|---|---|---|
| Número → una línea activa | Decodificador | 74LS138 |
| Línea activa → número | Codificador | 74LS148 (con prioridad) |
| Elegir una entre varias | MUX | 74LS153 / 74LS151 |
| Un dato → un destino | DEMUX | 74LS138 (dato en `G1`) |
| Número → dígito visible | BCD a 7 segmentos | 74LS47 + display de ánodo común |
| Cualquier función sin simplificar | MUX o 138 + NAND | 74LS151 / 74LS153 / 74LS138 |

**Ideas clave**
1. Decodificador y codificador son **inversos**; MUX y DEMUX también.
2. Cada salida de un decodificador es un **minitérmino** → decodificador + OR = cualquier función.
3. Un MUX de 2ⁿ⁻¹ entradas implementa funciones de n variables usando **0, 1, X o X'**.
4. El 74LS138 hace de decodificador **y** de DEMUX.
5. Las salidas **activas en bajo** obligan a **predecir** las inversiones.

---

## 6.11 Preguntas de autoestudio *(propias; no son actividades de clase)*

1. Un decodificador de 4 a 16, ¿cuántas salidas activas tiene en cada instante? → **Una**.
2. ¿Cuántas selecciones necesita un MUX 16:1? → **4** (2⁴ = 16).
3. Un 74LS138 con `CBA = 101` y `G2A' = 1`: ¿qué valen sus salidas? → **Todas 1** (deshabilitado).
4. ¿Qué MUX necesito para una función de 5 variables sin simplificar? → Uno de **16 entradas** (4 selecciones + la quinta variable como residual).

---

## 6.12 🤖 Declaración de uso de inteligencia artificial

> **Herramienta:** Claude (Anthropic), asistente de IA conversacional.
> **Uso en este capítulo:** (1) síntesis y reorganización del contenido de las diapositivas de la semana 5; (2) redacción de **ejemplos originales** (los marcados con 🧪, la función `H`, la función `P`, los dígitos 7-8-9, el cálculo de resistencia y la botonera); (3) diagramas en Mermaid y formato Markdown.
> **Contenido que NO proviene de la IA:** las diapositivas y la teoría base pertenecen al Ing. Luis Darío Sinche Cueva (UNL).
> **Verificación:** los ejemplos numéricos se comprueban con la tabla de verdad de cada función (ver las comprobaciones dentro de cada ejemplo).
> **Responsable del texto final:** Josselyn Tatiana Cale Cale.

> ✏️ *Ajusta esta declaración a lo que realmente hiciste (por ejemplo, qué revisaste o corregiste tú) y a la plantilla que exija la rúbrica del EVA.*

---

[← Capítulo 5](05-semana-04-circuitos-aritmeticos.md) · [Índice](../README.md) · [Capítulo 7 →](07-proyecto-integrador.md)

