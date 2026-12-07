# DETECTORES DE REGIMEN

**Generado (UTC, ISO 8601):** 2026-12-07T06:06:46Z
**Caducidad (UTC, ISO 8601):** 2026-12-08T18:06:46Z -- TTL=36h, FIJADO por Carlos el 2026-09-10 (ver src/run_models.py, TTL_BRIEF_HORAS, para el argumento completo y la condicion de reapertura). Pasada esta fecha, este documento NO debe usarse para decidir sin verificar antes que la publicacion de hoy funciono.

**Código en producción:** 9d432d4f481e1ce7142cc2617eea01aaca60a5d0 (DESPLEGADO 5cea38699a40cc09d00cbc302a764eed128666c6->9d432d4f481e1ce7142cc2617eea01aaca60a5d0; estado 2026-12-07T06:00:05Z)

**Corrector vs producción:** la corrida del 2026-12-06 no cambió la huella medida del checkout (rama, HEAD, status, contenido modificado, .env*, data/**, .git/config, refs/heads y stash)

**Revisor vs producción:** desconocido (el último estado es de la corrida del 2026-11-30; no hay comprobación de una corrida posterior)

> **ALERTA: Codex sin créditos desde 2026-12-06.** Las revisiones cruzadas y los agentes que usan Codex (corrector, revisor) no evaluan nada hasta recargarlos: ningun PR se mergea por ellos.

**Revisor:** desconocido (la ultima corrida es del 2026-11-30; no hay una posterior)

## Frescura de los datos

- **MS-VAR**: input mas viejo hace 4 dia(s) (fuente: fred).
- **MS-VAR (largo)**: input mas viejo hace 4 dia(s) (fuente: fred).
- **BVAR-SV**: input mas viejo hace 4 dia(s) (fuente: fred).
- **cDCC**: input mas viejo hace 4 dia(s) (fuente: fred).
- **GARCH-t**: input mas viejo hace 3 dia(s) (fuente: yahoo).
- fuente **binance** (mejor caso): 0 dia(s).
- fuente **fred** (mejor caso): 3 dia(s).
- fuente **yahoo** (mejor caso): 3 dia(s).
- fuente **indices_lectura** (mejor caso): 4 dia(s).

**IMPORTANTE**: la frescura de arriba es POR FUENTE/MODELO, no del panel entero -una fila de hoy de Binance (cotiza 24/7) no implica que las series macro de un modelo esten al dia. Ver `output/model_results.json` (`fuentes`/`modelos.*.frescura_input`) para el detalle completo por serie.

## Pesos reales de la cartera (relativos)

Fuente: API de Binance (src/collect_binance.py), NO portafolio.md. Solo porcentajes: este brief es publico y no publica cantidades, precios ni valores en USD.

**Capturado (UTC):** 2026-12-07T06:00:15Z -- hace 0.1 h. **Caducidad de estos pesos (UTC):** 2026-12-08T18:00:15Z (TTL del brief, contado desde la captura).

**Objetivo del gatillo G1: el objetivo ERC** (`w_objetivo_erc`, la regla del aporte desde 2026-10-03; objetivos_rebalanceo, 2026-12-07). La desviacion y el ratio se miden sobre el peso INVERTIDO (las siete posiciones, sin USDT), que es lo que reparte el ERC. La ultima columna (objetivo de portfolio.yaml) es PROVISIONAL y NO dispara G1.

| Posicion | Peso real (invertido) | Objetivo ERC (gatillo G1) | Desviacion vs ERC | Ratio real/ERC | Peso real (sobre el total) | Objetivo portfolio.yaml (provisional, no dispara) |
|---|---|---|---|---|---|---|
| BTC | 12.5% | 13.2% | -0.7pp | 0.95x | 9.5% | 24.0% |
| SPYB | 26.7% | 27.4% | -0.7pp | 0.97x | 20.4% | 20.0% |
| ETH | 7.4% | 10.0% | -2.6pp | 0.74x | 5.7% | 15.0% |
| SMHB | 13.8% | 8.3% | +5.5pp | 1.67x | 10.6% | 10.0% |
| BNSOL | 5.8% | 9.5% | -3.6pp | 0.62x | 4.5% | 10.0% |
| BNB | 4.3% | 4.3% | +0.0pp | 1.00x | 3.3% | 10.0% |
| PAXG | 29.4% | 27.3% | +2.1pp | 1.08x | 22.4% | 10.0% |

Resto no declarado (p.ej. USDT): 23.6%.

Reespecificacion por modelo (el rodaje de cada uno cuenta desde la suya, no de una fecha unica):
- **MS-VAR**: 2026-08-22 (3.5 meses, EN RODAJE)
- **MS-VAR (largo)**: 2026-08-22 (3.5 meses, EN RODAJE)
- **BVAR-SV**: 2026-08-22 (3.5 meses, EN RODAJE)
- **cDCC**: 2026-11-17 (0.7 meses, EN RODAJE)
- **GARCH-t**: 2026-08-23 (3.5 meses, EN RODAJE)

> **EN RODAJE**: MS-VAR, MS-VAR (largo), BVAR-SV, cDCC, GARCH-t siguen acumulando historial (umbral 6 meses desde su propia respec_fecha). Mientras cualquiera este en rodaje, **ninguna salida informa una decision** -se registran para medir la tasa de falsos positivos antes de darles voz.

## Resumen

| Modelo | Estadistico | Valor | Umbral | Vota | Obs | Estado |
|---|---|---|---|---|---|---|
| MS-VAR | frac 20d en estres | — | 0.50 | no | 753 | retirado · rodaje |
| MS-VAR (largo) | estres confirmado >=2d (hoy) | 0.000 | 0.50 | no | 9215 | ok · rodaje |
| BVAR-SV | P(sigma_T > q90) | 0.184 | 0.35 | no | 747 | ok · rodaje |
| cDCC | pctl_corr (NO prob.) | 0.608 | 0.90 | no | 753 | ok · rodaje |
| GARCH-t | extremeza BTC (2 colas) | 0.913 | 0.90 | SI | 7 | ok · rodaje |

**Concordancia: 1 de 4 modelos evaluables.** Cada estadistico tiene una nula DISTINTA (MS-VAR ~0.01, BVAR-SV 0.10 por construccion, cDCC ~0.50, GARCH-t U(0,1) bajo H0 (media 0.50; P(valor >= 0.90)=0.10)) y VARIOS DE ELLOS NO SON PROBABILIDADES DE REGIMEN COMPARABLES ENTRE SI -pctl_corr de cDCC es un rango percentil, la extremeza de GARCH-t es |2*percentil-1|-: no compares las cifras entre si.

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
| BTC | 1100 | 4.22 | cola pesada | 0.956 | 2.64 |
| ETH | 1100 | 3.75 | cola pesada | 0.961 | 2.66 |
| BNSOL | 1100 | 6.64 | cola pesada | 0.799 | 2.54 |
| BNB | 1100 | 4.03 | cola pesada | 0.877 | 2.65 |
| PAXG | 1100 | 3.62 | cola pesada | 0.247 | 2.66 |
| SPYB | 8520 | 6.42 | cola pesada | 0.140 | 2.55 |
| SMHB | 6665 | 9.32 | cola pesada | 0.094 | 2.48 |

`hoy_percentil` es donde cae el retorno de HOY en la distribucion t ajustada (0.5=mediana, cerca de 0 o 1=movimiento extremo). `nu` por encima de ~10 se reporta como categoria ("cola moderada o gaussiana"), no como numero puntual -la informacion de Fisher sobre nu decae ahi y el valor exacto deja de ser fiable, aunque el VaR/ES que se deriva de el casi no cambia en esa zona.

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
- **GARCH-t**: p_stress = extremeza de dos colas de BTC (|2*hoy_percentil-1|); hoy_percentil BTC=0.956; proxies: SPYB<-SPY, SMHB<-SMH

---
Los modelos no emiten senal de compra ni de venta. Estiman el estado latente de las variables que ya se vigilan. La decision sigue gobernada por los cinco gatillos de las instrucciones del proyecto.
