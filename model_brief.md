# DETECTORES DE REGIMEN

**Generado (UTC, ISO 8601):** 2026-12-12T06:04:37Z
**Caducidad (UTC, ISO 8601):** 2026-12-13T18:04:37Z -- TTL=36h, FIJADO por Carlos el 2026-09-10 (ver src/run_models.py, TTL_BRIEF_HORAS, para el argumento completo y la condicion de reapertura). Pasada esta fecha, este documento NO debe usarse para decidir sin verificar antes que la publicacion de hoy funciono.

**Código en producción:** 9b176254c2941f941339bb7312325376fb25ff9e (DESPLEGADO 2e67e1db33af60d3e01e8baaa7c4ebcdf3b34e2e->9b176254c2941f941339bb7312325376fb25ff9e; estado 2026-12-12T06:00:05Z)

> **FALLO_CORRECTOR_TOCO_PRODUCCION (corrida del 2026-12-07):** antes: rama=main head=9d432d4f481e1ce7142cc2617eea01aaca60a5d0 status_sha256=4d5cace10e0e462a758772bb866fa3142d32ba8b9f5df12810decf67489297cb contenido_sha256=d08b1d5ddbffb77987e6b47bbeb365efc50ed80e6b4be865bbb5e26101ce6d7a env_sha256=8592c42675dd87097637517e2fd01c1ff5ce4fd0c7e4bea3d29b60f12e863489 data_sha256=dd203241d46fc68450e8cfdfbb872109ef270b2cc176fe3d238b21789f4f19c3 gitconfig_sha256=5c8bc577619d719eeaffdfb839165f20ace7b9b1232e8c2a0157a22847abe8e4 refs_sha256=c6ddc4cf1aa2178643c5fe24035569da54634d242f6180913ca78410b374973d; despues: rama=main head=9d432d4f481e1ce7142cc2617eea01aaca60a5d0 status_sha256=4d5cace10e0e462a758772bb866fa3142d32ba8b9f5df12810decf67489297cb contenido_sha256=2841b9a3f8e8f97b75777f11bb46b9cbd1b9b634a1567f3541b66a0c647fcd82 env_sha256=8592c42675dd87097637517e2fd01c1ff5ce4fd0c7e4bea3d29b60f12e863489 data_sha256=dd203241d46fc68450e8cfdfbb872109ef270b2cc176fe3d238b21789f4f19c3 gitconfig_sha256=5c8bc577619d719eeaffdfb839165f20ace7b9b1232e8c2a0157a22847abe8e4 refs_sha256=c6ddc4cf1aa2178643c5fe24035569da54634d242f6180913ca78410b374973d. No se reparó automáticamente: revisar a mano el checkout de producción.

**Revisor vs producción:** la corrida del 2026-12-11 no cambió la huella medida del checkout (rama, HEAD, status, contenido modificado, .env*, data/**, .git/config, refs/heads y stash)

**Revisor (corrida del 2026-12-11):** 0 revisados, 0 mergeados, 0 cambios pedidos, 0 atascados, 0 cerrados (real)

## Frescura de los datos

- **MS-VAR**: input mas viejo hace 2 dia(s) (fuente: fred).
- **MS-VAR (largo)**: input mas viejo hace 2 dia(s) (fuente: fred).
- **BVAR-SV**: input mas viejo hace 2 dia(s) (fuente: fred).
- **cDCC**: input mas viejo hace 2 dia(s) (fuente: fred).
- **GARCH-t**: input mas viejo hace 1 dia(s) (fuente: yahoo).
- fuente **binance** (mejor caso): 0 dia(s).
- fuente **fred** (mejor caso): 1 dia(s).
- fuente **yahoo** (mejor caso): 1 dia(s).
- fuente **indices_lectura** (mejor caso): 2 dia(s).

**IMPORTANTE**: la frescura de arriba es POR FUENTE/MODELO, no del panel entero -una fila de hoy de Binance (cotiza 24/7) no implica que las series macro de un modelo esten al dia. Ver `output/model_results.json` (`fuentes`/`modelos.*.frescura_input`) para el detalle completo por serie.

## Pesos reales de la cartera (relativos)

Fuente: API de Binance (src/collect_binance.py), NO portafolio.md. Solo porcentajes: este brief es publico y no publica cantidades, precios ni valores en USD.

**Capturado (UTC):** 2026-12-12T06:00:14Z -- hace 0.1 h. **Caducidad de estos pesos (UTC):** 2026-12-13T18:00:14Z (TTL del brief, contado desde la captura).

**Objetivo del gatillo G1: el objetivo ERC** (`w_objetivo_erc`, la regla del aporte desde 2026-10-03; objetivos_rebalanceo, 2026-12-07). La desviacion y el ratio se miden sobre el peso INVERTIDO (las siete posiciones, sin USDT), que es lo que reparte el ERC. La ultima columna (objetivo de portfolio.yaml) es PROVISIONAL y NO dispara G1.

| Posicion | Peso real (invertido) | Objetivo ERC (gatillo G1) | Desviacion vs ERC | Ratio real/ERC | Peso real (sobre el total) | Objetivo portfolio.yaml (provisional, no dispara) |
|---|---|---|---|---|---|---|
| BTC | 13.6% | 13.2% | +0.4pp | 1.03x | 13.4% | 24.0% |
| SPYB | 26.2% | 27.4% | -1.2pp | 0.95x | 25.9% | 20.0% |
| ETH | 9.9% | 10.0% | -0.1pp | 0.99x | 9.8% | 15.0% |
| SMHB | 10.9% | 8.3% | +2.6pp | 1.31x | 10.7% | 10.0% |
| BNSOL | 8.7% | 9.5% | -0.8pp | 0.92x | 8.5% | 10.0% |
| BNB | 4.0% | 4.3% | -0.3pp | 0.92x | 3.9% | 10.0% |
| PAXG | 26.7% | 27.3% | -0.5pp | 0.98x | 26.4% | 10.0% |

Resto no declarado (p.ej. USDT): 1.4%.

Reespecificacion por modelo (el rodaje de cada uno cuenta desde la suya, no de una fecha unica):
- **MS-VAR**: 2026-08-22 (3.7 meses, EN RODAJE)
- **MS-VAR (largo)**: 2026-08-22 (3.7 meses, EN RODAJE)
- **BVAR-SV**: 2026-08-22 (3.7 meses, EN RODAJE)
- **cDCC**: 2026-11-17 (0.8 meses, EN RODAJE)
- **GARCH-t**: 2026-08-23 (3.6 meses, EN RODAJE)

> **EN RODAJE**: MS-VAR, MS-VAR (largo), BVAR-SV, cDCC, GARCH-t siguen acumulando historial (umbral 6 meses desde su propia respec_fecha). Mientras cualquiera este en rodaje, **ninguna salida informa una decision** -se registran para medir la tasa de falsos positivos antes de darles voz.

## Resumen

| Modelo | Estadistico | Valor | Umbral | Vota | Obs | Estado |
|---|---|---|---|---|---|---|
| MS-VAR | frac 20d en estres | — | 0.50 | no | 758 | retirado · rodaje |
| MS-VAR (largo) | estres confirmado >=2d (hoy) | 1.000 | 0.50 | SI | 9220 | ok · rodaje |
| BVAR-SV | P(sigma_T > q90) | 0.295 | 0.35 | no | 752 | ok · rodaje |
| cDCC | pctl_corr (NO prob.) | 0.686 | 0.90 | no | 758 | ok · rodaje |
| GARCH-t | extremeza BTC (2 colas) | 0.392 | 0.90 | no | 7 | ok · rodaje |

**Concordancia: 1 de 4 modelos evaluables.** Cada estadistico tiene una nula DISTINTA (MS-VAR ~0.01, BVAR-SV 0.10 por construccion, cDCC ~0.50, GARCH-t U(0,1) bajo H0 (media 0.50; P(valor >= 0.90)=0.10)) y VARIOS DE ELLOS NO SON PROBABILIDADES DE REGIMEN COMPARABLES ENTRE SI -pctl_corr de cDCC es un rango percentil, la extremeza de GARCH-t es |2*percentil-1|-: no compares las cifras entre si.

---

## MS-VAR — regimen de comovimiento

retirado: negativo informativo -ver 'CIERRE DE PANEL_CORTO' en el docstring de models/msvar.py: cinco vias independientes (backfill de BTC a 3x la muestra sin cambio material, sustitucion del spread HY truncado por BAA10Y, cuarta serie de oro sin senal de refugio, benchmark independiente de persistencia dos ordenes de magnitud mas lento, prueba de falsacion del mecanismo de conflacion varianza/correlacion) apuntan a que el comovimiento no forma regimenes sostenidos a esta frecuencia -no es un problema de datos ni de metodo. El codigo de estimacion (models/msvar.py: fit/fit_em) sigue intacto, invocable a mano.

---

## MS-VAR (largo) — regimen de comovimiento macro

MSH-VAR(1) sobre `r_NASDAQCOM`, `d_VIXCLS`, `d_BAA10Y`, PANEL_LARGO (T=9220d, muestra macro sin BTC). Estimado por EM (Hamilton-Kim), no por MLE directa -ver models/msvar.py.

| Ajuste | Valor |
|---|---|
| log-verosimilitud | -6996.8 |
| parametros | 29 |
| AIC / BIC | 14051.6 / 14258.4 |
| convergencia (EM) | si |
| iteraciones EM | 32 |

**Cadena de Markov**

| Regimen | p_ii | Duracion esperada | Prob. ergodica | |Sigma| |
|---|---|---|---|---|
| calma | 0.939 | 16.4d | 0.722 | 1.239e-04 |
| estres | 0.842 | 6.3d | 0.278 | 4.785e-02 |

**Chequeo cruzado de arranques**: dispersion de duracion **0.00% → identificado**, peor entrada de A **0.00%** (0% = las 9 entradas identicas entre los 3 arranques).


Ratio |Sigma| estres/calma: **386.3x** (minimo 3). Duracion del regimen de estres: **6.3d** (minimo 5).

**Voto de hoy (histeresis de 2d):** ESTRES CONFIRMADO -probabilidad suavizada de hoy: 1.000. La histeresis es una capa de LECTURA sobre la probabilidad ya calculada (no cambia el filtro ni la estimacion) -motivada por que el 52.23% de las probabilidades no nitidas de este panel son tramos aislados de mediana 2 dias, no ambiguedad estructural sostenida (ver models/msvar.py).

**Limitacion conocida de A (documentada, no oculta):** la entrada NASDAQCOM←BAA10Y sale con t=1.048 en el Hessiano del optimo de EM -identificada (0% de dispersion entre arranques) pero imprecisa, consistente con eficiencia de mercado a frecuencia diaria mas que con un fallo de identificacion. Verificado que no degrada la clasificacion: perturbar A a lo largo de su direccion de menor curvatura (±1 SE) cambia la probabilidad suavizada como maximo 0.033 en toda la muestra (umbral 0.05).

**Desviaciones tipicas por regimen y correlaciones en estres**

| Serie | sd calma | sd estres | ratio |
|---|---|---|---|
| r_NASDAQCOM | 0.883 | 2.367 | 2.68 |
| d_VIXCLS | 0.831 | 2.841 | 3.42 |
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
| ESS de sigma_T | 1560.2 |
| ESS minimo de phi | 35.2 |
| fiabilidad de p(estres) | ok |

El ESS que decide es el de sigma_T, que es la cantidad de la que sale p(estres). El bloque de parametros (mu, phi, sigma_h^2) mezcla peor porque phi y sigma_h^2 estan fuertemente correlacionados a posteriori (marginal, entre barridos) con persistencia alta.

**ESS(phi)=35.2, por debajo de 400 (Vehtari et al. 2021) — limitacion CARACTERIZADA, no abierta** (auditoria 2026-08-22 a 2026-08-30, ver docstring de models/bvarsv.py: cuatro intentos de correccion probados y revertidos, mecanismo identificado, palancas restantes fuera de alcance por costo y sin justificacion -phi no alimenta ninguna decision del sistema). **Guardarraiz de publicacion: se publica la media posterior de phi, NO su intervalo de credibilidad** (tabla de abajo).


**Volatilidad actual**

| Medida | Valor |
|---|---|
| sigma_T (media posterior) | 1.720 |
| sd posterior de sigma_T | 0.512 |
| IC 90% de sigma_T | [1.01, 2.65] |
| mediana de la trayectoria | 1.299 |
| cociente sigma_T / mediana | 1.32 |
| P(sigma_T > q90) +/- MCSE | 0.295 +/- 0.007 |

**Proceso de log-volatilidad por ecuacion** (solo media posterior de phi -sin IC, ver guardarraiz arriba)

| Serie | phi (persistencia, media) | sigma_h^2 | ESS de phi |
|---|---|---|---|
| r_BTCUSDT | 0.839 | 0.138 | 35 |
| r_NASDAQ100 | 0.964 | 0.042 | 139 |
| d_DGS10 | 0.961 | 0.015 | 95 |

En datos financieros reales phi debe salir entre 0.9 y 0.99. Cerca de cero significa que la cadena no ha convergido o que no hay agrupamiento de volatilidad.

---

## cDCC — correlacion dinamica

cDCC (Aielli 2013) sobre `r_BTCUSDT`, `r_NASDAQ100`, `d_BAMLH0A0HYM2`. `pctl_corr` es un **rango percentil, NO una probabilidad**: dice en que parte de su propia historia cae la correlacion promedio de hoy.

| Diagnostico | Valor |
|---|---|
| pctl_corr (hoy) | 0.686 |
| rho_avg (hoy) | -0.150 |
| rho_avg (mediana historica) | -0.162 |
| persistencia_dcc (a+b) | 0.559 |
| convergio | si |
**Correlacion condicional de hoy, por par**

| Par | rho_hoy |
|---|---|
| r_BTCUSDT / r_NASDAQ100 | 0.285 |
| r_BTCUSDT / d_BAMLH0A0HYM2 | -0.192 |
| r_NASDAQ100 / d_BAMLH0A0HYM2 | -0.544 |

---

## GARCH-t — cola condicional por posicion

GARCH(1,1)-t (MLE conjunta de nu) por posicion de config/portfolio.yaml. SPYB/SMHB usan el proxy del subyacente (SPY/SMH via Yahoo, src/collect_yahoo.py): sus propias series (46/24 obs) no llegan al minimo de 250. Por debajo de 250 obs, el modelo se niega a reportar nu ("historia insuficiente") en vez de dar un numero poco fiable — ver models/garch_evt.py.

| Posicion | n_obs | nu | categoria | hoy_percentil | VaR99 (sigma) |
|---|---|---|---|---|---|
| BTC | 1105 | 4.18 | cola pesada | 0.696 | 2.64 |
| ETH | 1105 | 3.76 | cola pesada | 0.652 | 2.66 |
| BNSOL | 1105 | 6.59 | cola pesada | 0.556 | 2.55 |
| BNB | 1105 | 3.99 | cola pesada | 0.726 | 2.65 |
| PAXG | 1105 | 3.64 | cola pesada | 0.916 | 2.66 |
| SPYB | 8525 | 6.42 | cola pesada | 0.563 | 2.55 |
| SMHB | 6670 | 9.32 | cola pesada | 0.767 | 2.48 |

`hoy_percentil` es donde cae el retorno de HOY en la distribucion t ajustada (0.5=mediana, cerca de 0 o 1=movimiento extremo). `nu` por encima de ~10 se reporta como categoria ("cola moderada o gaussiana"), no como numero puntual -la informacion de Fisher sobre nu decae ahi y el valor exacto deja de ser fiable, aunque el VaR/ES que se deriva de el casi no cambia en esa zona.

---

## Indices de referencia (lectura directa, no votan)

Construidos por bancos centrales o academicos sobre decenas o cientos de series primarias. No entran en ningun modelo de este brief ni cuentan rodaje: se leen tal cual.

**Semanales** (cambio vs. ~7 dias antes)

| Indice | Fecha | Valor | Percentil hist. | Cambio 7d | N obs |
|---|---|---|---|---|---|
| NFCI | 2026-12-04 | -0.422 | 47% | 0.001 | 2918 |
| ANFCI | 2026-12-04 | -0.455 | 44% | 0.001 | 2918 |
| STLFSI4 | 2026-12-04 | -0.452 | 31% | -0.310 | 1719 |
| CISS (BCE) | 2026-12-10 | 0.016 | 18% | -0.015 | 7298 |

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
- **MS-VAR (largo)**: EM (Hamilton-Kim), identificado: dispersion entre arranques 0.00%, |Sigma| ratio 386.3x, duracion 6.3d. Vota con histeresis de 2d sobre p>0.5 -ver 'REGLA DE HISTERESIS' en models/msvar.py (validado: RCM=17.39, alineacion 6/6 episodios de estres historicos, sensibilidad de A 0.033<0.05). p_suavizada de hoy=1.0000, confirmado_estres_hoy=si (2d consecutivos).
- **BVAR-SV**: P(sigma_T > q90 de su propia trayectoria); nula=0.10. sigma_T=1.72 vs mediana 1.30, persistencia phi=0.84
- **cDCC**: pctl_corr=0.686 (rango percentil, NO probabilidad); rho_hoy(pares)=[0.29, -0.19, -0.54], persistencia_dcc=0.559
- **GARCH-t**: p_stress = extremeza de dos colas de BTC (|2*hoy_percentil-1|); hoy_percentil BTC=0.696; proxies: SPYB<-SPY, SMHB<-SMH

---
Los modelos no emiten senal de compra ni de venta. Estiman el estado latente de las variables que ya se vigilan. La decision sigue gobernada por los cinco gatillos de las instrucciones del proyecto.
