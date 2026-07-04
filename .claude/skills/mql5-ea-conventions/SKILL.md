---
name: mql5-ea-conventions
description: Convenciones de desarrollo de Expert Advisors (EAs) en MQL5 para las estrategias de trading de Jhonatan en MetaTrader 5 con broker Exness. Usar SIEMPRE que se escriba, revise, depure o modifique código MQL5, EAs, indicadores, o cualquier tarea relacionada con MetaTrader 5, BTCUSDm, XAUUSDm, estrategias MACD/StochRSI/ADX/DCA, o integración con Supabase desde MT5 — incluso si el usuario no menciona explícitamente estas convenciones.
---

# Convenciones de EAs MQL5 — Jhonatan

Reglas y lecciones acumuladas del desarrollo de las series SignalBridge, StochRSI_MACD_ADX_DCA (BTC) y MACD_DCA_Oro (XAU). Aplicar siempre al escribir o revisar código MQL5.

## Reglas absolutas (no negociables)

1. **NUNCA agregar stop loss ni trailing stops** — ni en el código, ni como sugerencia. Decisión deliberada del usuario tras verificar que causaban más pérdidas de las que evitaban. No recomendar SL bajo ninguna circunstancia salvo que el usuario lo pida explícitamente.
2. **Supabase es solo para reporte de estado** (equity, número de posiciones abiertas, precio) — NUNCA para señales de trading. Las entradas y salidas se calculan localmente con indicadores.
3. **Feedback directo y sin suavizar** sobre resultados de backtests, bugs y evaluaciones de estrategia.

## Entorno

- Broker: Exness. Símbolos: `BTCUSDm`, `XAUUSDm` (sufijo "m" obligatorio).
- VPS Contabo, Windows Server 2019, MT5.
- Backend: Supabase proyecto `fbdbswbggvjssbjrjobe`, tabla `signals` (BTC id=1, XAU id=2). Include: `ReportarPrecio_Supabase.mqh` con WebRequest PATCH throttled.
- Recordar habilitar la URL de Supabase en Herramientas > Opciones > Expert Advisors > WebRequest.

## Parámetros de indicadores (valores del usuario, no estándar)

- **MACD: 12/26/23** — el periodo de señal 23 es intencional (viene de su plataforma de gráficos). No "corregirlo" a 9.
- **StochRSI: 16-16-3-3**.
- **ADX: periodo 14**, con `InpUseDIFilter=true` — el filtro direccional +DI/-DI es crítico; su ausencia causó entradas en dirección contraria.

## Trampas conocidas de MQL5/MT5 (verificar siempre)

1. **Línea de señal MACD**: el iMACD nativo de MT5 usa SMA para la señal; la plataforma de gráficos del usuario usa EMA. Si las salidas no coinciden con el gráfico, calcular la señal manualmente con EMA sobre la línea MACD.
2. **Cruce fresco vs. estado de zona**: detectar cruces comparando barra anterior vs. actual (transición), no el estado absoluto (K>D). El estado de zona genera reentradas falsas.
3. **`GroupProfit()` después de cerrar**: calcular y guardar el P&L del grupo ANTES de enviar las órdenes de cierre; llamarlo después reporta ~0.
4. **Contador de toques**: no resetear el contador si el cierre falla; verificar el resultado de `PositionClose` antes de resetear estado.
5. **Cambio de timeframe en gráfico con EA vivo**: provoca reinicialización con magic number distinto y huérfana las posiciones. Advertir al usuario; nunca sugerir cambiar timeframe en un chart con EA activo.
6. **Entradas al cierre de vela, salidas a nivel de tick**: patrón establecido (MACD cruza al cierre → entrada; cruce opuesto en tick → salida). Usar detección de nueva barra (`iTime`) para entradas.

## Arquitectura DCA

- Máximo 3 posiciones por grupo (DCA).
- Gestión por grupo con magic number; cerrar el grupo completo en la señal de salida.
- Series de magic numbers en uso: BTC v10.x (20250041-44), XAU MACD+StochRSI (20250051-54), XAU MACD-only (20250061-64), StochRSI_MACD_ADX_DCA BTC (base 20260710). Al crear un EA nuevo, proponer una serie que no colisione.

## Estilo de código

- Inputs con prefijo `Inp` (ej. `InpUseDIFilter`).
- Comentarios y mensajes de `Print()` en español.
- Multi-timeframe: magic number distinto por timeframe cuando aplique (arquitectura 5M/15M/1H/1D heredada de SignalBridge).
- Entregar siempre el archivo .mq5 completo y compilable, no fragmentos, salvo que el usuario pida solo un parche.

## Al depurar

- Pedir o revisar los logs del diario de Expertos antes de asumir la causa.
- Verificar primero las trampas conocidas de la sección anterior — la mayoría de los bugs históricos cayeron ahí.
- Si el comportamiento en backtest difiere del gráfico, sospechar del mismatch SMA/EMA de la señal MACD antes que de la lógica de entrada.
