# Auditoría y disponibilidad · Plataforma de teórica (Autoescuela Faro)

**Auditor/a:** Alfonso Roman Alconchel  
**Alcance:** `lb1` (10.80.1.11 / 198.18.80.11), `lb2` (10.80.1.12 / 198.18.80.12), `test1` (10.80.1.31), `test2` (10.80.1.32) y la IP virtual `198.18.80.100` (`teorica.faro.test`). Escaneo completo de los 65.535 puertos TCP (`nmap -sV -p-`) desde la red interna (`auditor`) y desde Internet (`calle`).

## Inventario de puertos

### Desde la red de servidores (`auditor`)

| Máquina | IP interna | Puerto | Protocolo | Servicio / Versión |
|---|---|---:|---|---|
| lb1 | 10.80.1.11 | 80 | TCP | HAProxy http proxy 2.0.0 or later |
| lb1 | 10.80.1.11 | 8404 | TCP | HAProxy http proxy (panel `/estadisticas`) |
| lb2 | 10.80.1.12 | 80 | TCP | HAProxy http proxy 2.0.0 or later |
| lb2 | 10.80.1.12 | 8404 | TCP | HAProxy http proxy (panel `/estadisticas`) |
| test1 | 10.80.1.31 | 80 | TCP | nginx |
| test2 | 10.80.1.32 | 80 | TCP | nginx |

### Desde Internet (`calle` hacia `198.18.80.100`)

| Objetivo | IP pública | Puerto | Protocolo | Servicio / Versión |
|---|---|---:|---|---|
| teorica.faro.test (lb1 activo) | 198.18.80.100 | 80 | TCP | HAProxy http proxy 2.0.0 or later |
| teorica.faro.test (lb1 activo) | 198.18.80.100 | 8404 | TCP | HAProxy http proxy (panel `/estadisticas`) |

*(También se ven abiertos los puertos 80 y 8404 en las IPs físicas `198.18.80.11` y `198.18.80.12`).*

## Hallazgo

| ID | Máquina | Qué pasa | CVSS | Gravedad |
|---|---|---|:-:|---|
| H5 | 198.18.80.100 (lb1 y lb2) | El panel de estadísticas de HAProxy (puerto 8404) escucha en todas las interfaces y queda expuesto a Internet, permitiendo enumerar los nodos internos y probar contraseñas por fuerza bruta | 5.3 | Media |

## Recomendación

- H5: Vincular el frontend `estadisticas` solo a la IP interna (`bind 10.80.1.11:8404` / `10.80.1.12:8404`) o bloquear el puerto 8404 desde Internet en el cortafuegos.

## Disponibilidad de enero (31 días)

- **Minutos totales de enero:** 31 días × 24 horas × 60 minutos = **44.640 minutos**.
- **Tiempo parado en enero:**
  - 4 failovers (a ≈ 3,61 s cada uno según la fórmula VRRP con `advert_int = 1` y prioridad 100): 4 × 3,61 s = 14,44 s = **0,24 minutos**.
  - Avería del día 14 (caída simultánea de ambos nodos durante 2 horas): 2 × 60 = **120 minutos**.
  - **Total parado:** 120 + 0,24 = **120,24 minutos**.
- **Cálculo de disponibilidad:**
  (44.640 − 120,24) / 44.640 × 100 = 44.519,76 / 44.640 × 100 = **99,73%**
- **Cuántos nueves es:** **Dos nueves** (99%), ya que no llega al 99,9% (tres nueves).
- **Tiempo máximo permitido al mes para llegar a tres nueves (99,9%):** 44.640 × 0,001 = **44,64 minutos** (44 minutos y 38 segundos).
- **Qué pesa más en la cuenta:** La **avería de 2 horas (120 minutos)** cuando cayeron los dos nodos a la vez, que supone el **99,8 %** del tiempo total sin servicio (frente a los apenas 14,4 segundos de los cuatro failovers juntos).
