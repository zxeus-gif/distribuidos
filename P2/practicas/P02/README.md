# Práctica 2 — Análisis de SLA y diseño de SLOs

**IPN · ESCOM · Sistemas Distribuidos · Grupo 7CV1 · Equipo 5**  
**Proyecto:** Mesa de ayuda con tickets y notificaciones.  
**Integrantes identificados:** Roberto de Asis Pérez Ángeles (zxeus-gif) y Erick Vladimir Solís Alcántara (erickvladd).  
**Actualización documental:** 1 de diciembre de 2026. Reconstrucción basada en F1 y F2 del repositorio compartido; no equivale a una entrega o sesión realizada el 15 de septiembre.

## 1. Introducción y objetivo
El proyecto permite a estudiantes y docentes registrar incidencias de laboratorio, consultar un folio y recibir un aviso cuando soporte resuelve el caso. Se estudian los acuerdos de infraestructura, la disponibilidad de sus dependencias y los objetivos internos que representan la experiencia del solicitante. Un SLA es un compromiso contractual con posibles créditos; un SLI es la medición; un SLO es la meta interna; el presupuesto de error es el margen de falla aceptado.

## 2. Arquitectura y costos de la práctica 1
El equipo eligió AWS Lightsail Linux, 1 GB RAM, Norte de Virginia (us-east-1), con Caddy, FastAPI y PostgreSQL en una sola máquina. La [F1](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F1-arquitectura.md) y la [cotización P1](https://github.com/erickvladd/SD/blob/main/proytecto/docs/costos/P1-Mesa-de-Ayuda.csv) fijan USD 6.862 por 730 h, antes de créditos. El aviso presupuestal es USD 5. El correo y los adjuntos están fuera del alcance inicial. [Diagrama de arquitectura](../../docs/arquitectura/README.md).

## 3. B1 — Anatomía del SLA
Consulta de contratos oficiales: 01/12/2026. El SLA de Lightsail es el pertinente al piloto; RDS y S3 son alternativas estudiadas para cubrir las tres categorías requeridas, no servicios contratados ni instalados.

| Integrante / asignación | Servicio y fecha de versión | Compromiso | Inactividad y periodo | Exclusiones | Créditos | Reclamación | Min/30 días |
|---|---|---|---|---|---|---|---|
| Roberto (análisis preparado con IA) | [Lightsail instancia y bloques](https://aws.amazon.com/lightsail/sla-lightsail-instances-and-block-storage/), 20/05/2022 | Instancia 99.5 %, volumen 99.9 %, regional multi-AZ 99.99 % | Instancia sin conectividad externa; volumen sin E/S con solicitudes pendientes; regional si todas las instancias de las AZ implicadas pierden conectividad. Minutos del ciclo mensual. | Fuerza mayor/red externa; acciones u omisiones del cliente; software/equipo propio o de terceros; incumplir límites o guías; suspensión contractual. | Desde 99 % hasta debajo del objetivo: 10 %; 95–<99 %: 30 %; <95 %: 100 %. | AWS Support antes de acabar el segundo ciclo posterior, asunto Amazon Lightsail SLA Credit Request, fechas, horas, IDs, ciclo, región y logs depurados. | 216; 43.2; 4.32 |
| Por confirmar (análisis complementario) | [RDS PostgreSQL](https://aws.amazon.com/rds/sla/), 22/01/2024 | Single-AZ 99.5 %, Multi-AZ 99.95 % | Fallan todas las solicitudes de conexión durante un minuto; ciclo mensual. | Fuerza mayor/red externa; acciones propias; clases Micro o similares; sobrecarga; software del motor; I/O insuficiente. | 99 % hasta debajo del objetivo: 10 %; 95–<99 %: 25 %; <95 %: 100 %. | AWS Support antes de acabar el segundo ciclo posterior; asunto según tipo de reclamo RDS, fechas, horas, IDs de DB, región y logs. | 216; 21.6 |
| Por confirmar (análisis complementario) | [S3](https://aws.amazon.com/s3/sla/), 28/11/2023 | Standard 99.9 %; Standard-IA y otras clases del segundo grupo 99.0 % | Promedio de tasas de error por intervalos de 5 min; se cuentan errores internos del servicio; intervalos sin peticiones cuentan como cero errores. Ciclo mensual. | Fuerza mayor/red externa; acciones u omisiones propias; equipo/software propio; suspensión contractual. | Standard: 99–<99.9 %: 10 %; 95–<99 %: 25 %; <95 %: 100 %. Segundo grupo: 98–<99 %: 10 %; 95–<98 %: 25 %; <95 %: 100 %. | AWS Support antes de acabar el segundo ciclo posterior, asunto SLA Credit Request, ciclo, región, fechas, horas y logs depurados. | 43.2 y 432 equivalentes |

Las definiciones anteriores son paráfrasis en español; se conserva el enlace al contrato para el texto exacto. En los tres contratos el crédito es, salvo excepción en el acuerdo, el remedio exclusivo; normalmente se aplica a pagos futuros y debe superar USD 1. No se pueden acumular reclamos individual y regional sobre el mismo recurso. No se identifica un porcentaje diferenciado para Querétaro en estos contratos de AWS; esto no implica disponibilidad de cada producto en México.

**Cálculo de minutos:** 30 × 24 × 60 = 43 200; (1 − SLA decimal) × 43 200. Con 99.0 % sobre USD 100: Lightsail instancia, volumen o regional = USD 10; RDS = USD 10; S3 Standard = USD 10, S3 Standard-IA = USD 0 (alcanza el objetivo). Para S3 los minutos son equivalentes, no una medición literal de caída.

## 4. B2 — Disponibilidad compuesta
El piloto tiene una sola dependencia de infraestructura cuantificada: Lightsail 99.5 %. Caddy, FastAPI y PostgreSQL comparten su dominio de falla; multiplicar tres veces el SLA de la misma VM sería incorrecto. El 99.5 % representa referencia de infraestructura y no garantía de la aplicación. Los fallos propios pueden reducirla.

Para comparar una evolución con persistencia independiente se usa Lightsail + RDS, primero individuales y después redundantes. Se aplica A = producto de las disponibilidades de capas en serie bajo el modelo simplificado de independencia. En paralelo ideal A = 1 − (1 − a1)(1 − a2), pero para el escenario contractual se usa el compromiso multi-AZ publicado, que es más prudente.

| Componente | Piloto | Alternativa individual | Alternativa redundante | Relación y costo |
|---|---|---|---|---|
| DNS | Sin servicio externo cotizado | No cuantificado | No cuantificado | Entrada; requiere cotización si se contrata |
| Balanceador | Caddy en la VM | Caddy en VM | Balanceador por añadir | USD 18/mes Lightsail, SLA propio no verificado; fuera del producto parcial |
| Cómputo | 99.5 % | 99.5 % | 99.99 % | 2 AZ en paralelo; +USD 6.862/mes de segunda VM según P1 |
| Base | PostgreSQL local, misma VM | RDS 99.5 % | RDS 99.95 % | Serie; RDS requiere nueva cotización |
| Objetos | No aplicable | S3 Standard 99.9 % opcional | S3 Standard 99.9 % opcional | Respaldo asíncrono, fuera del recorrido crítico |
| Compuesto de infraestructura cuantificado | 99.5 % | 99.00250 % | 99.94001 % | Sin DNS/balanceador externo, no garantía integral |
| Minutos equivalentes | 216 | 430.92 | 25.92 | Ventana de 30 días |

Individual: 0.995 × 0.995 = 0.99002500. Redundante: 0.9999 × 0.9995 = 0.99940005. Si en una fase futura se exigiera S3 en cada operación, el producto parcial sería 98.90350 % y 99.84006 % respectivamente. [Cálculos reproducibles CSV](../../evidencias/P02/calculos_disponibilidad.csv).

Eslabón débil del piloto: la VM única (memoria y base compartidas). Una segunda VM y el balanceador implicarían +USD 24.862 al mes antes de separar datos; no mejoran el servicio completo si PostgreSQL sigue siendo un punto único. Una opción de base gestionada comparable es Lightsail PostgreSQL HA 2 GB cifrada, USD 60/mes según [precios oficiales](https://aws.amazon.com/lightsail/pricing/); su SLA HA es [99.95 %](https://aws.amazon.com/lightsail/sla-lightsail-managed-databases/) si cumple condiciones, evitando la clase 1 GB excluida. Dos VM + balanceador + esa base sumarían USD 91.724/mes estimados (incremento USD 84.862 frente al piloto); no es cotización de RDS ni incluye otros consumos. Se mantiene el piloto de USD 6.862 por presupuesto. Los costos de RDS y DNS deben confirmarse en calculadora antes de migrar.

## 5. B3 — SLI, SLO y presupuesto
Se adoptan los objetivos de [F2 del equipo](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F2-sla-slo.md) y se extienden a 30 días móviles. El 99 % de consulta deja margen frente a 99.5 % de infraestructura.

| SLO | SLI | Punto | Ventana | Meta | Presupuesto equivalente | Alertas 50/100 % | Herramienta |
|---|---|---|---|---|---|---|---|
| Disponibilidad | HTTP 200 y folio correcto / consultas válidas iniciadas | Cliente externo | 30 d | ≥99 % | 432 min | 216/432 | Python, logs API, monitor externo |
| Latencia p95 | Minutos válidos con p95 ≤500 ms / minutos válidos con tráfico | Cliente externo | 30 d | p95 ≤500 ms; ≥95 % de minutos (propuesta mensual) | 2160 min | 1080/2160 | Python, métricas Lightsail |
| Dominio | Avisos correctos ≤5 s / resoluciones confirmadas | Cliente y bandeja | 30 d | ≥99 % | 432 min | 216/432 | Python, PostgreSQL y logs |

Presupuesto real de los SLI de eventos: 1 % del número de eventos válidos, no minutos reales de caída. Para latencia el 5 % se aplica a minutos válidos con tráfico. Los minutos de la tabla son equivalencias de 43 200 min. [Documento SLO completo, política y protocolo](../../docs/slo.md). Las pruebas no se han ejecutado.

## 6. B4 — Cláusula de SLA propuesta (ejercicio académico)
La mesa de ayuda ofrecería un compromiso externo de 98.5 % mensual para la consulta autenticada de folios. Se consideraría minuto de indisponibilidad aquel con fallas completas de las consultas sintéticas válidas (folio incorrecto, timeout o error atribuible al sistema), corroborado con registros externos y de API. Se calcularía (minutos elegibles − minutos no disponibles) / minutos elegibles × 100, excluyendo mantenimiento semanal anunciado de hasta 60 min, fallas de red o credenciales del cliente y fuerza mayor. El monitoreo continuo con intervalo de un minuto sería necesario para aplicar esta definición contractual; el monitor gratuito de 5 min es apoyo, no evidencia de todos los minutos.

Si existiera una cuota mensual del servicio, se propondrían créditos de 10 % entre 97.5 y <98.5 %, 25 % entre 95 y <97.5 % y 50 % por debajo de 95 %, limitados a lo pagado. El solicitante tendría 30 días naturales para reportar folio, fechas, duración e impacto; el equipo contrastaría registros sin credenciales. Como el piloto no cobra una cuota ni ofrece un contrato comercial, estos créditos son hipotéticos. El objetivo interno de 99 % es más exigente numéricamente para dejar margen; la métrica contractual por minutos y la interna por eventos deben medirse por separado.

## 7. Preguntas de análisis
**1. Falla no cubierta.** Si FastAPI tiene un error que devuelve 500 al consultar folios, Lightsail puede conservar conectividad externa y cumplir su contrato. El equipo es responsable del código y la configuración; el SLI de consultas válidas detectaría el error.

**2. Ocho horas de caída.** En 30 días, A = 1 − 480/43200 = 98.8889 %. Si toda la caída califica según el SLA de la instancia, el escalón es 30 % sobre USD 6.862: USD 2.0586, aproximadamente USD 2.06, sujeto a facturación real y validación. El servicio es académico, sin ventas documentadas; como ejemplo explícitamente supuesto, 10 reportes demorados × 15 min de trabajo duplicado = 2.5 horas × USD 5/h = USD 12.50 de costo operativo. El crédito no cubre el impacto real ni fallas propias.

**3. Residencia en México y 99.99 %.** Con el dato de la guía de Compute Engine México (99.95 % multizona), dos sistemas completos e independientes con 99.95 % cada uno darían 1 − (0.0005)^2 = 99.999975 % idealmente. Se necesitarían dominios de falla realmente independientes dentro de México, conmutación, base replicada y entrada sin punto único. Dos zonas de una región no equivalen automáticamente a dos regiones independientes ni garantizan ese resultado; se debe validar residencia y SLA de cada servicio. Si cada pila completa costara C al mes, el mínimo sería 2C más conectividad, replicación y conmutación; no hay una cotización de GCP México en P1, por lo que no se puede afirmar una cifra real. Como referencia únicamente aritmética, dos pilotos de USD 6.862 serían USD 13.724 sin esos adicionales; no es precio ni solución de GCP.

**4. Techo de disponibilidad.** El compuesto representa una referencia de planificación, no un límite físico del uptime real: no conviene prometer más que los compromisos de dependencias sin compensar el riesgo. Dos cambios: agregar segunda VM y balanceador (+USD 24.862) y migrar PostgreSQL a Lightsail HA 2 GB (+USD 60). El cálculo parcial pasa de una VM de 99.5 % a 99.940005 % para cómputo multi-AZ y base HA; falta confirmar entrada, DNS y pruebas de failover. No se propone 99.99 % de SLO en el piloto.

**5. Incidente real.** El [informe oficial de AWS del 19–20 de octubre de 2025](https://aws.amazon.com/message/101925/) describe fallas de resolución DNS de DynamoDB en us-east-1 y efectos posteriores en EC2 y otros servicios. La fase inicial de errores de DynamoDB duró de 23:48 a 02:40 PDT (172 min). No demuestra que nuestra instancia Lightsail perdiera conectividad ni que un cliente recibiera crédito. Si durante esos 172 min nuestro servicio hubiera estado completamente indisponible, el monitor externo de consultas habría sido el primero en advertirlo y consumiría 172/432 = 39.81 % del presupuesto temporal equivalente; para el SLI real se cuentan intentos fallidos. La cobertura contractual requiere logs del recurso afectado.

**6. Consumo del 80 %.** Con 345.6 min equivalentes consumidos del SLO de consulta, quedarían 86.4 min. Se pospone el despliegue de la función no esencial del viernes, se investigan causas y se atienden cambios de confiabilidad. Al 100 % se congela el desarrollo de nuevas funciones hasta recuperar el 25 % del presupuesto.

## 8. Lista de verificación
- [x] Tres categorías de SLA con URL y fecha de consulta.
- [x] Arquitectura, escenarios y cálculo reproducible.
- [x] Tres SLO, presupuesto, alertas y política; enlace a Fase 2.
- [x] Cláusula, seis respuestas, conclusiones, referencias y uso de IA.
- [ ] Capturas oficiales de encabezados de SLA con título, fecha y proveedor.
- [ ] Confirmar asignación y commit personal de cada integrante.
- [ ] Cotización específica de redundancia RDS/GCP México y SLA de entrada si se decide migrar.
- [ ] Monitor de 24 h (bonus opcional) y pruebas reales; no realizados.
- [x] Bitácora reconstruida, no presentada como registro contemporáneo.

## 9. Conclusión
El piloto mantiene un costo bajo, pero concentra los fallos en una instancia única. Los objetivos del equipo permiten evaluar consultas, latencia y avisos desde el cliente, sin confundir disponibilidad de infraestructura con funcionamiento del sistema. La redundancia requiere separar los datos y comprobar costos y conmutación antes de elevar metas. Los créditos contractuales son limitados; monitorear y mantener el presupuesto de error resulta más útil para prevenir interrupciones.

## 10. Referencias
- [AWS Lightsail SLA, 20/05/2022](https://aws.amazon.com/lightsail/sla-lightsail-instances-and-block-storage/).
- [AWS RDS SLA, 22/01/2024](https://aws.amazon.com/rds/sla/).
- [AWS S3 SLA, 28/11/2023](https://aws.amazon.com/s3/sla/).
- [AWS Lightsail Managed Databases SLA](https://aws.amazon.com/lightsail/sla-lightsail-managed-databases/) y [precios](https://aws.amazon.com/lightsail/pricing/).
- [AWS informe de incidente de octubre de 2025](https://aws.amazon.com/message/101925/).
- [Google Compute Engine SLA](https://cloud.google.com/compute/sla), dato de México según guía de práctica.
- [F1 arquitectura](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F1-arquitectura.md), [F2 niveles de servicio](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F2-sla-slo.md), [P1 estimación](https://github.com/erickvladd/SD/blob/main/proytecto/docs/costos/P1-Mesa-de-Ayuda.csv).
- Guía Práctica 2, Sistemas Distribuidos 7CV1, ESCOM-IPN, septiembre de 2026.
Consulta de enlaces y documentación AWS: 1/12/2026.

## 11. Uso de IA y contribuciones
Se utilizó ChatGPT para comparar la guía con la documentación del equipo, preparar el análisis de contratos, revisar cálculos y redactar la actualización. El equipo debe validar las cifras, las asignaciones y explicar cada indicador. No se inventaron capturas, pruebas, fechas de ejecución ni autores.

| Integrante | Contribución documentada / pendiente | Commit |
|---|---|---|
| Roberto (zxeus-gif) | Actualización de P2, análisis Lightsail y comparación RDS/S3 con apoyo de IA; validar personalmente | Historial de este repositorio |
| Erick (erickvladd) | Documentación F1 y F2 de referencia; análisis SLA individual por confirmar | Historial de erickvladd/SD |
| Otros integrantes | No identificados; asignación y aportes por confirmar | Pendiente |
