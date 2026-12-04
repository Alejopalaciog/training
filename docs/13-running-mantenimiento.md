# 13 · Running de mantenimiento (3 días/semana)

**Sin fecha de carrera. Sin curva de progresión.** Es una plantilla semanal que se repite indefinidamente — el objetivo es no perder la base aeróbica y el trabajo de umbral que ya construiste, con el mínimo de estructura necesaria. Cuando decidas arrancar un bloque específico otra vez (retomar el [ultra](11-plan-ultra-50k.md), otra maratón, lo que sea), este documento se pausa y se usa el plan correspondiente.

Partes de un punto más bajo que el pico del bloque de ultra: las últimas semanas fueron de running reducido por la preparación del torneo de jiujitsu. Este plan arranca conservador a propósito.

## La plantilla semanal

Los 3 días no tienen que caer en fechas fijas — acomódalos a tu semana. La única regla de orden: **no pongas la calidad y el largo en días seguidos** si lo puedes evitar; deja al menos un día de por medio.

| Día | Qué | Duración | Sensación |
|---|---|---|---|
| **Calidad** | Rota cada semana (ver abajo) | ~35-40 min total | El único día duro de la semana |
| **Zona 2** | Continuo, sin estructura | 35-45 min | Ritmo de conversación, sin excepciones |
| **Largo** | Continuo, ritmo fácil | 70-90 min | Fácil todo el tiempo — no es un día para probar ritmo |

**Por qué un solo día duro:** es el mismo principio de polarización que identificamos como la causa de fondo de tu maratón — todo al mismo ritmo no genera ningún estímulo claro. Para mantenimiento, con un día de calidad alcanza; no estás construyendo hacia una fecha, solo evitando perder lo ganado.

**Zonas de referencia** (las mismas ya calculadas antes, sin necesidad de un test nuevo): Z2 fácil = 134-148 ppm. Si en algún momento quieres afinarlas, el protocolo del test de 30 minutos está en el documento 02.

## El día de calidad — rotación de 4 semanas

Se repite en ciclo: semana 1 umbral, semana 2 fartlek, semana 3 cuestas, semana 4 intervalos suaves, y vuelve a empezar. Todas calientan 15 min fácil y enfrían 10 min fácil.

| Semana | Sesión | Sensación |
|---|---|---|
| **1 · Umbral** | 3×8' a ritmo umbral / 2' trote | "Cómodamente duro" — podrías sostenerlo ~1 h si te obligaran |
| **2 · Fartlek** | 6×2' fuerte / 2' suave, libre, por sensación | Variable, sin cronómetro estricto |
| **3 · Cuestas** | 8-10×45" subida fuerte / bajada trotando muy suave | Fuerza de bajo impacto — clave para tu tibial posterior |
| **4 · Intervalos suaves** | 5×2' moderadamente fuerte / 2' trote | Duro pero controlado, no es un test — no hay pico que perseguir |

Es deliberadamente menos intenso que el bloque de calidad de un plan de carrera: aquí no hay fecha que exija llegar a un pico, así que no tiene sentido asumir el riesgo de un esfuerzo máximo.

## Prevención — esto no se pausa nunca

El trabajo de sóleo y tibial posterior (documento 03) se mantiene como hábito fijo, independiente de cualquier fase: elevación de talón sentado, talón de pie a una pierna, tibial anterior. Dos veces por semana alcanza para sostener la adaptación, por ejemplo después del día de Zona 2 y después del largo.

## Si quieres subir el volumen

No hace falta, pero si te sientes bien después de 3-4 semanas sin ninguna molestia:
- Sube el largo 10 min cada vez, no más seguido que cada 3-4 semanas.
- Tope razonable para mantenimiento: ~110-120 min de largo. Pasar de ahí ya es construir hacia algo, no mantener — en ese punto, mejor pensar en arrancar un bloque específico de verdad.

## Semáforo de molestias

Mismo protocolo del documento 06: verde sigue, amarillo quita la calidad de esa semana, rojo para y evalúa. Con tu historial, cualquier molestia en el tibial posterior se trata con el margen de siempre, no "a ver si aguanta".

## Cuándo salir de este plan

Cuando decidas retomar el ultra, el calendario ya está listo para recalcularse desde la fecha que elijas:

```bash
python3 scripts/generar_plan_ultra.py --carrera AAAA-MM-DD
```

Mientras tanto, esta plantilla de 3 días es la que corres, sin fecha de cierre.
