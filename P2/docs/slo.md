# SLOs — Mesa de ayuda con tickets y notificaciones

Basado en [F2 del equipo](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F2-sla-slo.md). Piloto: AWS Lightsail, Caddy, FastAPI y PostgreSQL, us-east-1. Se mantienen las metas del equipo y se añade la ventana mensual que solicita la práctica.

Ventana móvil de 30 días (43 200 minutos). Se excluyen health checks y solicitudes deliberadamente inválidas o no autorizadas; los tiempos de espera, errores de red y respuestas incorrectas de operaciones válidas cuentan como fallas. Si no hay eventos válidos, registrar sin datos, no 100 %. Las metas son propuestas del piloto, no mediciones obtenidas.

Para indicadores por eventos: presupuesto real = fracción de error × N eventos válidos; minutos equivalentes = fracción × 43 200, solo para comparación didáctica. No convertir directamente fallas por petición en minutos de caída. Para ventanas de un minuto con tráfico, usar el número de minutos válidos observado.

Política común: al consumir 50 % del presupuesto, revisar logs, cambios y capacidad; al 80 %, posponer funciones no esenciales; al 100 %, congelar nuevas funcionalidades y permitir únicamente correcciones de confiabilidad y seguridad. Reanudar cuando quede al menos 25 % del presupuesto. El equipo registra incidentes y decide conjuntamente; responsable operativo propuesto: Roberto (por confirmar con el equipo). Revisión al cierre parcial y tras incidentes.

## SLO 1 — Disponibilidad de consulta de tickets
- Servicio: consulta de folio propio mediante la API.
- SLI: consultas válidas iniciadas que devuelven HTTP 200 y el folio correcto / total de consultas válidas iniciadas × 100.
- Implementación y punto de medición: cliente de prueba externo, log de cada intento (incluidos timeout de 5 s y errores de red), contraste con registros de FastAPI/Caddy. No basta contar solo peticiones que alcanzaron el servidor.
- Ventana: 30 días móviles. Objetivo: ≥99 %.
- Presupuesto: 1 % de consultas válidas; equivalente de 432 min. Alertas: 0.5 % y 1 % de fallas (216 y 432 min equivalentes).
- Verificación externa: monitor sintético sobre una URL pública propia cada 5 min; agregar prueba autenticada de folio ficticio sin guardar credenciales en el repo.
- Política, responsable y revisión: política común anterior.

## SLO 2 — Latencia de consulta
- Servicio: consulta de ticket propio.
- SLI: p95 de las consultas correctas desde envío hasta recibir el cuerpo completo, calculado ordenando las duraciones y tomando posición ceil(0.95 × N). Para presupuesto mensual, proporción de minutos válidos con tráfico cuyo p95 ≤500 ms.
- Implementación: registrar duraciones con reloj monotónico en cliente, calcular p95 por minuto; reportar por separado p95 global y tasa de éxito. Un minuto sin consultas correctas pero con intentos válidos es malo.
- Ventana: 30 días móviles. Objetivo de F2: p95 ≤500 ms; objetivo mensual adicional propuesto: ≥95 % de minutos válidos cumplen ese umbral.
- Presupuesto: 5 % de minutos válidos; máximo teórico de 2 160 min si todos los minutos son válidos. Alertas 50/100 %: 1 080/2 160 min equivalentes.
- Herramientas: script Python, registros Caddy/FastAPI, métricas Lightsail; no hay resultados aún.
- Política, responsable y revisión: política común anterior.

## SLO 3 — Notificación de resolución
- Servicio: aviso en la bandeja del solicitante correcto.
- SLI: resoluciones confirmadas cuyo aviso asociado al folio aparece en ≤5 s / total de resoluciones confirmadas × 100. Un aviso tardío, ausente o de otro usuario es malo. Los intentos de resolución fallidos se registran aparte.
- Implementación: cliente de prueba registra confirmación y sondea la bandeja cada 500 ms, con el mismo reloj monotónico; contrasta historial de PostgreSQL.
- Ventana: 30 días móviles. Objetivo: ≥99 %.
- Presupuesto: 1 % de resoluciones confirmadas (1 de 100); 432 min equivalentes. Alertas: 0.5 % / 1 % de eventos fallidos (216 / 432 min equivalentes).
- Herramienta: Python y logs de API y PostgreSQL.
- Política, responsable y revisión: política común anterior.

## Protocolo F2 (propuesto, no ejecutado)
1. Registrar commit, región y configuración; preparar 20 solicitantes y 100 tickets ficticios con agente autorizado.
2. Calentar 1 min (excluirlo); 20 clientes durante 10 min consultan folios propios, timeout 5 s, pausa 1 s entre peticiones.
3. Resolver un ticket cada 6 s, sondear aviso cada 500 ms hasta 5 s; concluir observación del último ticket.
4. Guardar CSV de intentos, estado, folio ficticio, duración y resultado; separar lecturas, resoluciones y avisos.
5. Calcular p95, tasa de acierto y avisos a tiempo; con menos de 100 resoluciones confirmadas repetir. No se afirma haber ejecutado la prueba.
