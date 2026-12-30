# EIGRP: vecindad, métrica y convergencia

Cuatro routers con EIGRP 100 para estudiar cómo elige rutas y cuánto tarda en recuperarse de una falla. Laboratorio de Enrutamiento y Direccionamiento (junio de 2026).

## Topología

```mermaid
flowchart LR
  R1 ---|10.0.12.0/30| R2
  R1 ---|10.0.13.0/30| R3
  R2 ---|10.0.23.0/30| R3
  R2 ---|10.0.24.0/30| R4
  R4 --- L[4 redes LAN<br/>10.10.0.0/22]
```

## Qué se configuró

- Direccionamiento con VLSM: enlaces /30 y redes LAN simuladas con interfaces loopback.
- Sumarización de cuatro redes de R4 en 10.10.0.0/22.
- Interfaces pasivas y autenticación MD5.
- Diagnóstico de una vecindad que no se formaba por valores K diferentes.

## Resultados medidos

| Escenario | Paquetes perdidos | Tiempo de recuperación |
|---|---|---|
| Con ruta de respaldo (feasible successor) | 1 de 3467 | Menos de 100 ms |
| Sin ruta de respaldo | 7 de 20 | Unos 7 s |

## Verificación

```
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
```

La configuración guardada tiene la autenticación MD5 en R1 y R4, pero no en R2 ni R3. Para que se formen esas vecindades, hay que activarla también en el otro extremo de cada enlace o quitarla.

## Configuraciones

Están en la carpeta [configuraciones](configuraciones/), un archivo por equipo. Las claves y los usuarios se reemplazaron por `<CLAVE>` y `<USUARIO>`.
