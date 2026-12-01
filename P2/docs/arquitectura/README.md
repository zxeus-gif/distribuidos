# Arquitectura — mesa de ayuda con tickets y notificaciones

Equipo 5 · Sistemas Distribuidos · 7CV1. Fuente: [F1 de Erick](https://github.com/erickvladd/SD/blob/main/proytecto/docs/F1-arquitectura.md).

## Piloto seleccionado
```mermaid
flowchart TD
 U["Estudiante / docente / soporte"] -->|HTTPS| W
 subgraph VM["Lightsail Linux · 1 GB · us-east-1"]
 W["Caddy"] --> A["FastAPI"]
 A --> D[("PostgreSQL · tickets, historial, avisos")]
 end
 D -. respaldo futuro .-> S["S3 · opcional"]
```

Caddy, API y PostgreSQL están en serie funcional pero comparten una sola VM; no son tres servicios de AWS independientes. La pérdida de esa VM afecta a todos. No hay balanceador externo ni almacenamiento de objetos en el piloto. El DNS/dominio y los respaldos requieren configuración; el costo cotizado no los incluye.

## Evolución propuesta (no desplegada)
```mermaid
flowchart TD
 U["Usuarios"] --> B["Entrada HTTPS / balanceador"]
 B --> A1["Caddy + FastAPI · AZ1"]
 B --> A2["Caddy + FastAPI · AZ2"]
 A1 --> D[("PostgreSQL gestionado · Multi-AZ")]
 A2 --> D
 D -. copia asíncrona .-> S["S3 Standard · respaldo / adjuntos futuros"]
```
Las dos instancias son alternativas en paralelo; la entrada y la base son dependencias en serie. S3 no interviene en el flujo crítico de consulta de folios. Los valores contractuales de las capas de cómputo y base se calculan en el reporte; el balanceador necesita su propio SLA confirmado antes de prometer el compuesto completo.