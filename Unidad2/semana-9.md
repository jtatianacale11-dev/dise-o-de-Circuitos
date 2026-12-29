[← Semana 8](semana-8.md) · [Índice](../README.md)

# Máquinas de estados finitos

**Unidad 2 · Semana 9** — *Diseño secuencial sincrónico, modelos de Moore y de Mealy.*

## 🎯 Objetivo

> Diseñar un circuito secuencial sincrónico desde un enunciado hasta sus ecuaciones con flip-flops. *(R2 · Unidad 2)*

---

## 9.1 ¿Qué es una máquina de estados?

Es un circuito que **recuerda en qué situación está** (estado) y, en cada flanco de reloj, pasa a otro según la entrada. Con **n flip-flops** se representan hasta **2ⁿ estados**.

| Modelo | La salida depende de | Característica |
|---|---|---|
| **Moore** | Solo del estado | La salida se escribe dentro del estado |
| **Mealy** | Del estado y de la entrada | La salida se escribe en la flecha; puede usar menos estados |

## 9.2 Pasos del diseño

```mermaid
flowchart LR
    A["Enunciado"] --> B["Diagrama de estados"] --> C["Tabla de estados"] --> D["Asignación"] --> E["Excitación"] --> F["Karnaugh"] --> G["Circuito"]
```

---

## 9.3 🧪 Ejemplo 9.1: detector de la secuencia 110 (Moore)

La salida `Z` vale 1 cuando los últimos tres bits recibidos por `X` son `110`.

### Diagrama de estados

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S0: X=0
    S0 --> S1: X=1
    S1 --> S0: X=0
    S1 --> S2: X=1
    S2 --> S2: X=1
    S2 --> S3: X=0
    S3 --> S0: X=0
    S3 --> S1: X=1
```

### Tabla de estados y asignación

| Estado | Significado | Q1 Q0 | Siguiente (X=0) | Siguiente (X=1) | Z |
|:-:|---|:-:|:-:|:-:|:-:|
| S0 | Nada útil | 00 | 00 | 01 | 0 |
| S1 | Llegó `1` | 01 | 00 | 10 | 0 |
| S2 | Llegó `11` | 10 | 11 | 10 | 0 |
| S3 | Llegó `110` | 11 | 00 | 01 | 1 |

Se usan **dos flip-flops D**, por lo que `D1 D0` es igual al estado siguiente.

### Mapas de Karnaugh

**D1**

| Q1 \ Q0X | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |

**D0**

| Q1 \ Q0X | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 |

### Ecuaciones

$$D_1 = Q_1 Q_0' + Q_1' Q_0 X$$
$$D_0 = Q_1' Q_0' X + Q_1 Q_0' X' + Q_1 Q_0 X$$
$$Z = Q_1 Q_0$$

### Comprobación (inicia en S0)

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| X | 1 | 1 | 1 | 0 | 1 | 1 | 0 |
| Estado | S1 | S2 | S2 | S3 | S1 | S2 | S3 |
| Z | 0 | 0 | 0 | **1** | 0 | 0 | **1** |

---

## 9.4 🧪 Ejemplo 9.2: el mismo detector en Mealy

| Estado | X=0 → siguiente / Z | X=1 → siguiente / Z |
|:-:|:-:|:-:|
| A (nada) | A / 0 | B / 0 |
| B (`1`) | A / 0 | C / 0 |
| C (`11`) | A / **1** | C / 0 |

> 💡 Mealy necesita **3 estados** y Moore **4**, porque Mealy da la salida en la misma transición.

---

## 9.5 Resumen

1. Una máquina de estados combina **flip-flops** (memoria) y **compuertas** (decisión).
2. En **Moore** la salida depende del estado; en **Mealy**, del estado y la entrada.
3. El diseño va del enunciado al diagrama, la tabla, las ecuaciones y el circuito.
4. Siempre conviene comprobar el diseño con una secuencia de prueba.

---

## 9.6 🤖 Declaración de uso de inteligencia artificial

- **Herramienta:** Claude.
- **Finalidad:** redactar el resumen, los ejemplos y los diagramas a partir de los temas del sílabo.
- **Verificación aplicada:** _(completar)_

---

[← Semana 8](semana-8.md) · [Índice](../README.md)
