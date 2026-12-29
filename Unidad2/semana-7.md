[← Semana 5](semana-5.md) · [Índice](../README.md)

# Latches y señal de reloj: el circuito que recuerda

**Unidad 2 · Semana 7** — *Realimentación, latch SR, latch S'R', latch D, señal de reloj y NE555.*

> 📌 **Alcance.** Resumen de la semana.

## 🎯 Objetivo

> Explicar cómo un circuito con **realimentación** almacena un bit, construir los latches SR y D con **compuertas universales** y trazar sus diagramas de tiempos, incluido el reloj generado con un 555. *(R2 · Unidad 2)*

```mermaid
flowchart TD
    R["Realimentación"] --> M["Memoria de 1 bit"]
    M --> SR["Latch SR (NOR)"]
    M --> SRn["Latch S'R' (NAND)"]
    SRn --> D["Latch D"]
    CLK["Reloj (NE555)"] -. "puede controlar EN" .-> D
```

---

## 7.1 Combinacional frente a secuencial

| Tipo | La salida depende de | Expresión | ¿Tiene memoria? |
|---|---|:-:|:-:|
| **Combinacional** | La entrada presente | `Y = f(X)` | No |
| **Secuencial** | La entrada y el estado guardado | `Y = f(X, estado)` | Sí |

> 💡 **Reto inicial:** encender una lámpara con un toque y apagarla con el siguiente. Ninguna compuerta sola puede hacerlo, porque con la misma entrada la salida debe ser distinta. Se necesita **memoria**.

---

## 7.2 El lazo de realimentación

Dos inversores conectados en anillo se sostienen mutuamente. El circuito tiene **dos estados estables** (`Q = 0` o `Q = 1`): es un **biestable** y guarda **1 bit**.

```mermaid
flowchart LR
    I1["Inversor 1"] -->|Q| I2["Inversor 2"]
    I2 -->|"Q'"| I1
```

| Inversores en el lazo | El valor regresa | Resultado |
|---|---|---|
| **Par** | Igual | Estable: **memoria** |
| **Impar** | Invertido | No se estabiliza: **oscilador** |

### NOR y NAND: inversores con control

| Compuerta | En reposo | Al activar |
|---|---|---|
| **NOR** | Con `0` en una entrada, invierte la otra | Con `1`, fuerza la salida a `0` |
| **NAND** | Con `1` en una entrada, invierte la otra | Con `0`, fuerza la salida a `1` |

---

## 7.3 Latch SR con compuertas NOR

`Q = NOR(R, Q')` y `Q' = NOR(S, Q)`

| S | R | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 0 | 0 | Q | Q' | Memoria |
| 1 | 0 | 1 | 0 | Set |
| 0 | 1 | 0 | 1 | Reset |
| 1 | 1 | 0 | 0 | **Prohibido** |

$$Q^+ = S + R' \cdot Q \quad (S \cdot R = 0)$$

**¿Por qué `S = R = 1` está prohibido?**
- `Q` y `Q'` quedan en 0 y dejan de ser complementarias.
- Si `S` y `R` vuelven a 0 a la vez, hay una **carrera** y el estado final es impredecible.

> 🧪 **Ejemplo 7.1: diagrama de tiempos**
>
> | Intervalo | S | R | Q | Q' | Acción |
> |:-:|:-:|:-:|:-:|:-:|---|
> | 1 | 0 | 1 | 0 | 1 | Reset |
> | 2 | 0 | 0 | 0 | 1 | Memoria |
> | 3 | 1 | 0 | 1 | 0 | Set |
> | 4 | 0 | 0 | 1 | 0 | Memoria |
> | 5 | 0 | 1 | 0 | 1 | Reset |
> | 6 | 1 | 0 | 1 | 0 | Set |
> | 7 | 1 | 1 | 0 | 0 | Prohibido |
> | 8 | 0 | 1 | 0 | 1 | Reset |

---

## 7.4 Latch S'R' con compuertas NAND

Sus entradas son **activas en bajo**: el reposo es `S' = R' = 1`.

| S' | R' | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 1 | 1 | Q | Q' | Memoria |
| 0 | 1 | 1 | 0 | Set |
| 1 | 0 | 0 | 1 | Reset |
| 0 | 0 | 1 | 1 | **Prohibido** |

> 🧪 **Ejemplo 7.2: latch S'R'**
>
> | Intervalo | S' | R' | Q | Q' | Acción |
> |:-:|:-:|:-:|:-:|:-:|---|
> | 1 | 1 | 0 | 0 | 1 | Reset |
> | 2 | 1 | 1 | 0 | 1 | Memoria |
> | 3 | 0 | 1 | 1 | 0 | Set |
> | 4 | 1 | 1 | 1 | 0 | Memoria |
> | 5 | 0 | 0 | 1 | 1 | Prohibido |
> | 6 | 0 | 1 | 1 | 0 | Set |
> | 7 | 1 | 0 | 0 | 1 | Reset |

> 💡 En el intervalo 6 el resultado sí está definido, porque solo se soltó `R'` y `S'` sigue en 0.

---

## 7.5 Latch D

Con una sola entrada de dato, `S'` y `R'` nunca valen 0 a la vez: **no hay estado prohibido**.

```mermaid
flowchart LR
    D([D]) --> G1["NAND 1"]
    EN([EN]) --> G1
    EN --> G2["NAND 2"]
    G1 -->|"S'"| G2
    G1 -->|"S'"| G3["NAND 3"]
    G2 -->|"R'"| G4["NAND 4"]
    G3 --> Q([Q])
    G4 --> Qn(["Q'"])
    Q --> G4
    Qn --> G3
```

| EN | D | Q⁺ | Acción |
|:-:|:-:|:-:|---|
| 0 | x | Q | Retiene |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

---

## 7.6 La señal de reloj

Es una señal que alterna periódicamente entre 0 y 1.

```text
      ┌────┐    ┌────┐    ┌────┐
      │    │    │    │    │    │
   ───┘    └────┘    └────┘    └───
      |<-- T -->|
      |tH  | tL |
```

| Concepto | Definición |
|---|---|
| Período `T` | Duración de un ciclo: `T = tH + tL` |
| Frecuencia | `f = 1 / T` |
| Ciclo de trabajo | `D = tH / T × 100 %` |
| Flanco de subida | Paso de 0 a 1 |
| Flanco de bajada | Paso de 1 a 0 |

### Tiempos que limitan a un latch

| Tiempo | Significado |
|---|---|
| `t_pd` | Retardo desde la entrada hasta la salida |
| `t_su` | Tiempo que D debe estar estable **antes** de que EN baje |
| `t_h` | Tiempo que D debe seguir estable **después** de que EN baje |

> ⚠️ Si no se respetan `t_su` o `t_h`, el latch puede entrar en **metaestabilidad**: la salida queda temporalmente sin un valor lógico definido.

---

## 7.7 Generar el reloj: NE555 astable

| Pin | Conexión |
|:-:|---|
| 1 | GND |
| 2 y 6 | Unidos, al punto entre R2 y C |
| 3 | Salida de reloj |
| 4 y 8 | +5 V |
| 5 | Capacitor de 10 nF a GND |
| 7 | Punto entre R1 y R2 |

R1 va entre +5 V y el pin 7; R2, entre el pin 7 y los pines 2 y 6; C, desde ese punto a GND.

$$t_H = 0{,}693\,(R_1+R_2)\,C \qquad t_L = 0{,}693\,R_2\,C \qquad f = \frac{1{,}44}{(R_1+2R_2)\,C}$$

> 🧪 **Ejemplo 7.3: R1 = 4,7 kΩ, R2 = 47 kΩ, C = 10 µF**
> 1. `tH = 0,693 × 51 700 × 0,00001 ≈ 0,358 s`
> 2. `tL = 0,693 × 47 000 × 0,00001 ≈ 0,326 s`
> 3. `T ≈ 0,684 s` → `f ≈ 1,46 Hz`
> 4. `D ≈ 52 %`
>
> Un LED en la salida parpadea cerca de tres veces cada dos segundos.

---

## 7.8 Resumen

1. La **realimentación** permite guardar un bit; un lazo par memoriza y uno impar oscila.
2. El latch **SR (NOR)** se activa con 1 y el **S'R' (NAND)** con 0.
3. No se deben activar Set y Reset a la vez.
4. El latch **D** es transparente con `EN = 1` y retiene con `EN = 0`.
5. El **NE555** en modo astable genera la señal de reloj.

---

## 7.9 🤖 Declaración de uso de inteligencia artificial


Se usó **Gemini**  un asistente de IA, únicamente como apoyo para elaborar **ejemplos** y para recibir **orientación sobre cómo realizar las imágenes** de este documento.


---

[← Semana 5](semana-5.md) · [Índice](../README.md)
