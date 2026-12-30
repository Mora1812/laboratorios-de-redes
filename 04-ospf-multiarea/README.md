# OSPF multiárea

Tres routers que reparten la red en un área central y dos áreas adicionales. Trabajo en equipo de cuatro personas para Enrutamiento y Direccionamiento (abril de 2026).

## Topología

```mermaid
flowchart LR
  PC1 --- R1
  R1 ---|Área 0, 10.0.0.0/24| R2
  R2 ---|Área 0, 10.1.0.0/24| R3
  R3 --- PC2
```

| Área | Red | Routers |
|---|---|---|
| 0 | 10.0.0.0/24 y 10.1.0.0/24 | R1, R2 y R3 |
| 1 | 192.168.1.0/24 | R1 |
| 2 | 172.16.0.0/24 | R3 |

R1 y R3 conectan su área con el área 0, así que trabajan como routers de borde de área (ABR).

## Verificación

```
show ip ospf neighbor
show ip route ospf
show ip ospf database
```

## Configuraciones

Están en la carpeta [configuraciones](configuraciones/), un archivo por equipo. Las claves y los usuarios se reemplazaron por `<CLAVE>` y `<USUARIO>`.
