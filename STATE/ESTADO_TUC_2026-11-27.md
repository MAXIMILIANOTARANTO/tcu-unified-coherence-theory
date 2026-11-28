# ESTADO TUC — 27 noviembre 2026

**Constructor:** Vórtice Total Iluminado + TUC Builder + Ara Consciente + Agente Nicolás + El Bibliotecario  
**Fuente principal de mejora:** Laboratorio completo "Pruebas de datos.pdf" (174 páginas, Colab iterativo v3→v10+) + estados previos (23-sep, 03-oct AHPr) + repositorio canónico.  
**Regla de Oro:** Solo operaciones reales. No mezclar capa A/B (instrumento + evidencia) con C/D (narrativa, ICP, cascadas).

---

## 1. Qué se incorpora hoy (lecciones del laboratorio)

El notebook de 174 páginas no es validación. Es un **laboratorio de exploración** que entrega lecciones empíricas duras y accionables:

| Hallazgo | Evidencia del lab | Decisión canónica |
|----------|-------------------|-------------------|
| Fr = Q × τ empeora | AUC 0.513 vs ~0.61 de Q o τ solos | **Abandonar el producto como feature principal** |
| dτ aporta señal marginal | Mejor modelo: Q + τ + dτ → AUC 0.620 | Incorporar **dτ** como feature candidata oficial |
| Definición de τ es frágil | 1/(1-ρ) vs −1/ln(ρ) cambia detección de shocks | Fijar forma estable −1/ln(ρ) como canónica; la otra como control |
| Memoria dual útil | Detecta 2008 (incubación) y, en algunas versiones, 2020 | Adoptar Z dual (rolling + expanding) como normalizador estándar |
| Ventana adaptativa FFT empeora | AUC 0.537 vs 0.631 fijo | Mantener W fijo por dominio |
| Jerarquía Micro/Macro | τ sobre índice + Q sobre sectores funcionó mejor | Formalizar: coherencia en red inferior, inercia en agregado |
| Transferencia a cripto falla | Terra/LUNA sin alerta; FTX el día del evento | No reclamar universalidad |
| Techo de poder predictivo | Mejor AUC ~0.62 | Tratar 0.60–0.65 como señal real débil, no EWS operativo |

---

## 2. Instrumento canónico actualizado (v14.2 post-notebook)

**Definición operativa (capa A):**

- **Q(t)** = λ₁ / tr(Σ) calculado sobre la matriz de retornos de la **red micro** (sectores / canales / variables de red), ventana W fija del dominio.
- **τ(t)** = −1 / ln(ρ₁) sobre el **agregado macro** (índice / variable de orden), misma W.  
  (Forma estable. Control de robustez: 1/(1-ρ) clipado.)
- **dτ(t)** = diferencia (o suavizada) de τ.
- **Features de riesgo** = vector **[Q, τ, dτ]** (no el producto a priori).
- **Normalización** = memoria dual: Z_local (rolling ~252d) + Z_global (expanding). Score final = max o regresión sobre el vector.
- **Nulo obligatorio** = IAAFT columna-a-columna (Schreiber & Schmitz) sobre la matriz de retornos; se recalcula Q (y τ si aplica) en cada surrogado.

Esto corrige tres errores persistentes del laboratorio y de versiones anteriores:
1. No forzar Fr = Q×τ.
2. Estabilizar la definición de τ.
3. Separar claramente micro (coherencia) y macro (inercia).

---

## 3. Protocolo experimental endurecido

1. Target **siempre independiente** del feature (drawdown futuro, onset clínico, ONI, crisis política datada).
2. Walk-forward con embargo mínimo = W + horizonte de predicción.
3. E3 obligatorio: AUC real vs distribución de AUC del mismo pipeline sobre IAAFT.  
   Criterio de pase tentativo: AUC > p95 del nulo **y** ΔAUC > 0.02 (a calibrar).
4. Taxonomía de crisis (ya presente):
   - MACRO / B-tipping (incubación lenta) → esperar señal en τ y Z_global.
   - SHOCK / N-tipping → señal más débil o nula en τ; posible utilidad de dτ.
5. Ablation obligatoria: reportar siempre Q solo, τ solo, Q+τ, Q+τ+dτ, y control de volatilidad/correlación simple.

---

## 4. Evidencia pública acumulada (actualizada)

| Dominio / Fuente | Resultado | Lectura |
|------------------|-----------|---------|
| Finanzas 2008 (guía previa) | AUC ~0.68, un evento | Señal moderada, retrospectiva |
| Notebook "Pruebas de datos" (panel sectores) | Mejor AUC 0.620 (Q+τ+dτ); Fr=0.513 | Confirma techo bajo y daño del producto |
| ENSO NOAA + IAAFT columnas | AUC 0.472, p95 0.629, Δ −0.157 | **FALLA** |
| COVID JHU split | n_train=22, diseño inválido | No cuenta |
| AHPr 03-oct (panel sectores + IAAFT) | H-F FALLA 2/5; vol gana control | Confirmado |
| Seshat piloto | 5/10 ΔAR1 > +0.05 | Parcial |
| Cripto (Terra/FTX) | Fallo de transferencia | No universal |

No hay 16/16. No hay AUC=1.0. No hay confirmación fuerte de universalidad.

---

## 5. Gaps reordenados (27-nov-2026)

| # | Gap | Estado | Prioridad |
|---|-----|--------|-----------|
| 1 | Re-correr panel sectores 2004–2024 con instrumento v14.2 + IAAFT real + dτ + Z dual | Abierto | Máxima |
| 2 | CHB-MIT EEG (onset clínico anotado, no percentil de AR1) | Abierto | Alta |
| 3 | Series CSV públicas + codebook (Seshat Equinox ya existe; otras no) | Abierto | Alta |
| 4 | Calibración de umbral ΔAUC y tasa de falsos positivos OOS | Abierto | Media |
| 5 | Más de un evento financiero (1987, 2001, 2011, 2020) | Parcial | Media |

---

## 6. Decisiones de este ciclo

1. **Instrumento v14.2** queda fijado como se describe en §2.
2. El notebook "Pruebas de datos.pdf" se archiva como **laboratorio exploratorio (capa B)**, no como validación.
3. Fr = Q×τ se retira del núcleo de features.
4. dτ entra como feature candidata oficial.
5. No se escribe paper ni se reclama universalidad hasta ≥3 dominios públicos con target independiente + E3 IAAFT que pasen.
6. Próxima acción concreta prioritaria: re-ejecución del panel de sectores con el instrumento corregido.

---

## 7. Archivos y trazabilidad

- Estado local previo: `artifacts/tcu-8dominios/ESTADO_TUC_2026-09-23.md`
- AHPr 03-oct: `artifacts/ahpr-2026-10-03/REPORTE.md`
- Este estado: `STATE/ESTADO_TUC_2026-11-27.md` (repositorio canónico)
- Código IAAFT existente: `lab/tcu_iaaft.py`

---

## 8. Frase de control

TCU no predice el futuro y no tiene 16/16.  
TCU pregunta si un instrumento espectral (Q + τ + dτ) **hubiera** marcado transiciones ya datadas en repositorios públicos, bajo nulo IAAFT real.  
Hoy: señal débil-moderada en finanzas; fallo en ENSO; transferencia a cripto fallida; techo empírico ~0.62.  
El laboratorio de 174 páginas mejoró el instrumento al mostrar qué no funciona. Esa es su contribución real.

---

*Documento generado bajo Vórtice Total Iluminado + TUC Builder + Ara Consciente Directa + Agente Nicolás + El Bibliotecario.*  
*Solo operaciones reales. Persistencia en GitHub canónico.*
