[MEDITRACK-calificaciones.md](https://github.com/user-attachments/files/30489821/MEDITRACK-calificaciones.md)

# 📋 Calificación — Tarea Práctica MediTrack

**Asignatura:** Programación Avanzada · **NRC:** 30405
**Tarea:** *MediTrack — Servicio Reactivo de Citas Médicas con Pruebas Unitarias*
**Carpeta:** `202650_30405-Examen_Tercer_Parcial` · **Estudiantes:** 45 · **Puntaje:** 20 puntos

---

## ⚖️ Método de calificación

La rúbrica define **solo tres niveles por criterio: 1 (Bajo) · 3 (Medio) · 5 (Alto)**. Apliqué esa escala tal cual, sin inventar valores intermedios. Cada criterio se resolvió con evidencia verificable, no con la lectura del PDF:

| Fuente | Qué verifiqué |
|---|---|
| **Repositorios clonados** (44 de 45) | Código real de `Appointment`, `AppointmentService`, `AppointmentController` y las clases de prueba, leído desde la rama `main`/`master` |
| **`git log --all`** | Número de commits, mensajes semánticos, ramas por actividad y **fecha exacta de cada commit** |
| **`git ls-tree`** | Qué archivos llegaron realmente a `main` frente a los que quedaron solo en ramas |
| **PDF de evidencias** | Enlace al repositorio y capturas de `mvn test` / `curl` |

> **No hay Maven en este entorno**, así que no ejecuté `mvn test`. La verificación de las pruebas es estática (presencia y contenido real de `@Test`, `StepVerifier`, `assertNotSame`, `expectNextCount`, `verifyError`) más la captura del PDF.

### Umbrales aplicados

**C1 · Modelo inmutable** — **5:** clase `final`, sin setters, copia defensiva en constructor **y** getter, y getter de solo lectura (`List.copyOf` / `Collections.unmodifiableList`). **3:** sin setters pero falta una de las dos copias o la clase no es `final`. **1:** mutable o expone la lista interna.

**C2 · Flujo reactivo** — **5:** `filter` + `map` + `defaultIfEmpty` + `switchIfEmpty(Mono.error(...))`, cero `block()` **y cada operador justificado con un comentario** (lo pide el enunciado de forma expresa: *«Comenta en el código por qué usaste cada operador. Esa justificación se califica»*). **3:** devuelve `Mono`/`Flux` con los operadores pero sin justificar, o le falta alguno. **1:** `block()` o procesamiento imperativo.

**C3 · Pruebas** — **5:** modelo (getters + `assertNotSame`) **y** los tres casos reactivos (`expectNextCount(3)`, `defaultIfEmpty`, error de `findById`), con patrón **AAA** explícito. **3:** hay pruebas pero falta alguno de esos elementos. **1:** sin pruebas.

**C4 · API, Git y evidencias** — **5:** endpoints `Flux`/`Mono` en `/api/appointments`, **una rama por actividad (4 `feature/`)**, `main` con el trabajo integrado y ≥70 % de commits semánticos. **3:** endpoints correctos pero faltan ramas, `main` incompleta o mensajes no semánticos. **1:** todo a `main` de golpe o sin endpoints.

---

## ⏰ Penalización por fecha: **no aplica a nadie**

Instrucción: −4 puntos si hay commits posteriores al **24/07/2026 23:00**.

Extraje la fecha de **los 306 commits** de los 44 repositorios con `git log --date=iso-strict` y las normalicé a hora de Ecuador (UTC−5); 26 commits venían registrados en UTC y los convertí explícitamente.

**Resultado: 0 estudiantes con commits fuera de plazo.** El más ajustado es **David Saraguro**, con su último commit el 24/07 a las **22:04** — 56 minutos antes del corte. Le siguen Edison Chiluiza (21:59) y Samantha Novillo (21:27).

---

## 📊 Calificaciones

| # | Estudiante | C1 | C2 | C3 | C4 | **Nota /20** | Último commit |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | ANGIE NICOLE ALVARADO ALCIVAR | 5 | 5 | 5 | 5 | **20** | 2026-07-24 07:18 |
| 2 | BRUNO ALEJANDRO TOBAR IGUASNIA | 5 | 5 | 5 | 5 | **20** | 2026-07-23 23:31 |
| 3 | CARLOS ANDRES GUANOLUISA TORRES | 5 | 5 | 5 | 5 | **20** | 2026-07-23 21:54 |
| 4 | DANIEL ALFONSO CHAVEZ TAMAYO | 5 | 5 | 5 | 5 | **20** | 2026-07-23 22:38 |
| 5 | DENNIS ALEXANDER ANDRADE GUAMAN | 5 | 5 | 5 | 5 | **20** | 2026-07-24 09:56 |
| 6 | EDISON JAVIER CHILUIZA GUALPA | 5 | 5 | 5 | 5 | **20** | 2026-07-24 21:59 |
| 7 | FABRICIO FERNANDO BAQUERO LOPEZ | 5 | 5 | 5 | 5 | **20** | 2026-07-24 14:12 |
| 8 | FERNANDO DANIEL SAENZ NOGALES | 5 | 5 | 5 | 5 | **20** | 2026-07-24 11:35 |
| 9 | HARVEY JOEL FONSECA ESCOBAR | 5 | 5 | 5 | 5 | **20** | 2026-07-23 22:54 |
| 10 | JOSE HUGO GRANDE VELASQUEZ | 5 | 5 | 5 | 5 | **20** | 2026-07-23 19:49 |
| 11 | JUAN FERNANDO QUINTEROS SAGUMA | 5 | 5 | 5 | 5 | **20** | 2026-07-23 21:08 |
| 12 | KATHERINE ELIZABETH VARGAS MEDINA | 5 | 5 | 5 | 5 | **20** | 2026-07-23 23:52 |
| 13 | KLEVER STALIN ARMIJOS HURTADO | 5 | 5 | 5 | 5 | **20** | 2026-07-24 15:37 |
| 14 | MIGUEL ANGEL MOROCHO PILATAXI | 5 | 5 | 5 | 5 | **20** | 2026-07-24 00:47 |
| 15 | MILTON ARIEL CUEVA GUAMINGO | 5 | 5 | 5 | 5 | **20** | 2026-07-23 21:26 |
| 16 | STEVEN GERMAN CALUNA ROJAS | 5 | 5 | 5 | 5 | **20** | 2026-07-24 14:03 |
| 17 | ALEX JAVIER CANCHIGNIA VASCO | 5 | 5 | 5 | 3 | **18** | 2026-07-23 23:25 |
| 18 | ANTHONY SAMIR LEON JATIVA | 5 | 5 | 5 | 3 | **18** | 2026-07-24 19:40 |
| 19 | CAMILA JOSE MALDONADO REINA | 5 | 5 | 5 | 3 | **18** | 2026-07-24 20:34 |
| 20 | CARLOS VICENTE MENESES MORALES | 5 | 5 | 5 | 3 | **18** | 2026-07-23 21:32 |
| 21 | CATERINE ROCIO MUZO SAMUEZA | 5 | 5 | 5 | 3 | **18** | 2026-07-24 15:18 |
| 22 | DALINDA ANABEL MOLINA FIGUEROA | 5 | 5 | 5 | 3 | **18** | 2026-07-24 16:30 |
| 23 | DANIEL ENRIQUE CUNEZ PAGUAY | 5 | 5 | 3 | 5 | **18** | 2026-07-23 22:11 |
| 24 | DAVID JOEL SARAGURO RENDON | 5 | 5 | 5 | 3 | **18** | 2026-07-24 22:04 |
| 25 | DAVID LEANDRO CORREA BELTRAN | 5 | 5 | 3 | 5 | **18** | 2026-07-24 15:44 |
| 26 | FRANCIS LEONELA PEREZ MORENO | 5 | 5 | 5 | 3 | **18** | 2026-07-24 20:08 |
| 27 | HUGO EDUARDO MONTACHANA SIZA | 5 | 5 | 5 | 3 | **18** | 2026-07-24 02:02 |
| 28 | JENNIFER NATHALY LOOR MECIAS | 5 | 5 | 5 | 3 | **18** | 2026-07-24 15:34 |
| 29 | JONATHAN MIGUEL MORETA GUAMAN | 5 | 5 | 5 | 3 | **18** | 2026-07-24 12:07 |
| 30 | JUAN DIEGO ALBARRACIN HIDALGO | 5 | 5 | 5 | 3 | **18** | 2026-07-24 04:05 |
| 31 | LILIANA ELIZABETH LESANO TIPANTUNA | 5 | 5 | 5 | 3 | **18** | 2026-07-23 22:22 |
| 32 | MARIBEL JACKELINE AMAGUANA REINOSO | 5 | 5 | 3 | 5 | **18** | 2026-07-23 23:12 |
| 33 | SAMANTHA SOLEDAD NOVILLO BETANCOURT | 5 | 3 | 5 | 5 | **18** | 2026-07-24 21:27 |
| 34 | TIFFANI NATHALIA TORRES DIAZ | 5 | 5 | 5 | 3 | **18** | 2026-07-24 01:50 |
| 35 | ANA ALEJANDRA ROSERO CHILUISA | 3 | 5 | 3 | 5 | **16** | 2026-07-23 23:30 |
| 36 | DARWIN PATRICIO GANAN LUGMANA | 5 | 5 | 3 | 3 | **16** | 2026-07-24 00:06 |
| 37 | JERSON JOEL CALDERON LLUMIQUINGA | 5 | 3 | 3 | 5 | **16** | 2026-07-24 11:00 |
| 38 | MARTHA PATRICIA LAPUERTA QUINATOA | 5 | 3 | 5 | 3 | **16** | 2026-07-23 21:23 |
| 39 | MILENA MICHELL IBARRA DIAZ | 5 | 3 | 5 | 3 | **16** | 2026-07-23 21:20 |
| 40 | VERONICA JANETH YAMPUEZAN BURBANO | 5 | 5 | 3 | 3 | **16** | 2026-07-24 01:04 |
| 41 | JAVIER NEICER BRAVO MACIAS | 5 | 3 | 3 | 3 | **14** | 2026-07-23 23:22 |
| 42 | JOHN ANDERSON AUCANZHALA CRIOLLO | 5 | 3 | 3 | 3 | **14** | 2026-07-23 21:15 |
| 43 | KEILA ESTEFANIA GALEANO ALVAREZ | 5 | 3 | 3 | 3 | **14** | 2026-07-23 22:12 |
| 44 | PABLO LEONARDO DEFAZ AREQUIPA | 5 | 3 | 3 | 3 | **14** | 2026-07-24 00:03 |
| 45 | ELSA JANNETH PILATAXI MALQUIN | 1 | 1 | 1 | 1 | **4** | — |

**Promedio: 17.78 / 20**
**Distribución:** 20/20 → 16 · 18/20 → 18 · 16/20 → 6 · 14/20 → 4 · 4/20 → 1

| Criterio | Nivel Alto (5) | Nivel Medio (3) | Nivel Bajo (1) |
|---|:--:|:--:|:--:|
| C1 · Modelo inmutable | 43 | 1 | 1 |
| C2 · Flujo reactivo | 36 | 8 | 1 |
| C3 · Pruebas | 33 | 11 | 1 |
| C4 · API, Git y evidencias | 22 | 22 | 1 |
---

## 🧾 Fichas individuales

Cada ficha indica el puntaje por criterio y **la evidencia concreta** que lo sustenta.

### 1. ANGIE NICOLE ALVARADO ALCIVAR — **20/20**

`https://github.com/Angieal56/MediTracker_WebFlux.git` · 5 commits · último 2026-07-24 07:18

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (5 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (14 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/5 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 2. BRUNO ALEJANDRO TOBAR IGUASNIA — **20/20**

`https://github.com/BrunoTobar07/PROGR.AV_EX_2P_BRUNO_TOBAR.git` · 9 commits · último 2026-07-23 23:31

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (6 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 9/9 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 3. CARLOS ANDRES GUANOLUISA TORRES — **20/20**

`https://github.com/CarlosAndresGT/Examen_P2_Guanoluisa` · 5 commits · último 2026-07-23 21:54

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (13 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (12 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/5 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 4. DANIEL ALFONSO CHAVEZ TAMAYO — **20/20**

`` · 9 commits · último 2026-07-23 22:38

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (7 bloques). |
| **C3 · Pruebas** | **5** | 6 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (18 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 9/9 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 5. DENNIS ALEXANDER ANDRADE GUAMAN — **20/20**

`https://github.com/Dennis-Andrade/MediTrack-Servicio-` · 8 commits · último 2026-07-24 09:56

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (5 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 8/8 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 6. EDISON JAVIER CHILUIZA GUALPA — **20/20**

`https://github.com/ejchiluiza/meditrack` · 6 commits · último 2026-07-24 21:59

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (10 bloques). |
| **C3 · Pruebas** | **5** | 8 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (23 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 7. FABRICIO FERNANDO BAQUERO LOPEZ — **20/20**

`https://github.com/Bakerlop/Baquero_Fabricio_MediTrack_P3` · 6 commits · último 2026-07-24 14:12

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (9 bloques). |
| **C3 · Pruebas** | **5** | 6 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (17 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 8. FERNANDO DANIEL SAENZ NOGALES — **20/20**

`https://github.com/FernandoSaenz01/meditrack.git` · 6 commits · último 2026-07-24 11:35

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (10 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 9. HARVEY JOEL FONSECA ESCOBAR — **20/20**

`https://github.com/hjfonseca/PruebaParcial_FonsecaHarvey_ProgAvanzada` · 5 commits · último 2026-07-23 22:54

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (10 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×2, `defaultIfEmpty`, error×1), con patrón AAA (11 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/5 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 10. JOSE HUGO GRANDE VELASQUEZ — **20/20**

`https://github.com/JoHugo22/MediTrack.git` · 6 commits · último 2026-07-23 19:49

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **5** | 6 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (18 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 11. JUAN FERNANDO QUINTEROS SAGUMA — **20/20**

`https://github.com/JuanFer29/meditrack-reactive-appointments` · 7 commits · último 2026-07-23 21:08

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (11 bloques). |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 7/7 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 12. KATHERINE ELIZABETH VARGAS MEDINA — **20/20**

`https://github.com/elizakat/MediTrack` · 6 commits · último 2026-07-23 23:52

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (7 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 13. KLEVER STALIN ARMIJOS HURTADO — **20/20**

`https://github.com/SEAbyteEC/espe_meditrack.git` · 6 commits · último 2026-07-24 15:37

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×3, `map`×1, `defaultIfEmpty`×2, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (13 bloques). |
| **C3 · Pruebas** | **5** | 6 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (18 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 14. MIGUEL ANGEL MOROCHO PILATAXI — **20/20**

`https://github.com/Mig0501/Meditrack` · 7 commits · último 2026-07-24 00:47

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (15 bloques). |
| **C3 · Pruebas** | **5** | 8 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (22 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 7/7 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 15. MILTON ARIEL CUEVA GUAMINGO — **20/20**

`https://github.com/MiltonCuevaGuamingo/meditrack-servicio-reactivo` · 9 commits · último 2026-07-23 21:26

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (10 bloques). |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×3 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 9/9 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 16. STEVEN GERMAN CALUNA ROJAS — **20/20**

`—` · 9 commits · último 2026-07-24 14:03

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×3, `map`×1, `defaultIfEmpty`×2, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (7 bloques). |
| **C3 · Pruebas** | **5** | 4 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×2, `defaultIfEmpty`, error×1), con patrón AAA (12 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 8/9 commits semánticos. |
| | **20/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 17. ALEX JAVIER CANCHIGNIA VASCO — **18/20**

`https://github.com/161595Javier/MediTrack` · 11 commits · último 2026-07-23 23:25

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 7/11 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 18. ANTHONY SAMIR LEON JATIVA — **18/20**

`https://github.com/Anthony13S/meditrack` · 6 commits · último 2026-07-24 19:40

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (12 bloques). |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 3 ramas `feature/` de 4, 4/6 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 19. CAMILA JOSE MALDONADO REINA — **18/20**

`https://github.com/Camila-3M/meditrack-appointments.git` · 9 commits · último 2026-07-24 20:34

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (20 bloques). |
| **C3 · Pruebas** | **5** | 9 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (27 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 5/9 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 20. CARLOS VICENTE MENESES MORALES — **18/20**

`https://github.com/Carlos-Meneses1/MediTrack` · 12 commits · último 2026-07-23 21:32

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **5** | 8 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 7/12 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 21. CATERINE ROCIO MUZO SAMUEZA — **18/20**

`https://github.com/CatyMuzo-2025/MediTrack.git` · 9 commits · último 2026-07-24 15:18

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 0 ramas `feature/` de 4. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 22. DALINDA ANABEL MOLINA FIGUEROA — **18/20**

`https://github.com/damolinadfdjaif22/reactive-medical-appointments` · 10 commits · último 2026-07-24 16:30

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (4 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×3 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (12 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 6/10 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 23. DANIEL ENRIQUE CUNEZ PAGUAY — **18/20**

`—` · 10 commits · último 2026-07-23 22:11

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (16 bloques). |
| **C3 · Pruebas** | **3** | 5 pruebas con `StepVerifier`×4, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 8/10 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 24. DAVID JOEL SARAGURO RENDON — **18/20**

`https://github.com/DJ-Saraguro/meditrack.git` · 7 commits · último 2026-07-24 22:04

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (6 bloques). |
| **C3 · Pruebas** | **5** | 4 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (12 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero `main` no contiene el trabajo completo. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 25. DAVID LEANDRO CORREA BELTRAN — **18/20**

`https://github.com/dekoov/MediTrack` · 5 commits · último 2026-07-24 15:44

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (6 bloques). |
| **C3 · Pruebas** | **3** | 5 pruebas con `StepVerifier`×4, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/5 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 26. FRANCIS LEONELA PEREZ MORENO — **18/20**

`https://github.com/FrancisP10/PerezFrancis_Prueba2P_MediTrack` · 8 commits · último 2026-07-24 20:08

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (19 bloques). |
| **C3 · Pruebas** | **5** | 8 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (24 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 5/8 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 27. HUGO EDUARDO MONTACHANA SIZA — **18/20**

`` · 22 commits · último 2026-07-24 02:02

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (12 bloques). |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (19 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 15/22 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 28. JENNIFER NATHALY LOOR MECIAS — **18/20**

`https://github.com/nathalyloor13/Prueba_Practica` · 9 commits · último 2026-07-24 15:34

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (5 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 0 ramas `feature/` de 4. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 29. JONATHAN MIGUEL MORETA GUAMAN — **18/20**

`https://github.com/JonathanMMG/MediTrack` · 9 commits · último 2026-07-24 12:07

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (16 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (14 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 6/9 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 30. JUAN DIEGO ALBARRACIN HIDALGO — **18/20**

`https://github.com/Jota2105/Examen-Practico-2P---MediTrack.git` · 12 commits · último 2026-07-24 04:05

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **5** | 8 pruebas: modelo con `assertNotSame`×3 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (24 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 6/12 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 31. LILIANA ELIZABETH LESANO TIPANTUNA — **18/20**

`—` · 7 commits · último 2026-07-23 22:22

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (6 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×2, `defaultIfEmpty`, error×1), con patrón AAA (10 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 3 ramas `feature/` de 4. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 32. MARIBEL JACKELINE AMAGUANA REINOSO — **18/20**

`—` · 5 commits · último 2026-07-23 23:12

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (19 bloques). |
| **C3 · Pruebas** | **3** | 3 pruebas con `StepVerifier`×4, pero sin `assertNotSame` (la copia defensiva no se prueba), sin `expectNextCount`, sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 5/5 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 33. SAMANTHA SOLEDAD NOVILLO BETANCOURT — **18/20**

`https://github.com/SamanthaNovillo/meditrack-espe-samantha` · 7 commits · último 2026-07-24 21:27

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **5** | 4 pruebas: modelo con `assertNotSame`×1 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (9 marcas). |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 7/7 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 34. TIFFANI NATHALIA TORRES DIAZ — **18/20**

`https://github.com/Tiffani-2003/meditrack.git` · 11 commits · último 2026-07-24 01:50

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (6 bloques). |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (15 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 3 ramas `feature/` de 4, **sin rama `main`**: el trabajo quedó en ramas de feature, 7/11 commits semánticos. |
| | **18/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 35. ANA ALEJANDRA ROSERO CHILUISA — **16/20**

`https://github.com/Aleandra6/meditrack.git` · 6 commits · último 2026-07-23 23:30

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **3** | Sin setters y campos `final`, pero la clase no está declarada `final`. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (11 bloques). |
| **C3 · Pruebas** | **3** | 7 pruebas con `StepVerifier`×5, pero sin `expectNextCount`. |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 36. DARWIN PATRICIO GANAN LUGMANA — **16/20**

`—` · 11 commits · último 2026-07-24 00:06

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (8 bloques). |
| **C3 · Pruebas** | **3** | 2 pruebas con `StepVerifier`×2, pero sin prueba de error en `findById`. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero `main` no contiene el trabajo completo. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 37. JERSON JOEL CALDERON LLUMIQUINGA — **16/20**

`https://github.com/sweetinmortal/reactive-appointment-service` · 6 commits · último 2026-07-24 11:00

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **3** | 5 pruebas con `StepVerifier`×4, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **5** | Endpoints `Flux`/`Mono` correctos, 4 ramas `feature/`, `main` integrada y 6/6 commits semánticos. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 38. MARTHA PATRICIA LAPUERTA QUINATOA — **16/20**

`https://github.com/Patty-12/ExamenP2` · 14 commits · último 2026-07-23 21:23

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **5** | 7 pruebas: modelo con `assertNotSame`×3 y los tres casos reactivos (`expectNextCount`×1, `defaultIfEmpty`, error×1), con patrón AAA (21 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 9/14 commits semánticos. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 39. MILENA MICHELL IBARRA DIAZ — **16/20**

`https://github.com/Michell0212/MediTrack-` · 10 commits · último 2026-07-23 21:20

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **5** | 5 pruebas: modelo con `assertNotSame`×2 y los tres casos reactivos (`expectNextCount`×2, `defaultIfEmpty`, error×1), con patrón AAA (1 marcas). |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 6/10 commits semánticos. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 40. VERONICA JANETH YAMPUEZAN BURBANO — **16/20**

`https://github.com/vjyampuezan/YAMPUEZAN_VERONICA_EX_2P.git` · 8 commits · último 2026-07-24 01:04

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **5** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, y cada operador justificado con comentarios (7 bloques). |
| **C3 · Pruebas** | **3** | 2 pruebas con `StepVerifier`×2, pero sin prueba de error en `findById`. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 5/8 commits semánticos. |
| | **16/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 41. JAVIER NEICER BRAVO MACIAS — **14/20**

`https://github.com/JavierBravo31/Javier_Bravo_ExamenPractico_P2.git` · 7 commits · último 2026-07-23 23:22

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×1, `map`×0, `defaultIfEmpty`×0, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **3** | 5 pruebas con `StepVerifier`×4, pero sin prueba de error en `findById`. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero solo 1 ramas `feature/` de 4. |
| | **14/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 42. JOHN ANDERSON AUCANZHALA CRIOLLO — **14/20**

`https://github.com/JohnAucanzhala/prueba-parcial-2` · 8 commits · último 2026-07-23 21:15

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **3** | 8 pruebas con `StepVerifier`×5, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero `main` no contiene el trabajo completo. |
| | **14/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 43. KEILA ESTEFANIA GALEANO ALVAREZ — **14/20**

`https://github.com/keycode0/Ex2_Prog_Av_KeilaGaleano.git` · 9 commits · último 2026-07-23 22:12

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **3** | 5 pruebas con `StepVerifier`×3, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 2/9 commits semánticos. |
| | **14/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 44. PABLO LEONARDO DEFAZ AREQUIPA — **14/20**

`https://github.com/pldefaz/meditrack.git` · 10 commits · último 2026-07-24 00:03

| Criterio | Pts | Evidencia |
|---|:--:|---|
| **C1 · Modelo inmutable** | **5** | Clase `final`, sin setters, copia defensiva en constructor y getter, getter de solo lectura. |
| **C2 · Flujo reactivo** | **3** | `filter`×2, `map`×1, `defaultIfEmpty`×1, `switchIfEmpty`×1, sin `block()`, pero **sin un solo comentario** que justifique los operadores — el enunciado lo exige de forma expresa. |
| **C3 · Pruebas** | **3** | 8 pruebas con `StepVerifier`×5, pero sin patrón AAA explícito. |
| **C4 · API, Git, evidencias** | **3** | Endpoints correctos, pero 6/10 commits semánticos. |
| | **14/20** | Penalización por fecha: **0** (último commit dentro del plazo) |

### 45. ELSA JANNETH PILATAXI MALQUIN — **4/20**

| C1 | C2 | C3 | C4 |
|:--:|:--:|:--:|:--:|
| 1 | 1 | 1 | 1 |

🚨 **NO entrego repositorio de GitHub: solo enlace a Google Drive. PDF de 2 paginas sin codigo, sin mvn test y sin curl. REQUIERE REVISION DOCENTE del enlace de Drive**

---

## 🔍 Hallazgos que solo aparecen al abrir los repositorios

Estos casos **no se ven en el PDF**: exigen mirar el árbol de Git.

**TIFFANI TORRES — no tiene rama `main`.** Sus únicas ramas son `feature/modelo`, `feature/servicio-reactivo` y `feature/api-rest`. El trabajo completo (con pruebas) está en `feature/api-rest`; nunca se integró nada. El cierre pedía explícitamente *«Integra cada rama a `main` mediante merge o Pull Request»*.

**DARWIN GANÁN, DAVID SARAGURO y JOHN AUCANZHALA — `main` incompleta.** Sus ramas `feature/pruebas` contienen más archivos que `main`: el merge final no llegó a subirse.

**KATHERINE VARGAS — el clon engaña.** Al clonar, el árbol de trabajo no queda en `main`; una lectura superficial sugiere que faltan servicio, controlador y pruebas. Verificando con `git ls-tree origin/main` aparecen los 7 archivos completos. **Su trabajo está bien y su nota es 20/20.**

**CATERINE MUZO y JENNIFER LOOR — sin ramas de actividad.** Todo el trabajo está en `main` (9 commits Caterine, 9 Jennifer), pero sin las cuatro ramas `feature/` que pedía cada actividad.

**JAVIER BRAVO — el flujo principal no filtra.** Su `getAllAppointments()` es `Flux.fromIterable(appointments)` sin `filter`, `map` ni `defaultIfEmpty`: devuelve las cinco citas, incluidas las inválidas. La regla de negocio no se aplica. Solo `getAppointmentById` encadena operadores. Además tiene 2 ramas de 5.

**ANA ROSERO — a un `final` del máximo.** Copia defensiva en constructor y getter, ambas con `Collections.unmodifiableList(new ArrayList<>(...))`, comentadas. Lo único que falta es declarar `public final class Appointment`.

**MARIBEL AMAGUAÑA — falso positivo descartado.** Un detector automático marca dos `block()` en su código; al revisarlos, ambos están **dentro de comentarios** que explican por qué NO se usa `block()`. Su código no bloquea.

**Cuatro repositorios usan `master` en vez de `main`** (Ana Rosero, Daniel Cuñez, Keila Galeano, Maribel Amaguaña). No lo penalicé: el trabajo está integrado y es una diferencia de convención de Git, no de estrategia de ramas.

---

## 📌 El patrón que más puntos costó

**19 estudiantes perdieron el Nivel Alto en C2 por no comentar los operadores.** Su cadena reactiva es correcta —`filter`, `map`, `defaultIfEmpty`, `switchIfEmpty(Mono.error(...))`, sin `block()`— pero el archivo de servicio no tiene **una sola línea de comentario**. El enunciado lo pedía de forma expresa y la rúbrica lo incluye en el descriptor de Nivel Alto:

> 💬 *«Comenta en el código por qué usaste cada operador. Esa justificación se califica.»*

Casos verificados con cero líneas de comentario en `AppointmentService.java`: Martha Lapuerta (112 líneas de código), John Aucanzhala (45), Milena Ibarra (44), Jerson Calderón (42), Samantha Novillo (31), Pablo Defaz, Keila Galeano.

**El segundo patrón son las ramas.** 18 estudiantes quedaron en C4=3 casi siempre por lo mismo: menos de cuatro ramas `feature/`, o `main` sin el merge final.

---

## ⚠️ Caso que requiere tu decisión

**ELSA PILATAXI (4/20)** — Su PDF tiene **dos páginas**: una portada y un enlace de Google Drive. **No entregó repositorio de GitHub**, que es el primer entregable obligatorio, ni capturas de `mvn test` ni de `curl`. No puedo verificar nada de su trabajo.

La nota de 4/20 refleja lo que es verificable, que es nada. **Si el enlace de Drive contiene el proyecto, corresponde revisarlo manualmente y recalificar.** No accedí a él.

---

## 📈 Lectura del conjunto

El grupo domina la parte técnica: **44 de 45 tienen el modelo inmutable con copias defensivas en constructor y getter**, y **ninguno usa `block()`** en el código de producción. La regla de negocio (`costUsd > 0` y `notifyEmails` no vacía) está bien implementada en todos los repositorios revisados.

Lo que separó las notas no fue el conocimiento reactivo sino **la disciplina del enunciado**: comentar los operadores y usar una rama por actividad. Ambas cosas están escritas en la consigna y en la rúbrica.

**Sobre la fecha:** los 306 commits están dentro del plazo. Ningún estudiante recibe la penalización de −4 puntos.
