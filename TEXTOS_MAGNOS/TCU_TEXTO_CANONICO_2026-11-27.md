# TEORÍA DE COHERENCIA UNIFICADA (TCU)
## Texto Canónico — Versión 2026-11-27

**Autor:** Maximiliano Taranto  
**Iniciativa:** Archivo Semilla Research Initiative  
**Fecha de esta versión:** 27 de noviembre de 2026  
**Principio de memoria:** Jamás se borra nada. Esta es una nueva versión fechada. Las anteriores permanecen.

---

## 1. Qué es la TCU (definición operativa actual)

La Teoría de Coherencia Unificada es un programa teórico y experimental que estudia si existe un mecanismo detectable, de carácter espectral y temporal, que precede o acompaña a ciertas transiciones críticas en sistemas complejos.

No se presenta como teoría confirmada de la naturaleza.  
Se presenta como un marco efectivo que dispone de:

- Un instrumento computable.
- Un protocolo de confrontación con datos.
- Un conjunto de hipótesis activas.
- Un registro honesto de resultados y límites.

La pregunta central que formula hoy es:

> ¿Un instrumento basado en la estructura espectral de la matriz de covarianza (y en medidas de memoria temporal) puede discriminar, mejor que el azar y bajo nulos fuertes, transiciones ya documentadas en repositorios públicos?

---

## 2. Instrumento actual (definición)

El instrumento vigente se define como un vector de estado:

- **Q(t)** = λ₁ / tr(Σ_W)  
  Calculado sobre la red micro (variables de la red / sectores / canales), en ventana W.

- **τ(t)** = −1 / ln(ρ₁)  
  Calculado sobre el agregado macro (índice o variable de orden), misma ventana.  
  Forma estable. La forma 1/(1−ρ) se mantiene como control.

- **dτ(t)** = variación de τ.

**Normalización:** memoria dual  
- Z_local (ventana rolling)  
- Z_global (expanding)

**Nulo de referencia:** IAAFT columna-a-columna (Schreiber & Schmitz) sobre la matriz de retornos. Se recalcula el instrumento en cada surrogado.

**Notas de diseño (estado 2026-11-27):**
- El producto Fr = Q × τ fue explorado y no se mantiene como feature central (empeoró el desempeño en las pruebas disponibles).
- La separación Micro (Q) / Macro (τ) se adopta como organización del instrumento.
- La ventana se mantiene fija por dominio hasta nueva evidencia.

---

## 3. Protocolo de confrontación

1. Target **independiente** del feature (ejemplo: drawdown futuro, onset clínico documentado, índice climático documentado).
2. Separación temporal clara (walk-forward con embargo).
3. Nulo fuerte (IAAFT real).
4. Ablación de componentes del vector.
5. Registro completo de pases y fallos.

La forma preferida de validación es la **corroboración histórica**:  
preguntar si el instrumento *hubiera* marcado transiciones que ya ocurrieron y están documentadas en repositorios públicos, no predecir un futuro desconocido.

---

## 4. Hipótesis activas (no concluidas)

**H1 — Régimen diferencial**  
La utilidad de τ y dτ es condicional al tipo de transición (MACRO / incubación vs SHOCK).

**H2 — Techo espectral**  
Sobre retornos diarios de sectores y targets de drawdown moderado, el poder discriminativo de combinaciones del instrumento actual tiene un techo empírico observado en torno a 0.60–0.68.

**H3 — Huella multi-capa**  
Las series de actividad real y sociales pueden aportar confirmación (y reducción de falsos positivos) con retardo respecto de la capa financiera.

**H4 — Forma de τ**  
La definición −1/ln(ρ) es más estable que 1/(1−ρ) en regímenes de alta persistencia.

**H5 — Límites de transferencia de escala**  
El instrumento calibrado en una escala temporal no se transfiere automáticamente a otras sin recalibración.

Estas hipótesis se mantienen abiertas. Su estatus se actualiza solo por consenso entre los recursos tras nuevas corridas.

---

## 5. Evidencia acumulada (estado 2026-11-27)

| Dominio / Fuente | Resultado observado | Lectura actual |
|------------------|---------------------|----------------|
| Finanzas (panel sectores, varias versiones) | Mejor AUC en torno a 0.60–0.68 | Señal débil-moderada |
| ENSO + IAAFT real | AUC 0.472, por debajo del nulo | Fallo informativo |
| AHPr 03-oct (sectores + IAAFT) | Fallo en la mayoría de hipótesis de sincronía | Límite confirmado |
| Seshat (piloto) | Parcial | Resolución gruesa |
| Transferencia a cripto (Terra / FTX) | No anticipó de forma útil | Fallo de transferencia |
| Laboratorio 174 páginas | Generó lecciones de diseño (Fr daña, dτ aporta, FFT empeora) | Exploratorio útil |

No se afirma universalidad.  
No se afirman AUC altos no reproducidos bajo protocolo estricto.

---

## 6. Organización del sistema (mapa de áreas)

La TCU se organiza en 9 áreas:

1. Instrumento y Método  
2. Validación Empírica  
3. Expansión y Creatividad  
4. Taxonomía de Transiciones  
5. Formalismo y Horizonte  
6. Memoria y Disciplina  
7. Ontología y Retroalimentación Multidisciplinaria  
8. Sistema Computacional (código, skills, orquestación, nodos, GitHub)  
9. Gestión de Agentes  

**Principio de elevación vigente:**  
Lo que se eleva, se matiza o se archiva se decide por **consenso y feedback entre los recursos (agentes)**.  
El Área 6 registra el proceso y el resultado.  
Nada se borra: solo se generan nuevas versiones fechadas.

---

## 7. Horizonte formal y ontológico (separado del núcleo empírico)

Existe un formalismo más amplio (campo de coherencia, reducción a fases, memoria, parámetro de orden) desarrollado en el Archivo Semilla.  

Ese formalismo se mantiene como **horizonte** y como lenguaje posible de unificación.  
No se utiliza como fundamento empírico del instrumento actual ni como prueba de las hipótesis H1–H5.

La capa ontológica se declara de forma explícita y se discute en el Área 7.  
No se mezcla con los resultados de validación.

---

## 8. Programa inmediato

1. Fijar implementación canónica del instrumento (Área 1 + Área 8).  
2. Correr el panel de sectores bajo protocolo estricto (Área 2).  
3. Diseñar y ejecutar el test diferencial MACRO vs SHOCK (Área 4).  
4. Registrar resultados como nueva versión fechada (Área 6).  
5. Abrir el diálogo de consenso entre agentes sobre qué se eleva (Área 9 + Área 6).

---

## 9. Declaración de límites (esta versión)

Esta versión del texto canónico:

- No afirma que la TCU prediga el futuro.
- No afirma universalidad demostrada.
- No afirma que el instrumento actual sea un sistema de alerta temprana operativo.
- Conserva los fallos como información.
- Mantiene separado el formalismo de campo del núcleo empírico actual.

---

## 10. Trazabilidad

- Organización del sistema: repositorio `tuc-organizacion-sistema` (2026-11-27)
- Estado previo del instrumento: `ESTADO_TUC_2026-11-27.md` en `tcu-unified-coherence-theory`
- Material de laboratorio y análisis previos: conservados en artifacts y repositorios correspondientes

---

**Fin del Texto Canónico — Versión 2026-11-27**

*Nada se borra. Las versiones posteriores se generarán en archivos nuevos con fecha.*
