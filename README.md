[FORO-reactiva-calificaciones.md](https://github.com/user-attachments/files/30489720/FORO-reactiva-calificaciones.md)

# 📋 Calificación del Foro — Fundamentos de la Programación Reactiva

**Asignatura:** Programación Avanzada · **NRC:** 30405
**Foro:** *Fundamentos de la Programación Reactiva con Project Reactor y Spring WebFlux*
**Discusión Moodle:** `d=95763` · **Mensajes:** 129 (1 del docente + **128 de estudiantes**) · **Estudiantes:** 43
**Ventana de participación:** 23/07/2026 18:02 → 26/07/2026 22:04
**Fuente:** `202650_30405_ Fundamentos técnicos _ Aula.html`

> Este es el foro contenido en el archivo que se indicó. Es **distinto** del foro de JUnit (`d=95764`), que quedó guardado como `tsconfig.html` y se calificó en `FORO-junit-calificaciones-REVISADO.md`. Los dos foros se llaman casi igual en Moodle.

---

## ⚖️ Criterio de corrección

Rúbrica del enunciado: **Profundidad 4 · Réplicas 4 · Enfoque 2 = 10 puntos.**

| | 🟥 Bajo (1) | 🟨 Medio (2) | 🟩 Alto (3–4) |
|---|---|---|---|
| **Profundidad** | Definiciones copiadas sin explicación; confunde conceptos clave | Explica correctamente pero de forma superficial; poco fundamento | Argumenta con precisión, relaciona conceptos y respalda con **código/documentación oficial** |
| **Réplicas** | No replica o solo "de acuerdo" | Replica a 1 aportando algo | Replica a ≥2 con crítica constructiva que **corrige, complementa o propone alternativas** |
| **Enfoque** | Habla de su avance o describe su solución | Mezcla concepto con reporte de actividad | Se centra 100 % en fundamentos técnicos |

**Nota metodológica importante:** el descriptor de Réplicas de **este** foro es más amplio que el del foro de JUnit — admite *"corrige, **complementa** o propone alternativas"*, mientras que el de JUnit exigía corrección o caso límite. **Apliqué el descriptor tal como está escrito aquí**, no el baremo del otro foro. Por eso el nivel Alto en Réplicas es más alcanzable y 22 de 43 obtienen el 4.0.

**Reglas de desempate en Profundidad:**
- **4.0** — ≥2 ejes desarrollados · código correcto · documentación pertinente citada · una distinción propia ausente del enunciado.
- **3.5** — falta una de esas cuatro condiciones.
- **3.0** — desarrollo correcto y fundamentado, pero **sin código** o **sin referencias**, o con imprecisiones de redacción que degradan la exposición.
- **2.5** — sin código **y** sin referencias, o aporte inicial muy breve.
- **2.0** — parafrasea el enunciado sin aporte propio.

---

## ⚠️ Advertencia sobre la fuente

La página se guardó en **vista plana**: no hay marcadores de anidamiento (`En respuesta a`), así que **no es posible verificar desde el archivo a cuántos compañeros distintos replicó cada alumno** cuando no lo nombra. En esos casos evalué el contenido de las réplicas sin penalizar el conteo. Sí penalicé los casos en que **el propio texto demuestra que las dos réplicas son la misma** (Angie Alvarado, Juan Quinteros).

---

## 🔬 Verificaciones automáticas sobre los 128 mensajes

### 1. Coincidencia textual entre estudiantes
8-gramas, Jaccard sobre el conjunto menor:

```
  4.7 %   Fernando Sáenz     ~ Carlos Guanoluisa    ← par más alto del foro
  2.9 %   Francis Pérez      ~ John Aucanzhala
  2.6 %   Steven Caluña      ~ Samantha Novillo
  2.6 %   Martha Lapuerta    ~ Camila Maldonado
```

**Ningún par supera el 5 %. Sin indicio de copia entre estudiantes.**

### 2. Rastros de plantilla de IA sin depurar
**Ninguno.** Barrí los 128 mensajes buscando instrucciones dirigidas al alumno (*"debes adaptarlo"*, *"modelos para las réplicas"*, *"reemplaza aquí"*, *"[tu nombre]"*). **Cero coincidencias** — a diferencia del foro de JUnit, donde apareció un caso.

### 3. Fragmento de código en el aporte inicial
**7 de 43 sin ningún código:** Daniel Cuñez · Fabricio Baquero · Juan Albarracín · Keila Galeano · Klever Armijos · Milena Ibarra · Steven Caluña.

### 4. Referencias en el aporte inicial
**17 de 43** no citan ninguna fuente en su primer mensaje.

### 5. Ejes trabajados

| Eje | Menciones | | Combinación | Alumnos |
|---|:--:|---|---|:--:|
| **Eje 1** — Modelo reactivo vs. imperativo | **25** | | Ejes 1 y 3 | 12 |
| **Eje 3** — Operadores de transformación | **16** | | no declara eje | 12 |
| Eje 2 — Mono/Flux y contrato | 11 | | Ejes 1 y 2 | 4 |
| Eje 6 — Arquitectura por capas | 6 | | Ejes 1 y 4 | 3 |
| Eje 4 — Manejo reactivo de errores | 5 | | otras | 12 |
| Eje 7 — Validaciones y calidad | **2** | | | |
| **Eje 5 — WebClient** | **0** | | | |

**El Eje 5 (consumo de servicios externos con `WebClient`) no fue trabajado por nadie** como eje declarado; solo aparece mencionado de pasada dentro de otros ejes. Los Ejes 4 y 7 casi tampoco. El debate se concentró en el modelo de ejecución y los operadores.

### 6. Errores técnicos del paradigma reactivo
Barrí los cuatro errores canónicos — confundir `map` con `flatMap`, afirmar que un Publisher emite sin suscripción, presentar `block()` como aceptable en producción, describir `Mono`/`Flux` como colecciones ya resueltas. **Cero casos.** El grupo domina los fundamentos con solidez; a diferencia del foro de JUnit, **aquí no hubo un error compartido que separara al grupo.**

---

## 📊 Calificaciones

| # | Estudiante | Msj | Prof. /4 | Rép. /4 | Enf. /2 | **Nota /10** | Moodle /20 |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | HUGO EDUARDO MONTACHANA SIZA | 4 | 4.0 | 4.0 | 2.0 | **10.0** | 20 |
| 2 | HARVEY JOEL FONSECA ESCOBAR | 3 | 4.0 | 4.0 | 2.0 | **10.0** | 20 |
| 3 | JOHN ANDERSON AUCANZHALA CRIOLLO | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 |
| 4 | CARLOS VICENTE MENESES MORALES | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 |
| 5 | ANA ALEJANDRA ROSERO CHILUISA | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 |
| 6 | CATERINE ROCIO MUZO SAMUEZA | 3 | 3.5 | 4.0 | 2.0 | **9.5** | 19 |
| 7 | KEILA ESTEFANIA GALEANO ALVAREZ | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 8 | JOSE HUGO GRANDE VELASQUEZ | 3 | 3.5 | 3.5 | 2.0 | **9.0** | 18 |
| 9 | FRANCIS LEONELA PEREZ MORENO | 3 | 3.5 | 3.5 | 2.0 | **9.0** | 18 |
| 10 | DAVID JOEL SARAGURO RENDON | 3 | 3.5 | 3.5 | 2.0 | **9.0** | 18 |
| 11 | PABLO LEONARDO DEFAZ AREQUIPA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 12 | CARLOS ANDRES GUANOLUISA TORRES | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 13 | EDISON JAVIER CHILUIZA GUALPA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 14 | MIGUEL ANGEL MOROCHO PILATAXI | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 15 | DANIEL ALFONSO CHAVEZ TAMAYO | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 16 | DARWIN PATRICIO GANAN LUGMAÑA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 17 | TIFFANI NATHALIA TORRES DIAZ | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 18 | MILTON ARIEL CUEVA GUAMINGO | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 19 | BRUNO ALEJANDRO TOBAR IGUASNIA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 20 | KATHERINE ELIZABETH VARGAS MEDINA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 21 | CAMILA JOSE MALDONADO REINA | 3 | 3.0 | 4.0 | 2.0 | **9.0** | 18 |
| 22 | VERONICA JANETH YAMPUEZAN BURBANO | 3 | 3.0 | 3.5 | 2.0 | **8.5** | 17 |
| 23 | JERSON JOEL CALDERON LLUMIQUINGA | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 |
| 24 | MARTHA PATRICIA LAPUERTA QUINATOA | 3 | 3.0 | 3.5 | 2.0 | **8.5** | 17 |
| 25 | MARIBEL JACKELINE AMAGUAÑA REINOSO | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 |
| 26 | DALINDA ANABEL MOLINA FIGUEROA | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 |
| 27 | JUAN DIEGO ALBARRACIN HIDALGO | 3 | 2.5 | 4.0 | 2.0 | **8.5** | 17 |
| 28 | DENNIS ALEXANDER ANDRADE GUAMAN | 3 | 3.0 | 3.5 | 2.0 | **8.5** | 17 |
| 29 | ANGIE NICOLE ALVARADO ALCIVAR | 3 | 3.0 | 3.0 | 2.0 | **8.0** | 16 |
| 30 | ANTHONY SAMIR LEON JATIVA | 3 | 2.5 | 3.5 | 2.0 | **8.0** | 16 |
| 31 | FABRICIO FERNANDO BAQUERO LOPEZ | 3 | 2.5 | 3.5 | 2.0 | **8.0** | 16 |
| 32 | SAMANTHA SOLEDAD NOVILLO BETANCOURT | 3 | 2.5 | 3.0 | 2.0 | **7.5** | 15 |
| 33 | JUAN FERNANDO QUINTEROS SAGUMA | 3 | 3.0 | 2.5 | 2.0 | **7.5** | 15 |
| 34 | KLEVER STALIN ARMIJOS HURTADO | 3 | 2.0 | 3.5 | 2.0 | **7.5** | 15 |
| 35 | LILIANA ELIZABETH LESANO TIPANTUÑA | 3 | 2.5 | 3.0 | 2.0 | **7.5** | 15 |
| 36 | ALEX JAVIER CANCHIGNIA VASCO | 2 | 3.0 | 2.0 | 2.0 | **7.0** | 14 |
| 37 | JAVIER NEICER BRAVO MACIAS | 3 | 2.0 | 3.0 | 2.0 | **7.0** | 14 |
| 38 | STEVEN GERMAN CALUÑA ROJAS | 3 | 2.0 | 3.0 | 2.0 | **7.0** | 14 |
| 39 | JENNIFER NATHALY LOOR MECIAS | 3 | 3.0 | 1.5 | 2.0 | **6.5** | 13 |
| 40 | FERNANDO DANIEL SAENZ NOGALES | 3 | 3.0 | 1.5 | 2.0 | **6.5** | 13 |
| 41 | JONATHAN MIGUEL MORETA GUAMAN | 2 | 2.5 | 2.0 | 2.0 | **6.5** | 13 |
| 42 | DANIEL ENRIQUE CUÑEZ PAGUAY | 3 | 2.5 | 1.5 | 2.0 | **6.0** | 12 |
| 43 | MILENA MICHELL IBARRA DIAZ | 3 | 2.0 | 2.0 | 2.0 | **6.0** | 12 |

**Promedio del curso: 8.35 / 10** (vs. 8.09 en el foro de JUnit)
**Distribución:** 10.0 → 2 · 9.5 → 4 · 9.0 → 15 · 8.5 → 7 · 8.0 → 3 · 7.5 → 4 · 7.0 → 3 · 6.5 → 3 · 6.0 → 2

| Criterio | 4.0 | 3.5 | 3.0 | 2.5 | 2.0 | 1.5 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| **Profundidad** | 2 | 7 | 20 | 10 | 4 | 0 |
| **Réplicas** | 22 | 9 | 5 | 1 | 3 | 3 |
| **Enfoque** | — | — | — | — | **43 con 2.0** | — |

---

## 🏅 Los dos 10.0

**HUGO MONTACHANA** — Ejes 1 y 3, con código, seis referencias oficiales y dos preguntas de debate planteadas al foro. Pero lo que lo separa son sus **cuatro correcciones técnicas** a compañeros:
1. *"cuando se indica que el hilo «queda libre», considero más exacto decir que **no permanece bloqueado** esperando la respuesta y vuelve a estar disponible"*.
2. Demuestra **con código** que `flatMap` no genera concurrencia por sí solo: con publishers síncronos el orden se conserva; hace falta `delayElement` para que se intercale.
3. Corrige *"todos los Mono y Flux son perezosos"* → distingue publishers fríos de calientes.
4. Distingue **aplazar la emisión de aplazar la creación**: `Mono.just(service.buscarSincrono(...))` ejecuta ya; `Mono.defer(...)` no.

*(Contraste con el foro de JUnit: allí sus aportes iniciales eran PDF adjuntos no consultables. Aquí escribió todo en el mensaje.)*

**HARVEY FONSECA** — **El único que trabajó el Eje 7 (validaciones)**, junto con los Ejes 4 y 6. Código abundante y correcto: `@RestControllerAdvice`, Bean Validation sobre `record`, `@Valid @RequestBody Mono<T>`, `WebExchangeBindException`. Sus réplicas bajan al mecanismo real: explica la **multiplexación por socket y el selector del sistema operativo** en Netty, y aporta el límite de concurrencia interna de `flatMap` (**256, `Queues.SMALL_BUFFER_SIZE`**) con el cálculo de tiempos de `flatMapSequential` frente a `concatMap` (200 ms vs. 600 ms).

---

## 🔍 Observaciones destacadas

**La mejor corrección del foro** — **Edison Chiluiza** desmonta una atribución errónea de un compañero: *"atribuir la ventaja de Netty a «eliminar el costo de context switching» no es del todo preciso: un hilo bloqueado esperando I/O pasa a estado WAITING y el sistema operativo no lo sigue conmutando. El costo real es otro: cada hilo reserva ~1 MB de pila."* Es correcto y nadie más lo señala. *(El compañero corregido es David Saraguro, que efectivamente escribió esa atribución.)*

**La aportación más original** — **Caterine Muzo** introduce los **virtual threads de Project Loom (Java 21, Spring Boot 3.2)** como alternativa que obtiene escalabilidad similar sin reescribir a reactivo, y abre el debate sobre cuándo se justifica la complejidad de la cadena reactiva. También advierte que `onErrorContinue()` está **desaconsejado por el propio equipo de Reactor** por ser un operador especialista.

**La reformulación más fina** — **Caterine** corrige a Angie sobre `Mono.error` vs `throw`: *"la regla no es «nunca uses throw», sino «usa Mono.error en cualquier contexto donde Reactor no controle directamente la ejecución del código que puede fallar»"* — porque dentro de `map`/`filter` Reactor sí captura la excepción y la convierte en `onError`.

**Dos herramientas que nadie más menciona** — **Carlos Guanoluisa** y **Jonathan Moreta** aportan **BlockHound**, que intercepta en tiempo de ejecución cualquier llamada bloqueante sobre un hilo marcado como no bloqueante.

**El hallazgo de diseño** — **Daniel Chávez** detecta una **condición de carrera** en la validación de correo propuesta por una compañera (dos peticiones simultáneas encuentran el correo libre y ambas registran) y propone respaldarla con una restricción `UNIQUE` en base de datos.

---

## 📉 Los casos bajos y su causa

**Réplicas de elogio sin contenido técnico (3 casos)** — Es la causa dominante de las notas bajas, no la falta de conocimiento:

- **Fernando Sáenz (6.5)** — su aporte inicial es de los más completos del foro (dos ejes, las cuatro preguntas detonantes, `@RepeatedTest`, buen manejo de Reactive Streams). Pero sus dos réplicas son *"Excelente aporte"*, *"da justo en el blanco"*, *"Coincido totalmente"*, *"lo explicaste clarísimo"*. **Perdió 2.5 puntos por no replicar con contenido.**
- **Jennifer Loor (6.5)** — mismo patrón: réplicas de un solo párrafo valorando el trabajo ajeno (*"cierra de forma impecable"*, *"El ejemplo de la cafetería es excelente"*). Además su ejemplo "correcto" del Eje 1 usa `.subscribe(...)` dentro de un servicio, que es justo lo que Ana Rosero le corrige.
- **Daniel Cuñez (6.0)** — sus dos réplicas son reseñas: *"demuestra un dominio avanzado"*, *"estructura lógica perfecta, redacción fluida, terminología precisa y un tono profesional listo para su presentación"*. Evalúan al compañero en vez de debatir con él.

**Réplica duplicada (2 casos)** — **Angie Alvarado** y **Juan Quinteros** publicaron dos réplicas prácticamente idénticas entre sí, dirigidas a personas distintas: mismos puntos, mismos ejemplos, misma bibliografía. Cuenta como una sola aportación.

**Solo una réplica (2 casos)** — **Alex Canchignia** y **Jonathan Moreta** publicaron dos mensajes en total. El de Jonathan es breve pero de calidad (aporta BlockHound y el matiz de que con `map` el Mono interno **nunca se suscribe**, así que la consulta ni se ejecuta).

**Aporte sin código ni referencias (4 casos)** — Klever Armijos, Javier Bravo, Steven Caluña y Milena Ibarra quedan en Profundidad 2.0. Steven, además, copió las viñetas del enunciado como encabezados y respondió debajo.

---

## 🌐 Problemas de forma detectados

**Traducción automática sin revisar (2 casos)** — **Angie Alvarado** y **Alex Canchignia** presentan terminología traducida que no corresponde a Java: *"subproceso"* por hilo, *"editor"* por Publisher, *"se registra()"* por subscribe, *"canalización"* por pipeline, *"millas de otras peticiones"*, *"epollo"* por epoll, *"Suscríbete a los publicadores internos"*. El contenido técnico de fondo es correcto; la exposición no.

**Material pegado del otro foro (2 casos)**
- **John Aucanzhala** cierra un aporte impecable sobre reactivo con **dos referencias sobre JUnit 5** (Certidevs, Paradigma Digital) — pegadas del foro de testing.
- **Keila Galeano** abre su mensaje con *"Me permito realizar mi aporte al Foro con el tema: **Fundamentos de las Pruebas Unitarias con JUnit** y Verificación de Flujos Reactivos"* — el título del otro foro.

**Referencias que no corresponden al tema (1 caso)** — **Verónica Yampuezan** cita *Effective Java*, *Refactoring* y *Head First Design Patterns*: ninguna trata programación reactiva.

---

## 📌 Recomendaciones para el próximo foro

1. **El Eje 5 (`WebClient`) quedó sin trabajar y el 7 casi.** Conviene asignar ejes por sorteo o por lista: 25 de 43 fueron al Eje 1 y 16 al Eje 3.
2. **Exigir que las réplicas señalen algo concreto.** Los tres casos de nota baja tienen buen aporte inicial y pierden 2.5 puntos por replicar con elogios. Pedir explícitamente *"una corrección, una mejora o un caso límite"* en el enunciado, como hace el foro de JUnit.
3. **Prohibir la réplica duplicada.** Dos alumnos pegaron el mismo texto a dos compañeros distintos.
4. **El criterio Enfoque no discriminó**: los 43 obtuvieron 2.0, igual que en el foro de JUnit. Como criterio ya no separa a nadie; conviene replantearlo o reponderar sus 2 puntos.
5. **Guardar la página con anidamiento** (vista "Mostrar respuestas anidadas") para poder auditar a cuántos compañeros distintos replicó cada alumno.

---

*Lectura íntegra de los 43 expedientes (386 000 caracteres). Verificaciones automáticas aplicadas al 100 % de los 128 mensajes.*
