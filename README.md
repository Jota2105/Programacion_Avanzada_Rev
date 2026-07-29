[FORO-junit-calificaciones-REVISADO.md](https://github.com/user-attachments/files/30489637/FORO-junit-calificaciones-REVISADO.md)
[FORO-junit-detalle-por-criterio.md](https://github.com/user-attachments/files/30489576/FORO-junit-detalle-por-criterio.md)
# 📑 Detalle por criterio — Foro «Fundamentos técnicos del testing»

**Complemento de** `FORO-junit-calificaciones-REVISADO.md` · Discusión `d=95764` · 44 estudiantes · 128 mensajes

Este documento ju# 📋 Calificación del Foro — Fundamentos técnicos del testing (JUnit)

**Asignatura:** Programación Avanzada · **NRC:** 30405
**Foro:** *Fundamentos de las Pruebas Unitarias con JUnit y Verificación de Flujos Reactivos*
**Discusión Moodle:** `d=95764` · **Mensajes:** 129 (1 del docente + **128 de estudiantes**) · **Estudiantes:** 44
**Ventana de participación:** 23/07/2026 18:02 → 25/07/2026 22:16
**Fuente:** `tsconfig.html` (página guardada de Moodle) — *ver Advertencia 1*

> **Este documento sustituye a `FORO-junit-calificaciones.md`.** Es una revisión independiente sobre los mensajes crudos, no una relectura del informe anterior. Once notas cambian y se detalla el porqué de cada una.

---

## ⚠️ Advertencias sobre las fuentes

### Advertencia 1 — El archivo está mal nombrado

| Archivo | Discusión | Foro real | Posts |
|---|---|---|---|
| `202650_30405_ Fundamentos técnicos _ Aula.html` | `d=95763` | **Programación reactiva** ("microservicio reactivo") | 117 |
| `tsconfig.html` | **`d=95764`** | **Fundamentos técnicos del testing** ← *este foro* | **129** |

Los dos foros de Moodle se llaman casi igual y el del testing quedó guardado con el nombre de un archivo de configuración de TypeScript. **Recomendación: renombrar `tsconfig.html` → `FORO-junit-Aula-d95764.html`.**

### Advertencia 2 — Vista plana, sin anidamiento

La página se guardó en vista plana: `data-region="replies-container"` está vacío en todos los posts y no hay ningún marcador `En respuesta a`. **No es posible verificar desde el archivo a cuántos compañeros distintos replicó cada alumno** cuando no nombra a su interlocutor. En esos casos se evaluó el *contenido* de las réplicas sin penalizar el conteo.

### Advertencia 3 — Un aporte inicial no está en el archivo

**Hugo Montachana** entregó sus dos aportes iniciales como **PDF adjuntos** que la página guardada no incluye. Su Profundidad queda **pendiente** hasta abrirlos. Ver ficha individual.

---

## ⚖️ Criterio de corrección

Rúbrica oficial: **Profundidad 4 · Réplicas 4 · Enfoque 2 = 10 puntos.**

**Profundidad (4)**
- **4.0** — ≥2 ejes desarrollados, sin errores técnicos, con una distinción propia que no está en el enunciado, código correcto **y** documentación citada.
- **3.5** — lo anterior con una de las cuatro condiciones incompleta.
- **3.0** — correcto y bien explicado, pero sin aporte propio; o **cualquier error técnico** en el aporte inicial; o sin fragmento de test (el foro lo pedía explícitamente).
- **2.5** — sin código **y** sin referencias.
- **2.0** — definiciones parafraseadas del enunciado.
- **1.0–1.5** — confunde igualdad/identidad o unitaria/integración (indicación expresa de la rúbrica), o el aporte no es material propio depurado.

**Réplicas (4)**
- **4.0** — las **dos** réplicas contienen corrección, mejora concreta o caso límite.
- **3.0–3.5** — una crítica sustantiva + una confirmatoria.
- **2.0** — dos confirmatorias ("coincido", "excelente aporte", reformular lo ya dicho).
- **1.5** — elogio sin contenido técnico.
- **1.0** — menos de dos réplicas.
- Una réplica que **introduce un error** no cuenta como crítica constructiva.

**Enfoque (2)** — 2.0 conceptual puro · 1.5 mezcla concepto con su proyecto/tarea · 1.0 reporta avance.

---

## 🔬 Verificaciones automáticas sobre los 128 mensajes

### 1. Coincidencia textual entre estudiantes
8-gramas, índice de Jaccard sobre el conjunto menor, texto completo de cada alumno:

```
  4.6 %   Caterine Muzo        ~ Steven Caluña          ← par más alto del foro
  4.4 %   Fernando Sáenz       ~ Carlos Guanoluisa
  3.4 %   Fernando Sáenz       ~ Angie Alvarado
  3.3 %   Milena Ibarra        ~ Pablo Defaz
  2.9 %   Bruno Tobar          ~ Francis Pérez
```

**Ningún par supera el 5 %.** El resto está por debajo del 3 %, atribuible al vocabulario técnico compartido.

> **Corrección al informe anterior:** afirmaba *"Pablo Defaz ↔ Milena Ibarra, 18 %"*. Esa cifra **no es reproducible**; el valor real es **3.3 %**. Lo que sí existe es **un solo párrafo** reutilizado (ver ficha de Pablo Defaz). La nota de Pablo se corrige en consecuencia.

### 2. Fragmento de código de prueba en el aporte inicial

| Situación | Alumnos |
|---|---|
| **Sin ningún código** | Javier Bravo, Keila Galeano, Klever Armijos, Liliana Lesano, Milena Ibarra, Steven Caluña |
| **Con código, pero en Python/pytest** (foro de JUnit) | **Pablo Defaz** |
| **Código presumiblemente en adjunto no consultado** | **Hugo Montachana** |

> **Corrección al informe anterior:** listaba los 8 juntos como "sin código". Pablo **sí** entregó tests (`def test_sumar(): assert sumar(2, 3) == 5`), solo que en el ecosistema equivocado. Es un defecto distinto y menos grave.

### 3. Referencias en el aporte inicial
**23 de 44** no citan ninguna fuente en su primer mensaje.

### 4. Ejes trabajados

| Combinación declarada | Alumnos | | Eje | Menciones |
|---|:--:|---|:--:|:--:|
| no declara número de eje | 14 | | Eje 3 — Aserciones | 23 |
| **Ejes 3 y 5** | **13** | | Eje 5 — StepVerifier | 19 |
| Ejes 1 y 3 | 5 | | Eje 1 — Qué es una prueba unitaria | 12 |
| Ejes 1 y 2 | 2 | | Eje 2 — Patrón AAA | 5 |
| otras | 10 | | **Eje 4 — Inmutabilidad** | **2** |
| | | | **Eje 6 — Testeabilidad/cobertura** | **1** |

> **Corrección al informe anterior:** afirmaba *"30 de 44 eligieron la misma pareja (3 y 5)"*. El conteo real de declaraciones explícitas es **13**. La conclusión de fondo sí se sostiene: **los Ejes 4 y 6 quedaron prácticamente sin trabajar** — dato relevante para rediseñar el próximo foro.

### 5. Error técnico compartido: «`StepVerifier.create()` ya se suscribe»

Referencia correcta: `create()` construye el guion de expectativas; **la suscripción ocurre en el método terminal** (`verify()` / `verifyComplete()` / `verifyError()`).

| Veredicto | Alumnos |
|---|---|
| **Error confirmado** | Camila Maldonado · Carlos Guanoluisa · Maribel Amaguaña |
| **Contradicción interna** (afirma ambas cosas) | Fernando Sáenz |
| **Formulación ambigua** | Ana Rosero |
| **Correcto y explícito** | Caterine Muzo · Carlos Meneses · Jonathan Moreta · Dennis Andrade · Edison Chiluiza · Hugo Montachana · José Hugo Grande · **Darwin Ganán** · **Verónica Yampuezan** |

> **Correcciones al informe anterior:** clasificaba a Ana Rosero como correcta (es ambigua) y omitía a Darwin Ganán y Verónica Yampuezan de la lista de aciertos.

**Dato destacable:** dos alumnos **corrigieron este error a un compañero, citando la documentación** — Edison Chiluiza y Caterine Muzo. Son las dos mejores réplicas del foro.

### 6. Segundo error técnico no detectado antes
**Maribel Amaguaña:** *"Cuando un Flux o Mono incluye retardos de tiempo (delayElements o interval), usar `StepVerifier.create(...)` **bloquearía la ejecución**."* — `create()` no bloquea; el problema es la espera en tiempo real, que se resuelve con `withVirtualTime` (que ella misma recomienda a continuación).

### 7. 🚨 Plantilla de IA sin depurar
**Katherine Vargas** pegó en su aporte inicial, después de la conclusión, el andamiaje del asistente que usó:

> *"**Modelos para las dos réplicas** — Debes adaptarlas a lo que realmente escriban tus compañeros. **Réplica 1: sobre copias defensivas** […] **Réplica 2: sobre StepVerifier** […]"*

Las instrucciones dirigidas a ella quedaron visibles en el foro. Sus réplicas reales (mensajes 2 y 3, dirigidas a Liliana y a Carlos) **sí son propias y distintas de esas plantillas**, por lo que el criterio Réplicas no se ve afectado. **La decisión sobre integridad académica corresponde al docente**; aquí solo se ajusta Profundidad por tratarse de material no revisado antes de publicar.

---

## 📊 Calificaciones

| # | Estudiante | Msj | Prof. /4 | Rép. /4 | Enf. /2 | **Nota /10** | Moodle /20 | Δ |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | BRUNO ALEJANDRO TOBAR IGUASNIA | 3 | 4.0 | 4.0 | 2.0 | **10.0** | 20 | = |
| 2 | CATERINE ROCIO MUZO SAMUEZA | 3 | 4.0 | 4.0 | 2.0 | **10.0** | 20 | = |
| 3 | JOHN ANDERSON AUCANZHALA CRIOLLO | 3 | 4.0 | 4.0 | 2.0 | **10.0** | 20 | **+0.5** |
| 4 | CARLOS VICENTE MENESES MORALES | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | = |
| 5 | DAVID LEANDRO CORREA BELTRAN | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | **+0.5** |
| 6 | HARVEY JOEL FONSECA ESCOBAR | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | **+0.5** |
| 7 | JUAN DIEGO ALBARRACIN HIDALGO | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | = |
| 8 | MIGUEL ANGEL MOROCHO PILATAXI | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | = |
| 9 | TIFFANI NATHALIA TORRES DIAZ | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | = |
| 10 | FRANCIS LEONELA PEREZ MORENO | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 | **+1.0** |
| 11 | ALEX JAVIER CANCHIGNIA VASCO | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 12 | CARLOS ANDRES GUANOLUISA TORRES | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 13 | DARWIN PATRICIO GANAN LUGMAÑA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 14 | DAVID JOEL SARAGURO RENDON | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 15 | EDISON JAVIER CHILUIZA GUALPA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 16 | JOSE HUGO GRANDE VELASQUEZ | 2 | 3.5 | 3.5 | 2.0 | **9.0** | 18 | **+1.0** |
| 17 | KEILA ESTEFANIA GALEANO ALVAREZ | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 | = |
| 18 | ANA ALEJANDRA ROSERO CHILUISA | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 | **−0.5** |
| 19 | ANGIE NICOLE ALVARADO ALCIVAR | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 | = |
| 20 | DANIEL ALFONSO CHAVEZ TAMAYO | 3 | 3.5 | 3.0 | 2.0 | **8.5** | 17 | = |
| 21 | DENNIS ALEXANDER ANDRADE GUAMAN | 3 | 3.5 | 3.0 | 2.0 | **8.5** | 17 | **+0.5** |
| 22 | MARIBEL JACKELINE AMAGUAÑA REINOSO | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 | **−0.5** |
| 23 | MARTHA PATRICIA LAPUERTA QUINATOA | 3 | 3.0 | 3.0 | 2.0 | **8.0** | 16 | = |
| 24 | MILTON ARIEL CUEVA GUAMINGO | 3 | 2.5 | 3.5 | 2.0 | **8.0** | 16 | = |
| 25 | SAMANTHA SOLEDAD NOVILLO BETANCOURT | 3 | 2.0 | 4.0 | 2.0 | **8.0** | 16 | = |
| 26 | ANTHONY SAMIR LEON JATIVA | 3 | 3.0 | 2.5 | 2.0 | **7.5** | 15 | = |
| 27 | JERSON JOEL CALDERON LLUMIQUINGA | 3 | 2.5 | 3.0 | 2.0 | **7.5** | 15 | = |
| 28 | JUAN FERNANDO QUINTEROS SAGUMA | 3 | 3.5 | 2.0 | 2.0 | **7.5** | 15 | = |
| 29 | KATHERINE ELIZABETH VARGAS MEDINA ⚠️ | 3 | 1.5 | 4.0 | 2.0 | **7.5** | 15 | **−1.0** |
| 30 | VERONICA JANETH YAMPUEZAN BURBANO | 3 | 2.5 | 3.0 | 2.0 | **7.5** | 15 | = |
| 31 | JAVIER NEICER BRAVO MACIAS | 3 | 2.5 | 2.5 | 2.0 | **7.0** | 14 | = |
| 32 | KLEVER STALIN ARMIJOS HURTADO | 3 | 2.0 | 3.0 | 2.0 | **7.0** | 14 | = |
| 33 | MILENA MICHELL IBARRA DIAZ | 3 | 3.0 | 2.0 | 2.0 | **7.0** | 14 | = |
| 34 | DALINDA ANABEL MOLINA FIGUEROA | 3 | 2.5 | 2.0 | 2.0 | **6.5** | 13 | = |
| 35 | DANIEL ENRIQUE CUÑEZ PAGUAY | 3 | 2.0 | 2.5 | 2.0 | **6.5** | 13 | = |
| 36 | FABRICIO FERNANDO BAQUERO LOPEZ | 3 | 2.5 | 2.0 | 2.0 | **6.5** | 13 | = |
| 37 | FERNANDO DANIEL SAENZ NOGALES | 3 | 3.0 | 1.5 | 2.0 | **6.5** | 13 | = |
| 38 | JENNIFER NATHALY LOOR MECIAS | 3 | 2.5 | 2.0 | 2.0 | **6.5** | 13 | = |
| 39 | JONATHAN MIGUEL MORETA GUAMAN | 1 | 3.5 | 1.0 | 2.0 | **6.5** | 13 | **+0.5** |
| 40 | LILIANA ELIZABETH LESANO TIPANTUÑA | 3 | 2.5 | 2.0 | 2.0 | **6.5** | 13 | = |
| 41 | STEVEN GERMAN CALUÑA ROJAS | 3 | 2.0 | 2.5 | 2.0 | **6.5** | 13 | = |
| 42 | CAMILA JOSE MALDONADO REINA | 1 | 3.0 | 1.0 | 2.0 | **6.0** | 12 | = |
| 43 | PABLO LEONARDO DEFAZ AREQUIPA | 3 | 2.0 | 1.5 | 2.0 | **5.5** | 11 | **+1.5** |
| — | **HUGO EDUARDO MONTACHANA SIZA** | 4 | *pendiente* | 4.0 | 2.0 | **≥6.0** | — | 🔒 |

**Promedio del curso (43 calificados): 8.09 / 10**
**Distribución:** 10.0 → 3 · 9.5 → 7 · 9.0 → 7 · 8.5 → 5 · 8.0 → 3 · 7.5 → 5 · 7.0 → 3 · 6.5 → 8 · 6.0 → 1 · 5.5 → 1

> **Nota:** la numeración de filas 17–43 se corre en uno tras la reubicación de Francis Pérez. El desglose criterio por criterio de los 44 está en `FORO-junit-detalle-por-criterio.md`.

---

## 📝 Fichas de los casos con cambio o con observación

### 🔒 HUGO EDUARDO MONTACHANA SIZA — **pendiente**
Sus mensajes 1 y 2 tienen **632 y 150 caracteres de cuerpo**: solo el saludo. El contenido está en dos adjuntos que la página guardada no incluye:
- `Eje_3_Aserciones_elegir_la_correcta_Primera Intervencion.pdf`
- `Eje_4_Probar_inmutabilidad_y_efectos_secundarios_ Segunda Intervencion.pdf`

**Réplicas 4.0 confirmadas** y están entre las mejores del foro: corrige a un compañero que su clase **no** es inmutable porque el getter devuelve la lista interna, propone `List.copyOf()`, añade `assertThrows(UnsupportedOperationException.class, ...)`, mejora el nombre del método y aporta `@DisplayName`. También enuncia correctamente el comportamiento de `StepVerifier.create()`.

**Acción requerida:** abrir los dos PDF en Moodle y asignar Profundidad. Nota mínima asegurada **6.0/10**.

### ⬆️ PABLO LEONARDO DEFAZ AREQUIPA — 4.0 → **5.5** (+1.5)
**Motivo principal: la acusación de plagio del informe anterior no se sostiene.** La coincidencia global con Milena Ibarra es **3.3 %**, no 18 %. Lo real es **un párrafo** reutilizado en su tercera intervención (Milena publicó a las 18:25, Pablo a las 22:16 del 25/07):

> **Milena:** *"…ayuda a **entender** que no basta con verificar que dos objetos tengan el mismo contenido, sino que en algunos casos también es necesario comprobar que no compartan la misma referencia."*
> **Pablo:** *"…ayuda a **comprender** que no basta con verificar que dos objetos tengan el mismo contenido, sino que en algunos casos también es necesario comprobar que no compartan la misma referencia **en memoria**."*

**Profundidad 1.0 → 2.0.** El nivel Bajo de la rúbrica exige *"confunde igualdad vs. identidad o unidad vs. integración"* y **Pablo no confunde ninguna de las dos**: su distinción unitaria / integración / end-to-end es correcta, desarrolla dos ejes (1 y 2) y cita 4 referencias. Se mantiene en nivel Medio por superficialidad y porque **sus tests están en Python/pytest en un foro de JUnit**.

**Réplicas 1.0 → 1.5.** Dos réplicas, ambas confirmatorias, una con el párrafo reutilizado.

### ⬇️ KATHERINE ELIZABETH VARGAS MEDINA — 8.5 → **7.5** (−1.0) ⚠️
**Profundidad 2.5 → 1.5.** Su aporte inicial termina con el andamiaje del asistente de IA sin depurar: *"Modelos para las dos réplicas — Debes adaptarlas a lo que realmente escriban tus compañeros"*, seguido de dos réplicas plantilla. Publicó sin revisar.

Su contenido de los Ejes 3 y 5 es correcto y trae código propio, y **sus réplicas reales (mensajes 2 y 3) sí son suyas**, dirigidas a Liliana y a Carlos, distintas de las plantillas — por eso Réplicas se mantiene en 4.0.

**La calificación de integridad académica es decisión del docente**; este ajuste responde únicamente a que el aporte no fue material revisado.

### ⬆️ JOHN ANDERSON AUCANZHALA CRIOLLO — 9.5 → **10.0** (+0.5)
**Profundidad 3.5 → 4.0.** Sus réplicas son las más densas técnicamente del foro y aportan cuatro distinciones que **no están en el enunciado**:
1. Copia superficial vs. profunda: `new ArrayList<>(original)` no copia los elementos, solo las referencias — el test del compañero pasa con `String` pero no generaliza a objetos mutables.
2. **String interning y caché de `Integer` (−128..127)** invalidan `assertNotSame` como prueba de copia en esos tipos.
3. Taxonomía stub / mock / fake y por qué no son intercambiables.
4. Un `equals()` no sobrescrito hace que `assertEquals` compare identidad **en silencio**.

### ⬆️ JOSE HUGO GRANDE VELASQUEZ — 8.0 → **9.0** (+1.0)
**Réplicas 2.5 → 3.5.** El informe anterior lo penalizó por dirigirse a "Compañero/a" en genérico. Es un defecto de forma, pero el **contenido de ambas réplicas es plenamente constructivo**: demuestra que `assertEquals` no basta, propone la aserción de comportamiento (`assertFalse(objeto.getElementos().contains(...))` tras mutar el original), **renombra el test** a `constructor_listaOriginalModificada_noCambiaEstadoInterno`, compara `block()` + `assertEquals` frente a `StepVerifier`, y acota cuándo usar `expectNext` / `expectNextMatches` / `expectNextCount`. Cita 4 fuentes.

### ⬆️ DAVID LEANDRO CORREA BELTRAN — 9.0 → **9.5** (+0.5)
**Profundidad 3.0 → 3.5.** Uno de los **dos únicos alumnos que trabajaron los Ejes 2 y 6** (los abandonados por el curso), con un tratamiento sólido de cobertura vs. corrección y casos límite. Y su réplica aporta una trampa real que nadie más menciona:

> `assertEquals` sobre arrays (`int[]`, `String[]`) **compara referencias, no contenido**, porque los arrays no sobrescriben `equals()`. Hay que usar `assertArrayEquals`.

### ⬆️ HARVEY JOEL FONSECA ESCOBAR — 9.0 → **9.5** (+0.5)
**Profundidad 3.0 → 3.5.** Sus dos réplicas incorporan material que va más allá del enunciado: `assertAll` para no detener el diagnóstico en la primera aserción fallida, el mecanismo de `@TestInstance(Lifecycle.PER_METHOD)` y por qué `static` lo elude, **pruebas de mutación con PIT** como medida real de eficacia frente a la cobertura de líneas, y `@ParameterizedTest` con `@NullAndEmptySource` para los casos límite.

### ⬆️ DENNIS ALEXANDER ANDRADE GUAMAN — 8.0 → **8.5** (+0.5)
**Enfoque 1.5 → 2.0.** Se le había penalizado por mezclar concepto con proyecto. Pero él mismo delimita el marco de forma explícita: *"MediTrack sirve como ejemplo cercano para aterrizar estas ideas, pero lo importante aquí no son sus clases, sino los fundamentos que hacen que una prueba sea confiable."* Usa el proyecto como ilustración, no como reporte de avance. Además cierra su aporte planteando una pregunta al foro, y enuncia correctamente el comportamiento de `StepVerifier.create()`.

### ⬆️ JONATHAN MIGUEL MORETA GUAMAN — 6.0 → **6.5** (+0.5)
**Profundidad 3.0 → 3.5.** Con un solo mensaje, es **el único que advierte que la pregunta detonante no tiene respuesta automática**: *"depende de si la clase sobreescribió `equals()`. Si no lo hizo, hereda el de Object, que compara por identidad, y ahí `assertEquals` fallaría aunque los datos sean idénticos."* Suma el concepto de **"falso verde"** y un relato impecable de la suscripción diferida. Réplicas se mantiene en 1.0 (no participó más).

### ⬇️ MARIBEL JACKELINE AMAGUAÑA REINOSO — 9.0 → **8.5** (−0.5)
**Profundidad 3.0 → 2.5.** Dos errores técnicos, no uno:
1. *"`StepVerifier.create(...)` se suscribe internamente al Publisher"* — ya identificado.
2. *"Cuando un Flux o Mono incluye retardos de tiempo (`delayElements` o `interval`), usar `StepVerifier.create(...)` bloquearía la ejecución"* — no detectado antes. `create()` no bloquea.

Su trabajo por lo demás es bueno: código correcto, `Clock.fixed`, `@RepeatedTest(50, failureThreshold = 1)`, copia superficial vs. profunda y `withVirtualTime`. Réplicas 4.0 se mantiene.

### ⬇️ ANA ALEJANDRA ROSERO CHILUISA — 9.0 → **8.5** (−0.5)
**Profundidad 3.0 → 2.5.** El informe anterior la clasificó entre quienes enuncian correctamente el comportamiento de `StepVerifier`. Es **ambigua**: escribe *"se suscribe al flujo cuando se ejecuta la verificación"* (correcto) pero después *"En esta prueba, `StepVerifier.create()` se suscribe al flujo devuelto por el servicio"* (impreciso). Sus réplicas son excelentes y mantienen 4.0.

---

## 🔍 Observaciones destacadas (sin efecto en la nota)

**Las dos mejores réplicas del foro** son correcciones técnicas a un compañero, con documentación:

- **Edison Chiluiza:** *"dices que StepVerifier se suscribe al flujo apenas se llama a `create()`, pero según la documentación oficial no es exactamente así: `create()` solo arma el guion de expectativas, la suscripción real ocurre hasta que llamas a un método terminal […] si alguien pone código con efectos secundarios entre el `create()` y el `verifyComplete()` pensando que ya se suscribió, se puede confundir con el orden real de ejecución."*

- **Caterine Muzo** (a Maribel): *"Ambas afirmaciones no pueden ser ciertas a la vez, y la segunda es la correcta: `StepVerifier.create()` solo construye la cadena de expectativas (un `DefaultVerifySubscriber` configurado), pero la suscripción real al Publisher ocurre recién cuando se invoca un método terminal."* Además propone **dividir un test con tres aserciones heterogéneas en tres tests atómicos**, aplicando el principio de "una sola razón para fallar".

**Réplica correctiva más fina sobre la propia argumentación** — Miguel Morocho señala que el compañero invirtió el sentido del argumento: el riesgo no es que ambas listas sean la misma instancia y `assertEquals` no lo detecte, sino que **si el desarrollador olvida la copia defensiva, `assertEquals` pasa igual** porque el contenido es idéntico. Solo `assertNotSame` atrapa ese bug.

**Sin evidencia de copia entre estudiantes.** Ningún par supera el 5 % de coincidencia. La única reutilización textual verificada es el párrafo Milena → Pablo ya descrito.

---

## 📌 Recomendaciones para el próximo foro

1. **Guardar la página con anidamiento** (vista "Mostrar respuestas anidadas") para poder verificar a cuántos compañeros distintos replicó cada alumno. En vista plana ese criterio no es auditable.
2. **Exigir el aporte en el cuerpo del mensaje, no como adjunto.** El caso de Hugo Montachana bloquea la calificación.
3. **Asignar ejes por sorteo o por lista.** Los Ejes 4 y 6 recibieron 2 y 1 menciones frente a las 23 y 19 de los Ejes 3 y 5; el debate se concentró casi por completo en dos temas.
4. **Exigir que el fragmento de test sea en JUnit/Java.** El caso de Pablo Defaz (Python) muestra que el enunciado no lo especifica.
5. **Cerrar el hueco de la rúbrica.** La banda de Profundidad salta de "Bajo (1)" a "Medio (2)" a "Alto (3–4)" sin definir 1.5 ni 2.5, valores que en la práctica son necesarios; conviene explicitarlos.

---

*Revisión realizada sobre los 128 mensajes de estudiantes. Verificaciones automáticas aplicadas al 100 % del corpus; lectura íntegra de los 44 expedientes.*
stifica, estudiante por estudiante, **por qué cada criterio recibió el puntaje que recibió**, anclando cada decisión en el descriptor de la rúbrica y citando la evidencia del foro.

---

## Descriptores aplicados

| | 🟥 Bajo | 🟨 Medio | 🟩 Alto |
|---|---|---|---|
| **Profundidad /4** | 1.0–1.5 — copia definiciones; confunde igualdad vs. identidad o unitaria vs. integración | 2.0–2.5 — explica bien pero de forma superficial | 3.0–4.0 — argumenta con precisión, distingue conceptos finos, respalda con código/documentación |
| **Réplicas /4** | 1.0–1.5 — no replica, o solo "de acuerdo" | 2.0–2.5 — replica a 1 aportando algo | 3.0–4.0 — replica a ≥2 con crítica constructiva |
| **Enfoque /2** | 1.0 — reporta su avance | 1.5 — mezcla concepto con actividad | 2.0 — 100 % fundamentos |

**Reglas de desempate dentro de la banda Alta de Profundidad:** el **4.0** exige las cuatro condiciones simultáneas — ≥2 ejes desarrollados · sin errores técnicos · una distinción propia ausente del enunciado · código correcto **y** documentación citada. Falta una → 3.5. Cualquier error técnico o ausencia de código → tope 3.0.

**Regla del 4.0 en Réplicas:** las **dos** réplicas deben contener corrección, mejora concreta o caso límite. Una crítica + una confirmatoria → 3.0–3.5. Dos confirmatorias → 2.0.

---

# 10.0 / 10

## BRUNO ALEJANDRO TOBAR IGUASNIA · 4.0 + 4.0 + 2.0
**Profundidad 4.0** — Ejes 3 y 5. Cuatro bloques de código correctos y nombrados según convención (`reservas_conMismosDatos_sonIgualesPeroNoLaMismaInstancia`, `constructor_listaMutable_creaUnaCopiaDefensiva`, `filtrarNumerosPares_emiteDosYCuatro`, `obtenerReserva_emiteUnaReservaActiva`). Dos referencias con autoría completa. **Distinción propia:** *"assertNotSame por sí solo no demuestra la inmutabilidad. El testeo más fuerte consiste en modificar la colección original y verificar que el estado interno permanezca intacto"* — y lo prueba en el mismo test. Enuncia correctamente la suscripción diferida: *"al ejecutar verify(), verifyComplete() o alguna variante, se realiza la suscripción"*. Cumple las cuatro condiciones.
**Réplicas 4.0** — A Patricia: añade `assertNotSame` con test completo a un ejemplo que solo comprobaba contenido. A Carlos: propone `List.copyOf()` y advierte que **la inmutabilidad obtenida es superficial** si la lista contiene objetos mutables.
**Enfoque 2.0** — Ninguna mención a su proyecto.

## CATERINE ROCIO MUZO SAMUEZA · 4.0 + 4.0 + 2.0
**Profundidad 4.0** — Ejes 1 y 5, con tesis propia declarada de entrada: *"las pruebas unitarias no cambian de propósito en la programación reactiva; lo que cambia es la forma de observar y verificar"*. Responde las cuatro sub-preguntas de cada eje. Código correcto. Tres referencias.
**Réplicas 4.0** — Las dos son correctivas y de alto nivel. A Keila: le señala que **no bajó su marco teórico a un caso de prueba** y le escribe el test; corrige que "inmodificable **o** copia independiente" son dos fallos distintos que deben probarse por separado; y objeta que redirigir `System.out` **no** equivale al desacoplamiento por abstracción, proponiendo un mock de `Writer`. A Maribel: detecta la contradicción interna, la resuelve citando el `DefaultVerifySubscriber`, y propone **dividir un test con tres aserciones heterogéneas en tres tests atómicos** aplicando "una sola razón para fallar".
**Enfoque 2.0** — Conceptual puro.

## JOHN ANDERSON AUCANZHALA CRIOLLO · 4.0 + 4.0 + 2.0
**Profundidad 4.0** — Ejes 1 y 3. Código con contraste explícito malo/bueno (reloj del sistema vs. `Clock` inyectado). Conclusión propia que articula los dos ejes: *"un test perfectamente aislado pierde todo su valor si usa assertEquals cuando debía usar assertNotSame, porque termina certificando una propiedad que no era la que importaba"*. No incluye referencias formales en el aporte inicial, pero **las cuatro distinciones finas que introduce** (detalladas abajo) satisfacen con holgura el descriptor *"distingue conceptos finos"* de la banda Alta.
**Réplicas 4.0** — Las más densas del foro. (1) Copia superficial vs. profunda: `new ArrayList<>(original)` no copia los elementos, solo sus referencias — el test del compañero pasa con `String` pero no generaliza. (2) **String interning y caché de `Integer` (−128..127)** invalidan `assertNotSame` como prueba de copia en esos tipos. (3) Taxonomía stub / mock / fake citando *Mocks Aren't Stubs*. (4) Un `equals()` no sobrescrito hace que `assertEquals` compare identidad **en silencio**.
**Enfoque 2.0** — Conceptual puro.

---

# 9.5 / 10

## CARLOS VICENTE MENESES MORALES · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — Ejes 3, 4 y 5. Código correcto con fases AAA comentadas. **Distinción propia valiosa:** separa colección *no modificable* de colección *inmutable* — *"Collections.unmodifiableList impide modificaciones a través de la vista devuelta; no obstante, los cambios realizados directamente sobre la colección de respaldo podrían seguir reflejándose. La solución consiste en crear primero una copia y luego entregar una vista de solo lectura"*. Enuncia correctamente la suscripción diferida. **No alcanza 4.0:** atribuye la distinción igualdad/identidad a *"la documentación de JUnit 4"* trabajando sobre JUnit 5, y no incluye referencias formales.
**Réplicas 4.0** — Primera: precisa que `assertEquals` solo pasa si la clase implementa `equals()`/`hashCode()`, refuerza con `assertThrows(UnsupportedOperationException.class, ...)` y advierte que **`expectNextCount` puede aprobar aunque los elementos emitidos sean incorrectos**, con ejemplo. Segunda: matiza el aislamiento (controlar colaboradores, no probar cada método por separado), amplía causas de flakiness y aporta el test `constructor_listaOriginalModificada_estadoInternoPermaneceAislado`.
**Enfoque 2.0** — Conceptual puro.

## DAVID LEANDRO CORREA BELTRAN · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — **Ejes 2 y 6** — de los únicos que trabajaron el Eje 6, el más abandonado del foro. Desarrolla métodos puros, inyección de dependencias, estado global mutable, cobertura y casos límite, con un ejemplo propio de test que da 100 % de cobertura **sin un solo assert significativo**. **No alcanza 4.0:** sin referencias.
**Réplicas 4.0** — A Meneses: aporta una trampa que nadie más detecta — *"`assertEquals` sobre arrays no compara contenido, porque los arrays en Java no sobreescriben `equals()`, sino que heredan el de `Object`"* — con código de contraste y la corrección (`assertArrayEquals`). A Dennis: señala que `expectNextMatches` solo devuelve true/false y **no dice qué propiedad falló**, proponiendo `consumeNextWith(...)` con aserciones dentro y `expectNextSequence(...)` para secuencias completas.
**Enfoque 2.0** — Conceptual puro.

## HARVEY JOEL FONSECA ESCOBAR · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — Ejes 3 y 5. Código correcto con contraste entre la prueba que engaña y la que prueba. Tres referencias, **aunque una es irrelevante al tema** (un artículo sobre patrones Saga en microservicios). Sin distinción propia en el aporte inicial → no alcanza 4.0.
**Réplicas 4.0** — A Miguel: explica el mecanismo de `@TestInstance(Lifecycle.PER_METHOD)` y **por qué una variable `static` lo elude** al vivir en el ClassLoader; propone `@BeforeEach` o `@Isolated`; y corrige la lectura de "una sola razón para fallar" proponiendo `assertAll` para no detener el diagnóstico en la primera aserción fallida. A David: introduce **pruebas de mutación con PIT** como medida real de eficacia frente a la cobertura de líneas, y `@ParameterizedTest` con `@NullAndEmptySource`/`@ValueSource` para los casos límite.
**Enfoque 2.0** — Conceptual puro.

## JUAN DIEGO ALBARRACIN HIDALGO · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — **Ejes 1 y 6**. Cita a Fowler, Beck y la documentación de **JaCoCo**, explicando sus contadores de cobertura. Código mínimo pero correcto. No alcanza 4.0: el desarrollo es canónico, sin una distinción propia.
**Réplicas 4.0** — A Steven, dos correcciones: que **el aislamiento no exige probar la clase completamente sola** (puede colaborar con objetos simples si no hay recursos externos), y que mezclar las fases AAA *"no reduce necesariamente la eficiencia de ejecución, sino principalmente la claridad y el mantenimiento"*. A Edison: precisa que `assertThrows` **acepta también subclases** y que existe `assertThrowsExactly`; y objeta que redirigir `System.out` modifica un recurso global y **puede interferir si las pruebas corren en paralelo**, proponiendo inyectar un `PrintStream` o `Consumer<String>`.
**Enfoque 2.0** — Conceptual puro.

## MIGUEL ANGEL MOROCHO PILATAXI · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — Ejes 1 y 2. Código de flakiness por variable `static` compartida entre dos tests, con el diagnóstico correcto: *"el problema casi nunca está en tu lógica de producción, sino en algo compartido entre pruebas"*. Idea propia bien articulada: *"el nombre describe una sola condición, el Act ejecuta una sola acción, y el Assert verifica una sola cosa"*. Sin referencias → no alcanza 4.0.
**Réplicas 4.0** — Primera: añade la quinta letra de FIRST (**Self-validating**) y, sobre todo, **corrige la dirección del argumento** de su compañera: *"pareciera que el problema es que ambas listas podrían ser la misma instancia… El riesgo real es el caso contrario: si el desarrollador olvida hacer la copia defensiva y retorna directamente la referencia interna, `assertEquals` igual pasa"*, con código de contraste. Segunda: detecta que el test del compañero compara **dos llamadas al mismo getter**, lo que no prueba protección del estado, y propone mutar la lista retornada; añade `withVirtualTime` con código.
**Enfoque 2.0** — Conceptual puro.

## TIFFANI NATHALIA TORRES DIAZ · 3.5 + 4.0 + 2.0
**Profundidad 3.5** — Ejes 1 y 3. Desarrollo ordenado, correcto y completo, con código y una referencia. No alcanza 4.0 por ausencia de distinción propia: sistematiza bien el canon sin abrir un ángulo nuevo.
**Réplicas 4.0** — A Maribel: añade verificar el estado tras modificación externa, contemplar escenarios de error con `expectError`/`verify()`, y `withVirtualTime()` para evitar dependencias del tiempo real. A Miguel: **corrige la correspondencia entre el nombre del test y su aserción** — `calcularDescuento_conClientePremium_aplica20Porciento` verifica el total resultante, no el descuento, y propone `calcularTotalConDescuento_clientePremium_retornaTotalConVeintePorCientoMenos`; añade la tolerancia en `assertEquals` de `double` y el uso de variables locales frente a `static`.
**Enfoque 2.0** — Conceptual puro.

## FRANCIS LEONELA PEREZ MORENO · 3.5 + 4.0 + 2.0 — ⬆️ **ajuste**
**Profundidad 3.5** — Ejes 1 y 3. Código con contraste flaky/determinista usando `Clock.fixed`. **Explicación causal propia:** *"estas cuatro propiedades están relacionadas causalmente, no son una lista arbitraria… si una prueba depende de I/O real, dos cosas se rompen a la vez: deja de ser rápida y deja de ser determinista"*. Sin referencias en el aporte inicial → no alcanza 4.0.
**Réplicas 4.0** — *Elevado de 3.0.* **Ambas réplicas corrigen**, no complementan. A Bruno: *"asumes que ReservationEvent implementa correctamente `equals()`. Si la clase no sobrescribe este método, el primer `assertEquals()` fallará"*, propone `assertIterableEquals()` para colecciones, y añade `expectError(Clase.class)` y **`thenCancel()` para pruebas de cancelación de suscripciones**. A Anthony: *"dices que una prueba unitaria evita depender de componentes externos, pero no explicas cómo lograrlo"*, aporta el ejemplo con mock, señala el mismo riesgo de `equals()` no sobrescrito y añade **`assertThrowsExactly()`** para no capturar subclases.
**Enfoque 2.0** — Conceptual puro.

---

# 9.0 / 10

## ALEX JAVIER CANCHIGNIA VASCO · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — Ejes 3 y 5. Código correcto con contraste `probarCopia_Incorrecto` / `probarCopia_Correcto`. Tres referencias. Advierte el verde falso si falta `verifyComplete()`. **Tope 3.0:** las analogías (fotocopias, hojas de papel, jugo y extractor) sustituyen la precisión técnica en varios pasajes, y no aporta una distinción que no esté en el enunciado.
**Réplicas 4.0** — Primera: aprovecha que `assertThrows` **retorna la excepción** para validar también el mensaje, y propone nombre de test. Segunda: **corrige una mala práctica** — retornar `new ArrayList<>(...)` sigue permitiendo que el consumidor altere la copia; propone `List.copyOf()`/`Collections.unmodifiableList()`, añade `assertThrows(UnsupportedOperationException.class, ...)` y refactoriza el nombre con `@DisplayName`.
**Enfoque 2.0** — Conceptual puro.

## CARLOS ANDRES GUANOLUISA TORRES · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — Ejes 3 y 5, más las cuatro preguntas detonantes. Cita la especificación Reactive Streams (*"Nothing happens until you subscribe"*). **Tope 3.0 por error técnico:** *"StepVerifier.create(publisher) se suscribe internamente al Publisher"*, contradicho por él mismo tres líneas después al describir el método terminal como desencadenante.
**Réplicas 4.0** — Primera: **corrige un matiz de diseño** — `assertNotSame` pasa con `new ArrayList<>()` pero *"la lista retornada sigue siendo mutable"*; propone `List.copyOf()`/`unmodifiableList()` con `assertThrows`; y añade la inyección de `Clock.fixed` con referencia a Oracle. Segunda: aporta `withVirtualTime()` con código y `consumeNextWith(...)` para objetos con atributos generados dinámicamente (UUID, timestamps), con referencia.
**Enfoque 2.0** — Conceptual puro.

## DARWIN PATRICIO GANAN LUGMAÑA · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — Ejes 2 y 5. Código correcto. Dos referencias (Khorikov, Reactor). **Enuncia correctamente la suscripción diferida:** *"verifyComplete() es crucial, ya que dispara la suscripción"*. **Tope 3.0:** reproduce el canon sin distinción propia, y varios bloques quedaron con marcadores de formato pegados (`code` / `Java`) que delatan un pegado sin revisar.
**Réplicas 4.0** — A Katherine: propone `assertThrows` sobre la colección recuperada para probar **la política de acceso** y no solo la dirección de memoria; e introduce `expectSubscription()` y el contrato de backpressure para Hot Publishers. Segunda: abre el debate solitary vs. sociable con una pregunta directa, propone **AssertJ** como alternativa expresiva con ejemplo, y conecta con la virtualización del tiempo.
**Enfoque 2.0** — Conceptual puro.

## DAVID JOEL SARAGURO RENDON · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — Ejes 3 y 5. Código correcto, dos referencias. **Tope 3.0:** su test `getParticipantes_DebeRetornarCopiaDefensiva` compara **dos llamadas al mismo getter**, lo que demuestra que cada invocación devuelve una instancia distinta pero no que el estado interno esté protegido — se lo señala Miguel Morocho en una réplica.
**Réplicas 4.0** — Primera: propone probar también **la salida** con `assertThrows(UnsupportedOperationException.class, ...)` y renombrar el test explicitando que el orden importa. Segunda: tres correcciones concretas — usar `assertTrue(ex.getMessage().contains(...))` en vez de comparar el mensaje exacto **para evitar tests frágiles**, mantener los genéricos tipados en vez de tipos crudos, y aplicar la nomenclatura `método_condición_resultado`.
**Enfoque 2.0** — Conceptual puro.

## EDISON JAVIER CHILUIZA GUALPA · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — Ejes 3, 4 y 5. Cuatro referencias. Redacción divulgativa correcta y precisa. **Tope 3.0:** su código está en capturas PNG adjuntas, no verificable como texto; y en su propio aporte escribe que la herramienta *"se suscribe al flujo"* sin precisar el momento — aunque lo corrige con exactitud en su réplica.
**Réplicas 4.0** — Primera: **cuestiona críticamente** una afirmación ajena — *"dices que cuando un test pasa a veces y falla a veces podemos estar frente a una prueba flaky, como si el problema fuera automáticamente de la prueba. Pero a veces ese comportamiento es la prueba exponiendo un bug real de concurrencia… si lo arreglas solo del lado del test, terminas escondiendo un bug real"*; añade la taxonomía de test doubles y el dato de que JUnit ejecuta en orden *"intencionalmente no obvio"* a propósito. Segunda: **la mejor corrección técnica del foro** sobre `create()` (citada en el reporte principal), más el señalamiento de que los ejemplos del compañero están sueltos, sin `@Test` ni nombre.
**Enfoque 2.0** — Conceptual puro.

## JOSE HUGO GRANDE VELASQUEZ · 3.5 + 3.5 + 2.0
**Profundidad 3.5** — Ejes 3 y 5. Código correcto con AAA comentado y `assertThrows` verificando el mensaje. **Cuatro referencias formales** (JUnit User Guide, Oracle Java SE 21, Reactor Reference, StepVerifier API). Enuncia correctamente la suscripción diferida. **Distinción propia:** corrige un error de nomenclatura ajeno — *"el nombre correcto del método es `expectNextCount`, no `expectNextCountNo`"*. No alcanza 4.0: se ciñe a los dos ejes más transitados sin abrir un ángulo nuevo.
**Réplicas 3.5** — Contenido plenamente constructivo en ambas: demuestra que `assertEquals` pasa aunque no exista copia, propone `assertFalse(objeto.getElementos().contains(...))` tras mutar el original, **renombra el test** a `constructor_listaOriginalModificada_noCambiaEstadoInterno`, compara `block()`+`assertEquals` frente a `StepVerifier` y acota cuándo usar cada `expectNext*`. **Se descuenta 0.5 por forma:** entrega las dos réplicas dentro de un mismo mensaje y las dirige a *"Compañero/a"* en genérico, lo que impide verificar destinatario.
**Enfoque 2.0** — Conceptual puro.


## KEILA ESTEFANIA GALEANO ALVAREZ · 3.0 + 4.0 + 2.0
**Profundidad 3.0** — **Ejes 1 y 4** — de los dos únicos que trabajaron el Eje 4. Marco teórico sólido: escuelas *solitary* / *sociable* de Fowler, propiedades FIRST, dos vectores de vulnerabilidad de la copia defensiva (entrada y salida) según Bloch, y estrategias para probar `Predicate` y `Consumer`. Cuatro referencias académicas. **Tope 3.0: no incluye ningún fragmento de código**, pese a que el enunciado lo pedía expresamente.
**Réplicas 4.0** — Primera: refuerza que `assertNotSame` nunca prueba inmutabilidad por sí sola y añade que `expectNext()` **es sensible al tipo de Flux (frío/caliente) y al scheduler**, proponiendo `withVirtualTime()`. Segunda: sobre AAA, advierte el riesgo de que el Assert termine validando efectos del Arrange y propone extraerlo a un builder o fixture; conecta la inyección de dependencias con **arquitectura hexagonal**; resume *"la cobertura mide alcance, no corrección"*; y añade un caso límite nuevo — un dato que llega en tipo o formato inesperado.
**Enfoque 2.0** — Conceptual puro.

---

# 8.5 / 10

## ANA ALEJANDRA ROSERO CHILUISA · 2.5 + 4.0 + 2.0
**Profundidad 2.5** — Ejes 3 y 5. Código abundante y contextualizado (Mockito `when/thenReturn`, `expectNextMatches`, `expectErrorMatches`), dos referencias. **Baja a 2.5 por dos motivos:** (1) formulación **ambigua** sobre la suscripción — dice bien *"se suscribe al flujo cuando se ejecuta la verificación"* y después mal *"StepVerifier.create() se suscribe al flujo devuelto por el servicio"*; (2) su primer test de copia defensiva es inconsistente — declara `productosOriginales` con un `String` mientras el objeto maneja `Producto`.
**Réplicas 4.0** — A Javier: precisa que `assertNotSame` **no demuestra completamente la inmutabilidad** y aporta el test que muta la copia y verifica el tamaño. Segunda: eleva el matiz — *"una clase podría devolver una lista nueva que contenga objetos internos mutables compartidos; en ese caso `assertNotSame` pasaría, aunque todavía sería posible modificar indirectamente el estado"* — con test que muta **tanto el original como la copia**.
**Enfoque 2.0** — Conceptual puro.

## ANGIE NICOLE ALVARADO ALCIVAR · 2.5 + 4.0 + 2.0
**Profundidad 2.5** — Tres ejes (1, 3 y 5), cuatro referencias y contenido conceptual correcto. **Baja a 2.5 porque el código no es utilizable:** aparece traducido automáticamente y no compila — `@Prueba` en lugar de `@Test`, `WaitNext(a, b, c)`, `waitNextMatches`, `ExpectNextCount`, `VerifyError`, `AssertEquals`, `Deposit.getItems()`. El enunciado pedía un *"fragmento de test mínimo"* y lo entregado no lo es.
**Réplicas 4.0** — Primera: aporta `@RepeatedTest(100)` como técnica de diagnóstico de flakiness y explota que `assertThrows` devuelve la instancia para validar el mensaje, con código. Segunda: **corrige el diseño** — propone `List.copyOf()` sobre `new ArrayList<>()` con un test que verifica ambas cosas (mutación externa y `UnsupportedOperationException`), y advierte del verde falso al olvidar `.verifyComplete()`.
**Enfoque 2.0** — Conceptual puro.

## DANIEL ALFONSO CHAVEZ TAMAYO · 3.5 + 3.0 + 2.0
**Profundidad 3.5** — Cobertura amplia: ejes 1, 2, 3 y 5. Dos tests correctos y complementarios (`getEmails_alSolicitarLista_debeRetornarCopiaDefensiva` y `constructor_alModificarListaOriginal_debeConservarEstadoInterno`), con la observación acertada de que *"la inmutabilidad se comprueba mediante el comportamiento observable y no solamente revisando que los atributos estén declarados como `final`"*. Dos referencias. No alcanza 4.0 por ausencia de una distinción propia.
**Réplicas 3.0** — A Maribel: **confirmatoria** con un añadido menor sobre estado compartido. A Jennifer: **sí constructiva** — matiza que varias aserciones son válidas si comprueban el mismo comportamiento, y recomienda **`BigDecimal` en lugar de `double` para valores monetarios**, una corrección concreta al ejemplo ajeno. Una crítica + una confirmatoria.
**Enfoque 2.0** — Conceptual puro.

## DENNIS ALEXANDER ANDRADE GUAMAN · 3.5 + 3.0 + 2.0
**Profundidad 3.5** — Ejes 3 y 5. Código correcto. **Enuncia correctamente la suscripción diferida** citando la documentación. **Distinción propia:** diferencia una excepción lanzada al invocar el método de un error emitido como señal por `Mono.error(...)`, y explica por qué en ese caso `assertThrows` no es la herramienta. Además observa que *"si `assertSame` pasara, no sería una buena noticia"*. Cierra planteando una pregunta al foro. Sin referencias formales → no alcanza 4.0.
**Réplicas 3.0** — Primera: **confirmatoria**, con desarrollo propio sobre aislamiento del estado. Segunda: **constructiva** — advierte que `expectNextCount(3)` *"confirma que hubo tres emisiones, pero no revisa cuáles fueron"* y recomienda `expectNext`/`expectNextMatches`; refuerza el papel de la señal terminal.
**Enfoque 2.0** — *Corregido respecto al informe previo.* Usa MediTrack como ilustración pero **delimita el marco explícitamente**: *"MediTrack sirve como ejemplo cercano para aterrizar estas ideas, pero lo importante aquí no son sus clases, sino los fundamentos"*. No reporta avance.

## MARIBEL JACKELINE AMAGUAÑA REINOSO · 2.5 + 4.0 + 2.0
**Profundidad 2.5** — Ejes 3 y 5. Código correcto con `@DisplayName` y nomenclatura `dado…cuando…entonces`; responde una pregunta detonante con `@RepeatedTest(100)` y `withVirtualTime`. **Baja a 2.5 por dos errores técnicos:** (1) *"StepVerifier.create(...) se suscribe internamente al Publisher"*; (2) *"Cuando un Flux o Mono incluye retardos de tiempo (`delayElements` o `interval`), usar `StepVerifier.create(...)` **bloquearía la ejecución**"* — `create()` no bloquea; el problema es la espera en tiempo real.
**Réplicas 4.0** — A Katherine: aporta la inyección de `java.time.Clock` con `Clock.fixed(...)` y código completo, más `@RepeatedTest(value = 50, failureThreshold = 1)`; y distingue análisis estático (compilador) de análisis dinámico (testing). Segunda: tres precisiones — `assertThrows` tipado en JUnit 5, **copia superficial vs. profunda** (`new ArrayList<>` no protege elementos mutables) y tiempo virtual con `thenAwait`.
**Enfoque 2.0** — Conceptual puro.


---

# 8.0 / 10

## MARTHA PATRICIA LAPUERTA QUINATOA · 3.0 + 3.0 + 2.0
**Profundidad 3.0** — Ejes 3 y 5. Código correcto y tres referencias. Explicación clara del propósito de la copia defensiva: *"la prueba no está verificando solamente un valor, sino una propiedad importante del diseño"*. **Tope 3.0:** desarrollo correcto pero sin distinción propia; el ejemplo de `StepVerifier` es un único fragmento suelto sin `@Test`.
**Réplicas 3.0** — A Bruno: aporte concreto — *"en programación reactiva los errores también hacen parte del flujo de datos"*, y propone `onErrorResume()`/`onErrorMap()` en la cadena con `verifyError()`/`expectErrorMatches()` en la prueba. A Anthony: amplía las causas de flakiness (`LocalDateTime.now()`, aleatorios, asincronía) y propone controlarlas por inyección. Ambas **complementan** con técnica concreta pero ninguna corrige un error del interlocutor.
**Enfoque 2.0** — Conceptual puro.

## MILTON ARIEL CUEVA GUAMINGO · 2.5 + 3.5 + 2.0
**Profundidad 2.5** — Cubre AAA, aserciones, reactivo y cobertura, pero **en prosa continua y sin un solo fragmento de código**; las dos referencias están sin URL ni detalle. El contenido es correcto y honesto (*"al principio pensaba que `assertEquals()` y `assertSame()` hacían prácticamente lo mismo"*) pero se mantiene en el nivel descriptivo.
**Réplicas 3.5** — Primera: **mejora concreta** — propone renombrar `debeConsultarLasCitasPendientesDelPaciente()` a `buscarCitasPendientes_CuandoExistePaciente_DebeRetornarCitasPendientes()` explicando por qué, y valida el uso de `expectErrorMatches()`. Segunda, a Caterine: **caso límite** — *"si una prueba solo verifica la cantidad de elementos emitidos, podría pasar aunque el contenido de esos elementos sea incorrecto"*, con la recomendación de reservar `expectNextCount()` para cuando solo importa la cantidad.
**Enfoque 2.0** — Conceptual puro.

## SAMANTHA SOLEDAD NOVILLO BETANCOURT · 2.0 + 4.0 + 2.0
**Profundidad 2.0** — Ejes 1 y 3, con cuatro referencias y algo de código. **Se queda en banda Media:** la redacción es confusa y con errores de transcripción que afectan la precisión técnica (`assetEquals`, `aseertSame`, `assetNotSame`, `seerThrows`, *"no sea el mismo objetivo en memoria"*), y en un pasaje invierte el sentido de la explicación — *"assertEquals … contenido igual, pero podría ser el mismo objeto"* aparece comentando la línea equivocada. Los conceptos de fondo son correctos, pero la exposición no sostiene el nivel Alto.
**Réplicas 4.0** — A Verónica: **matiz correctivo de calidad** — *"no toda dependencia externa convierte automáticamente una prueba en no unitaria… si usamos `Clock.fixed()` o `Random` con semilla fija podemos tener pruebas deterministas; lo que define lo unitario no es si usa o no un recurso externo, sino que ese recurso esté controlado"*. A David Saraguro: advierte que **el predicado de `expectNextMatches` debe ser determinista y sin efectos secundarios**, o el test se vuelve flaky sin que StepVerifier lo refleje; y propone `recordWith`/`expectRecordedMatches` para validar varias emisiones.
**Enfoque 2.0** — Conceptual puro.

---

# 7.5 / 10

## ANTHONY SAMIR LEON JATIVA · 3.0 + 2.5 + 2.0
**Profundidad 3.0** — Ejes 1 y 3. Desarrollo extenso, correcto y bien razonado, con el contraste explícito entre `this.lista = original;` y `this.lista = new ArrayList<>(original);` para mostrar por qué `assertEquals` no discrimina. Fragmentos de código presentes aunque entrecomillados y sin `@Test`. **Tope 3.0:** sin referencias y sin distinción propia.
**Réplicas 2.5** — Primera: aporta un punto real — qué ocurre si el getter retorna la lista interna aunque el constructor haya copiado. Segunda: **matiz crítico válido** — *"la regla de tener un solo Act debe entenderse más como una buena práctica que como una regla estricta"*. Pero ambas se apoyan mucho en reformular al interlocutor (*"me parece acertada tu explicación…"*) y no llegan a la crítica constructiva plena que exige la banda Alta.
**Enfoque 2.0** — Conceptual puro.

## JERSON JOEL CALDERON LLUMIQUINGA · 2.5 + 3.0 + 2.0
**Profundidad 2.5** — Ejes 1 y 5. Dos referencias correctas. **Sin ningún fragmento de código**, y el desarrollo es una síntesis fiel del enunciado sin aporte propio: enumera las propiedades y los métodos de `StepVerifier` sin ilustrarlos.
**Réplicas 3.0** — A Liliana: **confirmatoria**, apoyada en cita de la guía de JUnit, aporta la idea de "una única razón para fallar". A John: **constructiva** — recoge la distinción copia superficial/profunda, justifica cuándo usar expectativas específicas frente a predicados, y destaca `StepVerifier.withVirtualTime()` frente a `Thread.sleep()`.
**Enfoque 2.0** — Conceptual puro.

## JUAN FERNANDO QUINTEROS SAGUMA · 3.5 + 2.0 + 2.0
**Profundidad 3.5** — Ejes 3 y 5. Código correcto con `@DisplayName` y AAA comentado. Tres referencias oficiales. **Enuncia correctamente la suscripción diferida.** Cubre `expectNext` / `expectNextCount` / `expectNextMatches` y contrasta `verifyComplete()` con `expectErrorMatches(...).verify()`. No alcanza 4.0 por ausencia de distinción propia.
**Réplicas 2.0** — Las dos son **confirmatorias** y repiten el mismo añadido: *"assertNotSame por sí sola no demuestra completamente una copia defensiva… también hay que modificar la colección original"*. La segunda reformula la primera casi punto por punto. No hay corrección ni caso límite nuevo.
**Enfoque 2.0** — Conceptual puro.

## KATHERINE ELIZABETH VARGAS MEDINA · 1.5 + 4.0 + 2.0 — ⚠️
**Profundidad 1.5** — Ejes 3 y 5 con contenido correcto, código propio (`constructor_conListaExterna_debeRealizarCopiaDefensiva`, `assertThrows` con mensaje, filtro con `StepVerifier`) y una observación acertada: *"la comprobación más importante es modificar la lista original y verificar que el estado interno de Reserva no cambie"*. **Pero el mensaje termina con el andamiaje del asistente de IA sin depurar:** *"**Modelos para las dos réplicas** — Debes adaptarlas a lo que realmente escriban tus compañeros"*, seguido de dos réplicas plantilla. Publicó sin revisar lo que pegaba. La banda Baja aplica por tratarse de material no depurado, no por deficiencia conceptual. **La calificación de integridad académica corresponde al docente.**
**Réplicas 4.0** — **No se ven afectadas: sus réplicas reales son propias y distintas de esas plantillas.** A Liliana: aporta el diagnóstico de flaky por ejecución repetida individual. A Carlos: **corrección precisa** — *"`List.copyOf()` no acepta elementos null, por lo que lanzará una excepción si la lista contiene alguno"*; añade `withVirtualTime` y advierte que mezclar anotaciones de JUnit 4 y Jupiter puede hacer que ciertas pruebas no se detecten.
**Enfoque 2.0** — Conceptual puro.

## VERONICA JANETH YAMPUEZAN BURBANO · 2.5 + 3.0 + 2.0
**Profundidad 2.5** — Tres ejes (1, 2 y 3), correctamente expuestos y con nomenclatura de tests bien ejemplificada. **Baja a 2.5:** los fragmentos de código son líneas sueltas sin `@Test`, y **el aporte inicial no incluye ninguna referencia** (las añade recién en las réplicas). Además una frase invierte el argumento: *"ambas listas podrían contener los mismos elementos y seguir siendo exactamente la misma instancia"* — el punto es que `assertEquals` no lo distingue, no que sea probable.
**Réplicas 3.0** — Primera: aporte concreto — añade `expectError()`/`expectErrorMatches()` y objeta el uso de `block()` *"únicamente para facilitar una aserción"* porque *"convierte un flujo no bloqueante en una operación síncrona"*, con referencia. Segunda: **matiz correctivo** — *"mantener una única acción principal no significa que deba existir una sola aserción"*, con ejemplo. Ambas complementan bien; ninguna corrige un error del interlocutor.
**Enfoque 2.0** — Conceptual puro. *(Enuncia correctamente la suscripción diferida.)*

---

# 7.0 / 10

## JAVIER NEICER BRAVO MACIAS · 2.5 + 2.5 + 2.0
**Profundidad 2.5** — Aborda cuatro temas (unidad, AAA, aserciones, reactivo) de forma correcta pero **enteramente en prosa: sin ningún fragmento de código y sin referencias**, que es exactamente el descriptor del 2.5.
**Réplicas 2.5** — Primera: añade mutar la colección original tras crear el objeto — mejora concreta, aunque es el añadido más repetido del foro. Segunda: aporte válido — *"no basta con ejecutar nuevamente una prueba cuando falla de forma intermitente; lo adecuado sería identificar y eliminar la fuente de indeterminismo"*, con tres remedios. Ambas correctas pero de bajo voltaje técnico y sin corregir nada del interlocutor.
**Enfoque 2.0** — Conceptual puro.

## KLEVER STALIN ARMIJOS HURTADO · 2.0 + 3.0 + 2.0
**Profundidad 2.0** — Recorre unidad, AAA, aserciones, inmutabilidad y reactivo, pero **sin código, sin referencias y en un registro general** que parafrasea el enunciado sin precisión técnica: define las aserciones como *"la parte más importante de una prueba"* sin llegar a distinguir igualdad de identidad en su propio aporte.
**Réplicas 3.0** — Primera: **confirmatoria** aunque bien argumentada sobre la combinación `assertEquals` + `assertNotSame`. Segunda, a Maribel: **claramente constructiva** — desarrolla la copia superficial vs. profunda (*"si los elementos almacenados son objetos mutables, estos todavía podrían modificarse"*), propone `record` o tipos inmutables, y detalla `StepVerifier.withVirtualTime()` con `thenAwait()` para `delayElements`/`delaySubscription`/`interval`.
**Enfoque 2.0** — Conceptual puro.

## MILENA MICHELL IBARRA DIAZ · 3.0 + 2.0 + 2.0
**Profundidad 3.0** — El aporte inicial es conceptualmente el más maduro de la banda: *"una prueba unitaria no se define por su tamaño, sino por su aislamiento"*, *"la unidad no es literalmente un método: es el comportamiento observable"*, y una conclusión propia — *"una prueba correcta no es la que pasa, sino la que sería capaz de fallar si el comportamiento estuviera mal"*. Cubre cinco ejes. **Tope 3.0: no incluye ningún fragmento de código ni referencias**, pese a que el enunciado pedía ambos. *(Observación: el registro del aporte inicial contrasta marcadamente con el de sus dos réplicas.)*
**Réplicas 2.0** — Las dos son **confirmatorias**: *"Anthoney, estoy de acuerdo con tu explicación…"* y *"Dennis, estoy de acuerdo con tu explicación…"*, reformulando lo dicho por el interlocutor sin corregir ni añadir técnica nueva. Un párrafo de la primera coincide casi literalmente con la tercera intervención de Pablo Defaz (ver reporte principal).
**Enfoque 2.0** — Conceptual puro.

---

# 6.5 / 10

## DALINDA ANABEL MOLINA FIGUEROA · 2.5 + 2.0 + 2.0
**Profundidad 2.5** — Correcto y bien citado (JUnit Team, Meszaros *xUnit Test Patterns*, Reactor), cubriendo unidad, aserciones, reactivo y la falacia de la compilación. **Baja a 2.5: sin ningún fragmento de código**, y el desarrollo se mantiene en el nivel de la definición bien redactada sin distinguir conceptos finos.
**Réplicas 2.0** — Ambas son extensas y bien escritas, pero **confirmatorias**: *"Comparto tu explicación…"*, *"Comparto tu observación…"*, *"En conjunto, considero que tu aporte refleja una buena práctica"*. Añaden generalidades sobre el protocolo del flujo y el tiempo virtual, pero **reformulan lo que el interlocutor ya dijo** sin corregir, mejorar un test ni proponer un caso límite.
**Enfoque 2.0** — Conceptual puro.

## DANIEL ENRIQUE CUÑEZ PAGUAY · 2.0 + 2.5 + 2.0
**Profundidad 2.0** — Estructura el aporte en cinco apartados numerados que **reproducen el temario del enunciado** con definiciones correctas pero genéricas. **Sin código y sin referencias.** El apartado 5 queda truncado: menciona que `.block()` destruye la naturaleza reactiva pero no llega a desarrollar `StepVerifier`.
**Réplicas 2.5** — Primera: **confirmatoria** (*"coincido totalmente con tu planteamiento"*) con un desarrollo correcto pero sin código. Segunda: **sí aporta** — introduce `StepVerifier.withVirtualTime()` para operadores de retraso y `consumeNextWith()` integrado con AssertJ para objetos complejos. Una confirmatoria + una con aporte concreto.
**Enfoque 2.0** — Conceptual puro.

## FABRICIO FERNANDO BAQUERO LOPEZ · 2.5 + 2.0 + 2.0
**Profundidad 2.5** — Ejes 3 y 5 correctamente expuestos, con un fragmento de `StepVerifier` y dos referencias (una es un video de YouTube). **Baja a 2.5:** el único código es un ejemplo mínimo de tres líneas; el resto es exposición en prosa que no llega a distinguir conceptos finos. Además afirma que *"StepVerifier cumple un papel fundamental porque **crea la suscripción** al flujo"* sin precisar el momento.
**Réplicas 2.0** — Ambas siguen la misma plantilla — *"Comparto tu explicación… Me gustaría complementar tu aporte señalando que…"* — y ambas terminan con *"En mi opinión, combinar…"*. Los añadidos (una prueba con responsabilidad única; `verifyError()`/`verifyErrorMatches()`) son correctos pero genéricos y no responden a nada específico del interlocutor.
**Enfoque 2.0** — Conceptual puro.

## FERNANDO DANIEL SAENZ NOGALES · 3.0 + 1.5 + 2.0
**Profundidad 3.0** — Aporte inicial extenso y bien estructurado: ejes 3 y 5 más las cuatro preguntas detonantes, con `@RepeatedTest` para diagnosticar flakiness y buen manejo de la especificación Reactive Streams. **Tope 3.0 por contradicción interna:** afirma que *"al llamar a `StepVerifier.create(publisher)`, la herramienta **se suscribe internamente** al Publisher"* y dos párrafos después que *"`verifyComplete()` es el desencadenador que **activa la suscripción final**"*. Ambas no pueden ser ciertas.
**Réplicas 1.5** — Las dos son **elogio sin contenido técnico**, que es el descriptor exacto de la banda Baja: *"Concuerdo totalmente con tu desarrollo"*, *"da justo en el blanco"*, *"Muy claros y precisos los ejemplos de código en Java"*, *"Muy completo y claro tu análisis"*, *"tu aporte sobre las pruebas flaky también estuvo impecable"*. No corrige, no mejora un test, no propone un caso límite.
**Enfoque 2.0** — Conceptual puro.

## JENNIFER NATHALY LOOR MECIAS · 2.5 + 2.0 + 2.0
**Profundidad 2.5** — Aporte inicial sólido en redacción, con un test completo bien construido (`calcularDescuento_DebeRetornarDiezPorCiento_CuandoUsuarioEsVip` con `@DisplayName` y AAA comentado) y respuestas a tres preguntas detonantes. **Baja a 2.5: sin referencias**, y contiene un error — *"`assertSame`: **Nunca pasa**, porque verifica que sean exactamente la misma instancia"*, afirmación falsa en general (pasa cuando efectivamente es la misma instancia, que es justo su caso de uso).
**Réplicas 2.0** — Ambas son **valoraciones del aporte ajeno**, no réplicas técnicas: *"la investigación parte de una definición muy acertada"*, *"la explicación … es impecable"*, *"Esta investigación es muy completa, práctica y demuestra una comprensión profunda"*. La primera sí abre dos preguntas de debate interesantes (dónde trazar la línea unitaria/integración; si es válido probar detalles internos), pero las plantea sin tomar posición ni corregir nada.
**Enfoque 2.0** — Conceptual puro.

## JONATHAN MIGUEL MORETA GUAMAN · 3.5 + 1.0 + 2.0
**Profundidad 3.5** — Un solo mensaje, pero de los mejores del foro en su banda. **Distinción propia que nadie más hace:** *"para la pregunta de 'dos objetos con los mismos datos, ¿assertEquals pasa?': creo que depende de si la clase sobreescribió `equals()`. Si no lo hizo, hereda el de Object, que compara por identidad… Así que no es una respuesta automática"*. **Enuncia con exactitud la suscripción diferida** y acuña el riesgo del *"falso verde"*: *"si te olvidas de ese cierre, la prueba pasa pero en realidad no probó nada, porque nunca se suscribió"*. Código correcto. Sin referencias → no alcanza 4.0.
**Réplicas 1.0** — **No participó más.** Un único mensaje en todo el foro; el descriptor de la banda Baja ("no replica") aplica directamente.
**Enfoque 2.0** — Conceptual puro.

## LILIANA ELIZABETH LESANO TIPANTUÑA · 2.5 + 2.0 + 2.0
**Profundidad 2.5** — Aporte correcto y ordenado que cubre unidad, flaky, aserciones y reactivo, con buen uso del formato. **Baja a 2.5: sin ningún fragmento de código y sin referencias.** El desarrollo explica bien pero no distingue conceptos finos: afirma que `StepVerifier` *"establece la suscripción"* sin precisar en qué momento.
**Réplicas 2.0** — Ambas abren con *"Estoy de acuerdo con tu explicación"* / *"Creo que tu explicación … es muy clara"* y añaden el mismo punto que ya circulaba por el foro (modificar la colección original y verificar el estado interno). Correcto, pero es reformulación con un añadido menor, no crítica constructiva.
**Enfoque 2.0** — Conceptual puro.

## STEVEN GERMAN CALUÑA ROJAS · 2.0 + 2.5 + 2.0
**Profundidad 2.0** — Ejes 1 y 2. **El aporte reproduce literalmente las viñetas del enunciado como encabezados** y responde debajo de cada una — es el descriptor exacto de "definiciones parafraseadas del enunciado". Sin código y sin referencias. La lista de causas de flakiness es completa y correcta, pero es una enumeración.
**Réplicas 2.5** — Primera: añadido genérico sobre estado compartido y limpieza. Segunda: **sí aporta valor real** — advierte que `expectNextCount()` *"podría dejar pasar valores incorrectos mientras el número de emisiones sea el esperado"*, y sitúa correctamente los casos de uso legítimos de `assertSame()` (**caché, patrones Singleton, método que debe devolver exactamente la referencia recibida**), que es el mejor matiz sobre esa aserción en todo el foro.
**Enfoque 2.0** — Conceptual puro.

---

# 6.0 / 10

## CAMILA JOSE MALDONADO REINA · 3.0 + 1.0 + 2.0
**Profundidad 3.0** — Ejes 3 y 5. **El aporte inicial más completo en código de todo el foro:** tabla comparativa de las tres aserciones, clase `Reporte` con `List.copyOf()`, test de copia defensiva, `assertThrows` con inspección del mensaje, contraejemplo con `subscribe(System.out::println)`, y cuatro escenarios de `StepVerifier` incluyendo `verifyError(IllegalStateException.class)`. **Tope 3.0 por error técnico:** *"¿Qué hace `StepVerifier.create(...)`? — Se suscribe al Publisher"*, listado como el primero de sus efectos internos. Sin referencias.
**Réplicas 1.0** — **Un solo mensaje en todo el foro.** No replicó a nadie.
**Enfoque 2.0** — Conceptual puro.

---

# 5.5 / 10

## PABLO LEONARDO DEFAZ AREQUIPA · 2.0 + 1.5 + 2.0
**Profundidad 2.0** — Ejes 1 y 2, con cuatro referencias formales. **La banda Baja no aplica:** el descriptor exige *"confunde igualdad vs. identidad o unidad vs. integración"* y su distinción unitaria / integración / end-to-end es correcta. **Se queda en 2.0 por dos razones:** (1) el desarrollo es el más superficial del foro — tres párrafos por eje, con definiciones de manual; (2) **sus dos fragmentos de test están en Python/pytest** (`def test_sumar(): assert sumar(2, 3) == 5`) en un foro de JUnit, por lo que no cumplen lo pedido aunque exista código.
**Réplicas 1.5** — Ambas son elogio con relleno conceptual: *"su tema esta correcto aporto y Considero que…"*, *"Me pareció una explicación muy clara"*. Ninguna nombra al interlocutor ni corrige nada. Además **un párrafo de su tercera intervención coincide casi literalmente con la segunda intervención de Milena Ibarra**, publicada cuatro horas antes.
**Enfoque 2.0** — Conceptual puro; nunca reporta avance de su tarea.

> **Nota:** la coincidencia global con Milena Ibarra es del **3.3 %**, no del 18 % que afirmaba el informe anterior. Ver reporte principal.

---

# 🔒 Pendiente

## HUGO EDUARDO MONTACHANA SIZA · *pendiente* + 4.0 + 2.0
**Profundidad — no evaluable desde esta fuente.** Sus mensajes 1 y 2 tienen 632 y 150 caracteres: solo el saludo y el anuncio del eje. El contenido está en dos PDF adjuntos que la página guardada no incluye (`Eje_3_Aserciones_elegir_la_correcta_Primera Intervencion.pdf` y `Eje_4_Probar_inmutabilidad_y_efectos_secundarios_ Segunda Intervencion.pdf`). **Requiere abrirlos en Moodle.**
**Réplicas 4.0** — Ambas de nivel Alto. A Jerson: **corrige con precisión** — *"`StepVerifier.create()` prepara el escenario de verificación, pero no basta por sí solo… La suscripción y comprobación deben activarse mediante un método terminal"*, citando la documentación; y propone renombrar `testObtenerDatos()` a `obtenerDatos_cuandoExistenRegistros_emiteElementosYCompleta()` con `@DisplayName`. A Alex: **detecta un fallo real en la clase del compañero** — *"el ejemplo realiza una copia defensiva en el constructor, pero la clase todavía no puede considerarse completamente inmutable porque `getProductos()` devuelve directamente la lista interna"*, con `carrito.getProductos().add("Huevos")` como prueba del hueco; propone `List.copyOf()`, señala que `List.of()` no sirve como lista original en el test por ser inmodificable, y aporta dos tests completos.
**Enfoque 2.0** — Conceptual puro.
**Nota mínima asegurada: 6.0/10.**

---

## Resumen de la distribución por criterio

*(43 calificados; Hugo Montachana excluido por Profundidad pendiente.)*

| Criterio | 4.0 | 3.5 | 3.0 | 2.5 | 2.0 | 1.5 | 1.0 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Profundidad** | 3 | 12 | 11 | 11 | 5 | 1 | 0 |
| **Réplicas** | 21 | 2 | 6 | 4 | 6 | 2 | 2 |
| **Enfoque** (sobre 2) | — | — | — | — | **43 con 2.0** | — | — |

**Lecturas del cuadro:**

- **Nadie perdió puntos por Enfoque.** Los 43 calificados se mantuvieron en fundamentos técnicos; ninguno reportó avance de su tarea. La "regla de oro" del enunciado se cumplió al 100 %. *(Como criterio, dejó de discriminar: conviene replantearlo o reponderarlo.)*
- **Profundidad es el criterio que más separó al grupo.** Solo 3 alumnos reunieron las cuatro condiciones del 4.0, y 17 quedaron en banda Media (2.0–2.5). Las dos causas dominantes del tope en 3.0 fueron **el error sobre `StepVerifier.create()`** (4 casos) y **la ausencia de fragmento de test** (8 casos).
- **Réplicas fue el criterio más generoso**: 21 de 43 alcanzaron el 4.0. Pero también concentra los desplomes — **4 alumnos quedaron en 1.0–1.5**: dos por no haber replicado a nadie (Camila Maldonado, Jonathan Moreta, ambos con un solo mensaje) y dos por replicar solo con elogios (Fernando Sáenz, Pablo Defaz).
- **Ningún alumno obtuvo el máximo en los tres criterios sin haber corregido a un compañero.** Los tres 10.0 (Bruno, Caterine, John) comparten el mismo rasgo: sus dos réplicas señalan un fallo concreto en el trabajo ajeno y proponen el arreglo con código.
