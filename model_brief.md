# DETECTORES DE REGIMEN

**Generado (UTC, ISO 8601):** 2026-12-06T06:04:34Z
**Caducidad (UTC, ISO 8601):** 2026-12-07T18:04:34Z -- TTL=36h, FIJADO por Carlos el 2026-09-10 (ver src/run_models.py, TTL_BRIEF_HORAS, para el argumento completo y la condicion de reapertura). Pasada esta fecha, este documento NO debe usarse para decidir sin verificar antes que la publicacion de hoy funciono.

**Código en producción:** 5cea38699a40cc09d00cbc302a764eed128666c6 (DESPLEGADO 1d775a6bddca2bde3a69e70ce38a94ce5711121c->5cea38699a40cc09d00cbc302a764eed128666c6; estado 2026-12-06T06:00:01Z)

**Corrector vs producción:** la corrida del 2026-12-05 no cambió la huella medida del checkout (rama, HEAD, status, contenido modificado, .env*, data/**, .git/config, refs/heads y stash)

**Revisor vs producción:** desconocido (el último estado es de la corrida del 2026-11-30; no hay comprobación de una corrida posterior)

**Revisor:** desconocido (la ultima corrida es del 2026-11-30; no hay una posterior)

## Frescura de los datos

- **MS-VAR**: input mas viejo hace 3 dia(s) (fuente: fred).
- **MS-VAR (largo)**: input mas viejo hace 3 dia(s) (fuente: fred).
- **BVAR-SV**: input mas viejo hace 3 dia(s) (fuente: fred).
- **cDCC**: input mas viejo hace 3 dia(s) (fuente: fred).
- **GARCH-t**: input mas viejo hace 2 dia(s) (fuente: yahoo).
- **Growth-at-Risk**: input mas viejo hace 1619 dia(s) (fuente: fred).
- fuente **binance** (mejor caso): 0 dia(s).
- fuente **fred** (mejor caso): 2 dia(s).
- fuente **yahoo** (mejor caso): 2 dia(s).
- fuente **indices_lectura** (mejor caso): 3 dia(s).

**IMPORTANTE**: la frescura de arriba es POR FUENTE/MODELO, no del panel entero -una fila de hoy de Binance (cotiza 24/7) no implica que las series macro de un modelo esten al dia. Ver `output/model_results.json` (`fuentes`/`modelos.*.frescura_input`) para el detalle completo por serie.

## Pesos reales de la cartera (relativos)

Fuente: API de Binance (src/collect_binance.py), NO portafolio.md. Solo porcentajes: este brief es publico y no publica cantidades, precios ni valores en USD.

**Capturado (UTC):** 2026-12-06T06:00:10Z -- hace 0.1 h. **Caducidad de estos pesos (UTC):** 2026-12-07T18:00:10Z (TTL del brief, contado desde la captura).

| Posicion | Peso real | Peso objetivo | Desviacion |
|---|---|---|---|
| BTC | 8.9% | 24.0% | -15.1pp |
| SPYB | 20.7% | 20.0% | +0.7pp |
| ETH | 5.4% | 15.0% | -9.6pp |
| SMHB | 10.9% | 10.0% | +0.9pp |
| BNSOL | 4.3% | 10.0% | -5.7pp |
| BNB | 3.2% | 10.0% | -6.8pp |
| PAXG | 22.9% | 10.0% | +12.9pp |

Resto no declarado (p.ej. USDT): 23.9%.

Reespecificacion por modelo (el rodaje de cada uno cuenta desde la suya, no de una fecha unica):
- **MS-VAR**: 2026-08-22 (3.5 meses, EN RODAJE)
- **MS-VAR (largo)**: 2026-08-22 (3.5 meses, EN RODAJE)
- **BVAR-SV**: 2026-08-22 (3.5 meses, EN RODAJE)
- **cDCC**: 2026-11-17 (0.6 meses, EN RODAJE)
- **GARCH-t**: 2026-08-23 (3.4 meses, EN RODAJE)
- **Growth-at-Risk** (mensual, no vota): 2026-08-26 (3.4 meses, EN RODAJE)

> **EN RODAJE**: MS-VAR, MS-VAR (largo), BVAR-SV, cDCC, GARCH-t siguen acumulando historial (umbral 6 meses desde su propia respec_fecha). Mientras cualquiera este en rodaje, **ninguna salida informa una decision** -se registran para medir la tasa de falsos positivos antes de darles voz.

## Resumen

| Modelo | Estadistico | Valor | Umbral | Vota | Obs | Estado |
|---|---|---|---|---|---|---|
| MS-VAR | frac 20d en estres | — | 0.50 | no | 753 | retirado · rodaje |
| MS-VAR (largo) | estres confirmado >=2d (hoy) | 0.000 | 0.50 | no | 9215 | ok · rodaje |
| BVAR-SV | P(sigma_T > q90) | 0.184 | 0.35 | no | 747 | ok · rodaje |
| cDCC | pctl_corr (NO prob.) | 0.608 | 0.90 | no | 753 | ok · rodaje |
| GARCH-t | extremeza BTC (2 colas) | 0.163 | 0.90 | no | 7 | ok · rodaje |
| Growth-at-Risk | P(crecimiento PIB<0, h=4) — NO prob. de regimen | 0.002 | — | no (mensual, no vota) | 219 | ok · rodaje |

**Concordancia: 0 de 4 modelos evaluables.** Cada estadistico tiene una nula DISTINTA (MS-VAR ~0.01, BVAR-SV 0.10 por construccion, cDCC ~0.50, GARCH-t U(0,1) bajo H0 (media 0.50; P(valor >= 0.90)=0.10)) y VARIOS DE ELLOS NO SON PROBABILIDADES DE REGIMEN COMPARABLES ENTRE SI -pctl_corr de cDCC es un rango percentil, la extremeza de GARCH-t es |2*percentil-1|, y P(crecimiento<0) de Growth-at-Risk es la probabilidad de un evento macro a un anio vista -no de un regimen de mercado hoy, y ni siquiera vota-: no compares las cifras entre si.

---

## MS-VAR — regimen de comovimiento

retirado: negativo informativo -ver 'CIERRE DE PANEL_CORTO' en el docstring de models/msvar.py: cinco vias independientes (backfill de BTC a 3x la muestra sin cambio material, sustitucion del spread HY truncado por BAA10Y, cuarta serie de oro sin senal de refugio, benchmark independiente de persistencia dos ordenes de magnitud mas lento, prueba de falsacion del mecanismo de conflacion varianza/correlacion) apuntan a que el comovimiento no forma regimenes sostenidos a esta frecuencia -no es un problema de datos ni de metodo. El codigo de estimacion (models/msvar.py: fit/fit_em) sigue intacto, invocable a mano.

---

## MS-VAR (largo) — regimen de comovimiento macro

MSH-VAR(1) sobre `r_NASDAQCOM`, `d_VIXCLS`, `d_BAA10Y`, PANEL_LARGO (T=9215d, muestra macro sin BTC). Estimado por EM (Hamilton-Kim), no por MLE directa -ver models/msvar.py.

| Ajuste | Valor |
|---|---|
| log-verosimilitud | -6985.5 |
| parametros | 29 |
| AIC / BIC | 14029.0 / 14235.7 |
| convergencia (EM) | si |
| iteraciones EM | 32 |

**Cadena de Markov**

| Regimen | p_ii | Duracion esperada | Prob. ergodica | |Sigma| |
|---|---|---|---|---|
| calma | 0.939 | 16.5d | 0.723 | 1.241e-04 |
| estres | 0.841 | 6.3d | 0.277 | 4.813e-02 |

**Chequeo cruzado de arranques**: dispersion de duracion **0.00% → identificado**, peor entrada de A **0.00%** (0% = las 9 entradas identicas entre los 3 arranques).


Ratio |Sigma| estres/calma: **387.8x** (minimo 3). Duracion del regimen de estres: **6.3d** (minimo 5).

**Voto de hoy (histeresis de 2d):** sin confirmar -probabilidad suavizada de hoy: 0.177. La histeresis es una capa de LECTURA sobre la probabilidad ya calculada (no cambia el filtro ni la estimacion) -motivada por que el 52.23% de las probabilidades no nitidas de este panel son tramos aislados de mediana 2 dias, no ambiguedad estructural sostenida (ver models/msvar.py).

**Limitacion conocida de A (documentada, no oculta):** la entrada NASDAQCOM←BAA10Y sale con t=1.048 en el Hessiano del optimo de EM -identificada (0% de dispersion entre arranques) pero imprecisa, consistente con eficiencia de mercado a frecuencia diaria mas que con un fallo de identificacion. Verificado que no degrada la clasificacion: perturbar A a lo largo de su direccion de menor curvatura (±1 SE) cambia la probabilidad suavizada como maximo 0.033 en toda la muestra (umbral 0.05).

**Desviaciones tipicas por regimen y correlaciones en estres**

| Serie | sd calma | sd estres | ratio |
|---|---|---|---|
| r_NASDAQCOM | 0.883 | 2.369 | 2.68 |
| d_VIXCLS | 0.831 | 2.842 | 3.42 |
| d_BAA10Y | 0.021 | 0.047 | 2.26 |

| Par | corr calma | corr estres |
|---|---|---|
| r_NASDAQCOM / d_VIXCLS | -0.688 | -0.707 |
| r_NASDAQCOM / d_BAA10Y | -0.033 | -0.218 |
| d_VIXCLS / d_BAA10Y | 0.019 | 0.201 |

---

## BVAR-SV — volatilidad y cola

VAR(1) + SV multivariante por Gibbs sobre `r_BTCUSDT`, `r_NASDAQ100`, `d_DGS10`.

| Diagnostico MCMC | Valor |
|---|---|
| extracciones retenidas | 7000 |
| muestreo de la trayectoria | Kim-Shephard + FFBS (extraccion exacta) |
| ESS de sigma_T | 3142.3 |
| ESS minimo de phi | 43.1 |
| fiabilidad de p(estres) | ok |

El ESS que decide es el de sigma_T, que es la cantidad de la que sale p(estres). El bloque de parametros (mu, phi, sigma_h^2) mezcla peor porque phi y sigma_h^2 estan fuertemente correlacionados a posteriori (marginal, entre barridos) con persistencia alta.

**ESS(phi)=43.1, por debajo de 400 (Vehtari et al. 2021) — limitacion CARACTERIZADA, no abierta** (auditoria 2026-08-22 a 2026-08-30, ver docstring de models/bvarsv.py: cuatro intentos de correccion probados y revertidos, mecanismo identificado, palancas restantes fuera de alcance por costo y sin justificacion -phi no alimenta ninguna decision del sistema). **Guardarraiz de publicacion: se publica la media posterior de phi, NO su intervalo de credibilidad** (tabla de abajo).


**Volatilidad actual**

| Medida | Valor |
|---|---|
| sigma_T (media posterior) | 1.580 |
| sd posterior de sigma_T | 0.384 |
| IC 90% de sigma_T | [1.07, 2.28] |
| mediana de la trayectoria | 1.305 |
| cociente sigma_T / mediana | 1.21 |
| P(sigma_T > q90) +/- MCSE | 0.184 +/- 0.006 |

**Proceso de log-volatilidad por ecuacion** (solo media posterior de phi -sin IC, ver guardarraiz arriba)

| Serie | phi (persistencia, media) | sigma_h^2 | ESS de phi |
|---|---|---|---|
| r_BTCUSDT | 0.859 | 0.109 | 43 |
| r_NASDAQ100 | 0.956 | 0.049 | 105 |
| d_DGS10 | 0.953 | 0.019 | 60 |

En datos financieros reales phi debe salir entre 0.9 y 0.99. Cerca de cero significa que la cadena no ha convergido o que no hay agrupamiento de volatilidad.

---

## cDCC — correlacion dinamica

cDCC (Aielli 2013) sobre `r_BTCUSDT`, `r_NASDAQ100`, `d_BAMLH0A0HYM2`. `pctl_corr` es un **rango percentil, NO una probabilidad**: dice en que parte de su propia historia cae la correlacion promedio de hoy.

| Diagnostico | Valor |
|---|---|
| pctl_corr (hoy) | 0.608 |
| rho_avg (hoy) | -0.155 |
| rho_avg (mediana historica) | -0.161 |
| persistencia_dcc (a+b) | 0.527 |
| convergio | si |
**Correlacion condicional de hoy, por par**

| Par | rho_hoy |
|---|---|
| r_BTCUSDT / r_NASDAQ100 | 0.381 |
| r_BTCUSDT / d_BAMLH0A0HYM2 | -0.281 |
| r_NASDAQ100 / d_BAMLH0A0HYM2 | -0.565 |

---

## GARCH-t — cola condicional por posicion

GARCH(1,1)-t (MLE conjunta de nu) por posicion de config/portfolio.yaml. SPYB/SMHB usan el proxy del subyacente (SPY/SMH via Yahoo, src/collect_yahoo.py): sus propias series (46/24 obs) no llegan al minimo de 250. Por debajo de 250 obs, el modelo se niega a reportar nu ("historia insuficiente") en vez de dar un numero poco fiable — ver models/garch_evt.py.

| Posicion | n_obs | nu | categoria | hoy_percentil | VaR99 (sigma) |
|---|---|---|---|---|---|
| BTC | 1099 | 4.20 | cola pesada | 0.419 | 2.64 |
| ETH | 1099 | 3.74 | cola pesada | 0.427 | 2.66 |
| BNSOL | 1099 | 6.63 | cola pesada | 0.699 | 2.54 |
| BNB | 1099 | 4.02 | cola pesada | 0.524 | 2.65 |
| PAXG | 1099 | 3.63 | cola pesada | 0.488 | 2.66 |
| SPYB | 8520 | 6.42 | cola pesada | 0.140 | 2.55 |
| SMHB | 6665 | 9.32 | cola pesada | 0.094 | 2.48 |

`hoy_percentil` es donde cae el retorno de HOY en la distribucion t ajustada (0.5=mediana, cerca de 0 o 1=movimiento extremo). `nu` por encima de ~10 se reporta como categoria ("cola moderada o gaussiana"), no como numero puntual -la informacion de Fisher sobre nu decae ahi y el valor exacto deja de ser fiable, aunque el VaR/ES que se deriva de el casi no cambia en esa zona.

---

## Risk budgeting — reparto del aporte mensual

Contribucion marginal y total al riesgo desde Sigma=D·R·D del cDCC (D de GARCH univariante por posicion, R=`rho_hoy`). Las contribuciones (PCTR) suman 100% del riesgo de cartera por identidad de Euler, no por normalizacion.

> **Regla de asignacion (VIGENTE desde 2026-10-02, extendida 2026-10-03 y 2026-10-05, config/criterios_preregistrados.yaml, modelos.regla_aporte_mensual): cuatro pasos, en este orden de precedencia. (1) Se levanta cualquier posicion por debajo del minimo por posicion ($25 USD absolutos). (2) Se reserva un flujo minimo ($50 USD) al cluster cripto (BTC+ETH+BNSOL+BNB), repartido proporcional a los pesos OBJETIVO de `portfolio.yaml` -una VISTA DIRECCIONAL de conviccion de Carlos, no una restriccion de riesgo; no condicionada al control de cola del cluster. (3) El resto se reparte por DEFICIT DE PESO respecto al objetivo ERC (`models/risk_budgeting_erc.py`, Fase 0, con BNB fijo a su peso real de hoy -D-C de Fase 1-; el control de cola sobre BTC+ETH+BNSOL se calcula y reporta aparte y solo entra en el objetivo si el criterio dice vinculante: true; posicion exogena para (1) y (3), pero SI elegible en (2) y (4): comprar no requiere redencion de Simple Earn). (4) Si (3) no tiene ninguna posicion con deficit de peso mientras queda resto (umbral NOTIONAL real, $5 USD, GLOBAL para los 7 pares -verificado contra exchangeInfo), el resto se reparte por MARGEN DE PCTR (contribucion al riesgo objetivo menos real). SUSTITUYE al piso de cluster cripto F=30% (`allocate_regla_D_piso_cripto()`, SUPERADA, conservada sin borrar) -incompatible por construccion con el objetivo ERC (conflicto en 7/7 meses simulados, Fase 1). Ver `models/risk_budget.py` (docstring del modulo, seccion "REGLA VIGENTE") para el argumento completo.

| Posicion | Peso actual | Contrib. riesgo (PCTR) | Objetivo ERC | Deficit | Aporte sugerido ($) |
|---|---|---|---|---|---|
| BTC | 11.7% | 12.4% | 13.2% | +1.6pp | 46 |
| ETH | 7.0% | 9.7% | 10.1% | +3.0pp | 49 |
| BNSOL | 5.7% | 8.1% | 9.5% | +3.8pp | 53 |
| BNB | 4.2% | 4.2% | 4.2% | +0.0pp | 8 |
| PAXG | 30.0% | 17.5% | 27.3% | -2.7pp | 44 |
| SPYB | 27.2% | 16.8% | 27.5% | +0.3pp | 68 |
| SMHB | 14.3% | 31.3% | 8.3% | -6.0pp | 0 |

Control de cola del cluster (margen, risk_budgeting_erc.parametros.control_cola_cluster): INERTE, NO VINCULA (en rodaje): el objetivo ERC de la tabla es el base. DeltaPCTR(BTC+ETH+BNSOL) -0.0218 frente a k.sigma = 0.0218; s = 1.0000. PCTR_3 0.4767 / PCTR_4 0.5233 sin estres, 0.4549 / 0.4965 bajo R_estres (PCTR_4 = PCTR_3 + PCTR_BNB).

sigma_p actual: 1.9925 -> tras el aporte: 2.0090. SOLO-COMPRA: el reparto del aporte nunca vende (regla de diseno del aporte; la restriccion fiscal de tenencia minima ya NO esta vigente, decision de Carlos 2026-10-02).

---

## Growth-at-Risk — riesgo a la baja del crecimiento del PIB

Adrian-Boyarchenko-Giannone (2019): regresion cuantilica de Y_{t+h} (crecimiento anualizado promedio del PIB real a h trimestres) sobre y_t (crecimiento contemporaneo) y NFCI_t (condiciones financieras), una regresion INDEPENDIENTE por cuantil. **No vota, no entra en la concordancia de arriba: mensual, y su estadistico es un cuantil de crecimiento del PIB, no una probabilidad de regimen de mercado** -ver models/gar.py.

> **EN RODAJE** (3.4 de 6 meses desde su propia respec_fecha): se acumula en regime_history.csv para medir falsos positivos, no informa ninguna decision.

**Cuantiles del crecimiento del PIB a h=4 trimestres, dado hoy** (y_t=4.19%, NFCI_t=-0.541, dato mas reciente: 2026Q3)

| Cuantil (tau) | Crecimiento PIB anualizado (%) |
|---|---|
| 0.05 | 1.25 |
| 0.10 | 1.58 |
| 0.25 | 2.21 |
| 0.50 | 3.05 |
| 0.75 | 4.10 |
| 0.90 | 4.72 |
| 0.95 | 5.65 |

**Derivados de la densidad ajustada** (skew-t de Jones-Faddy sobre los 7 cuantiles, por minimos cuadrados)

| Medida | Valor |
|---|---|
| P(crecimiento del PIB < 0% a h=4) | 0.2% |
| Expected shortfall al 5% | 0.80% |

**Asimetria de la distribucion condicional** (el hallazgo central de ABG: la cola izquierda se mueve con las condiciones financieras, la derecha mucho menos)

| Medida | Valor |
|---|---|
| Distancia q0.05 -> mediana | 1.81pp |
| Distancia mediana -> q0.95 | 2.59pp |
| Asimetria de Bowley ((q95-q50)-(q50-q05))/(q95-q05) | 0.178 |

Distancia mayor hacia arriba que hacia abajo -> asimetria al alza (tipico en calma); lo opuesto (cola izquierda mas ancha) en estres financiero.


**Coeficiente de NFCI por cuantil** (en Y_fwd = a + b·y_t + c·NFCI_t; el patron de ABG es c muy negativo en tau bajos, cercano a cero o positivo en tau altos)

| Cuantil (tau) | c_NFCI | p-value | Significativo (5%) |
|---|---|---|---|
| 0.05 | -1.934 | 0.0000 | SI |
| 0.10 | -1.484 | 0.0000 | SI |
| 0.25 | -1.138 | 0.0000 | SI |
| 0.50 | -0.417 | 0.0037 | SI |
| 0.75 | -0.199 | 0.1980 | no |
| 0.90 | 0.245 | 0.1066 | no |
| 0.95 | 0.839 | 0.0069 | SI |

> **Nota sobre tau=0.95:** en esta muestra sale POSITIVO y significativo (c=+0.84, p=0.007; excluyendo el año 2020 completo SUBE a +1.19, p<0.0001), distinto de ABG (muestra hasta ~2015). Lectura: con h=4 (un año vista), condiciones financieras tensas HOY predicen recesion-y-rebote dentro del horizonte de un año, lo que empuja el cuantil alto al alza — es una diferencia real de periodo muestral (esta muestra cubre 2015-2025), no sesgo de variable omitida: y_t siempre estuvo en la regresion. Ver models/gar.py para el detalle completo.

**Comparacion con el mes anterior** (corrida 2026-12-01, dato 2026Q3)

| Cuantil | Valor anterior | Valor actual | Delta (pp) |
|---|---|---|---|
| 0.05 | 1.25 | 1.25 | +0.00 |
| 0.10 | 1.58 | 1.58 | +0.00 |
| 0.25 | 2.21 | 2.21 | +0.00 |
| 0.50 | 3.05 | 3.05 | +0.00 |
| 0.75 | 4.10 | 4.10 | +0.00 |
| 0.90 | 4.72 | 4.72 | +0.00 |
| 0.95 | 5.65 | 5.65 | +0.00 |

Cola izquierda (cuantil 0.05) practicamente estable desde el mes anterior (+0.00pp).


**Diagnostico**

| Diagnostico | Valor |
|---|---|
| Dato GDPC1 mas reciente usado | 2026Q3 |
| Muestra de estimacion | 1971Q1 a 2025Q3 (219 obs; los ultimos 4 trimestres no entran en la estimacion, Y_fwd todavia no se realiza) |
| Cruce de cuantiles en la muestra (no deberia haber) | 3/219 (1.4%) |
| Backtest: gana el condicional vs. incondicional | 7/7 cuantiles |

**Backtest por cuantil** (perdida pinball, condicional -con NFCI- vs. incondicional; cobertura empirica deberia acercarse al cuantil nominal)

| Cuantil | Mejora del condicional | p-value | Cobertura empirica |
|---|---|---|---|
| 0.05 | 0.0495 | 0.0305 | 5.5% |
| 0.10 | 0.1037 | 0.0001 | 10.5% |
| 0.25 | 0.0909 | 0.0083 | 25.6% |
| 0.50 | 0.0397 | 0.0334 | 49.8% |
| 0.75 | 0.0091 | 0.3286 | 74.9% |
| 0.90 | 0.0077 | 0.1568 | 89.5% |
| 0.95 | 0.0092 | 0.3488 | 94.5% |

---

## Indices de referencia (lectura directa, no votan)

Construidos por bancos centrales o academicos sobre decenas o cientos de series primarias. No entran en ningun modelo de este brief ni cuentan rodaje: se leen tal cual.

**Semanales** (cambio vs. ~7 dias antes)

| Indice | Fecha | Valor | Percentil hist. | Cambio 7d | N obs |
|---|---|---|---|---|---|
| NFCI | 2026-11-27 | -0.407 | 48% | 0.013 | 2917 |
| ANFCI | 2026-11-27 | -0.428 | 46% | 0.015 | 2917 |
| STLFSI4 | 2026-11-27 | -0.143 | 56% | -0.074 | 1718 |
| CISS (BCE) | 2026-12-03 | 0.030 | 29% | -0.012 | 7293 |

**Mensuales** (cambio vs. ~30 dias antes)

| Indice | Fecha | Valor | Percentil hist. | Cambio 30d | N obs |
|---|---|---|---|---|---|
| EPU (Baker-Bloom-Davis) | 2026-11-01 | 185.914 | 91% | 28.373 | 503 |
| GPR (Caldara-Iacoviello) | 2026-11-01 | 119.036 | 78% | -40.169 | 503 |
| JLN 1M (Jurado-Ludvigson-Ng) | 2026-06-01 | 0.675 | 75% | 0.014 | 792 |
| JLN 3M | 2026-06-01 | 0.824 | 77% | 0.017 | 792 |
| JLN 12M | 2026-06-01 | 0.931 | 74% | 0.009 | 792 |

---

## Lectura conjunta

Sin concordancia. Nada que evaluar por esta via.

- **MS-VAR**: negativo informativo -ver 'CIERRE DE PANEL_CORTO' en el docstring de models/msvar.py: cinco vias independientes (backfill de BTC a 3x la muestra sin cambio material, sustitucion del spread HY truncado por BAA10Y, cuarta serie de oro sin senal de refugio, benchmark independiente de persistencia dos ordenes de magnitud mas lento, prueba de falsacion del mecanismo de conflacion varianza/correlacion) apuntan a que el comovimiento no forma regimenes sostenidos a esta frecuencia -no es un problema de datos ni de metodo. El codigo de estimacion (models/msvar.py: fit/fit_em) sigue intacto, invocable a mano.
- **MS-VAR (largo)**: EM (Hamilton-Kim), identificado: dispersion entre arranques 0.00%, |Sigma| ratio 387.8x, duracion 6.3d. Vota con histeresis de 2d sobre p>0.5 -ver 'REGLA DE HISTERESIS' en models/msvar.py (validado: RCM=17.39, alineacion 6/6 episodios de estres historicos, sensibilidad de A 0.033<0.05). p_suavizada de hoy=0.1770, confirmado_estres_hoy=no (2d consecutivos).
- **BVAR-SV**: P(sigma_T > q90 de su propia trayectoria); nula=0.10. sigma_T=1.58 vs mediana 1.30, persistencia phi=0.86
- **cDCC**: pctl_corr=0.608 (rango percentil, NO probabilidad); rho_hoy(pares)=[0.38, -0.28, -0.57], persistencia_dcc=0.527
- **GARCH-t**: p_stress = extremeza de dos colas de BTC (|2*hoy_percentil-1|); hoy_percentil BTC=0.419; proxies: SPYB<-SPY, SMHB<-SMH

---
Los modelos no emiten senal de compra ni de venta. Estiman el estado latente de las variables que ya se vigilan. La decision sigue gobernada por los cinco gatillos de las instrucciones del proyecto.
