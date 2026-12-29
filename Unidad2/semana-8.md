[← Semana 7](semana-7.md) · [Índice](../README.md) · [Semana 9 →](semana-9.md)

# Flip-flops disparados por flanco

**Unidad 2 · Semana 8** — *Flip-flops D, JK y T, entradas asíncronas, tablas característica y de excitación.*

## 🎯 Objetivo

> Entender cómo un flip-flop cambia solo en el **flanco del reloj** y analizar su comportamiento con tablas y diagramas de tiempo. *(R2 · Unidad 2)*

```mermaid
flowchart LR
    L["Latch: responde por nivel"] --> F["Flip-flop: responde por flanco"]
    F --> D["D: guarda"]
    F --> JK["JK: set, reset, conmuta"]
    F --> T["T: conmuta"]
```

---

## 8.1 Del latch al flip-flop

| Elemento | Cuándo puede cambiar la salida |
|---|---|
| **Latch** | Mientras la habilitación está activa |
| **Flip-flop** | Solo en el instante del flanco del reloj |

- **Flanco de subida (↑):** el reloj pasa de 0 a 1.
- **Flanco de bajada (↓):** el reloj pasa de 1 a 0.

> 💡 Sincronizar por flanco hace que el circuito sea predecible, porque todo cambia en instantes definidos.

---

## 8.2 Tablas características

| D | Q⁺ |
|:-:|:-:|
| 0 | 0 |
| 1 | 1 |

| J | K | Q⁺ | Acción |
|:-:|:-:|:-:|---|
| 0 | 0 | Q | Memoria |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Q' | Conmuta |

| T | Q⁺ | Acción |
|:-:|:-:|---|
| 0 | Q | Memoria |
| 1 | Q' | Conmuta |

$$D:\ Q^+ = D \qquad JK:\ Q^+ = JQ' + K'Q \qquad T:\ Q^+ = T \oplus Q$$

> 🧪 **Ejemplo 8.1: flip-flop JK** (inicia en Q = 0)
>
> | Flanco | J | K | Q | Acción |
> |:-:|:-:|:-:|:-:|---|
> | 1 | 1 | 0 | 1 | Set |
> | 2 | 0 | 0 | 1 | Memoria |
> | 3 | 1 | 1 | 0 | Conmuta |
> | 4 | 1 | 1 | 1 | Conmuta |
> | 5 | 0 | 1 | 0 | Reset |
> | 6 | 1 | 0 | 1 | Set |

> 🧪 **Ejemplo 8.2: flip-flop T** (inicia en Q = 0)
>
> | Flanco | 1 | 2 | 3 | 4 | 5 | 6 |
> |---|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | 1 | 1 | 0 | 1 | 0 | 1 |
> | Q | 1 | 0 | 0 | 1 | 1 | 0 |

---

## 8.3 Tablas de excitación

Responden a la pregunta: **¿qué entrada necesito para pasar de Q a Q⁺?** *(x = no importa)*

| Q → Q⁺ | D | J | K | T |
|:-:|:-:|:-:|:-:|:-:|
| 0 → 0 | 0 | 0 | x | 0 |
| 0 → 1 | 1 | 1 | x | 1 |
| 1 → 0 | 0 | x | 1 | 1 |
| 1 → 1 | 1 | x | 0 | 0 |

---

## 8.4 Entradas asíncronas

Actúan **de inmediato**, sin esperar al reloj. En integrados como el 74LS74 son activas en bajo.

| PRE' | CLR' | Efecto |
|:-:|:-:|---|
| 0 | 1 | Q = 1 |
| 1 | 0 | Q = 0 |
| 1 | 1 | Funciona con el reloj |
| 0 | 0 | No permitido |

---

## 8.5 Conversión entre tipos

| Quiero | Tengo | Conexión |
|:-:|:-:|---|
| D | JK | `J = D`, `K = D'` |
| T | JK | `J = K = T` |
| T | D | `D = T ⊕ Q` |
| JK | D | `D = JQ' + K'Q` |

> 🧪 **Ejemplo 8.3: comprobar T hecho con D**
> Si `Q = 1` y `T = 1`: `D = 1 ⊕ 1 = 0`, así que en el siguiente flanco `Q = 0`. Conmutó correctamente.

---

## 8.6 Resumen

1. El latch responde por **nivel** y el flip-flop por **flanco**.
2. **D** guarda el dato, **JK** hace memoria, set, reset o conmutación, y **T** conmuta.
3. La tabla **característica** dice qué hará; la de **excitación**, qué entrada necesito.
4. `PRE'` y `CLR'` actúan sin esperar al reloj.

---

## 8.7 🤖 Declaración de uso de inteligencia artificial

- **Herramienta:** Claude.
- **Finalidad:** redactar el resumen, los ejemplos y el diagrama a partir de los temas del sílabo.
- **Verificación aplicada:** _(completar)_

---

[← Semana 7](semana-7.md) · [Índice](../README.md) · [Semana 9 →](semana-9.md)
