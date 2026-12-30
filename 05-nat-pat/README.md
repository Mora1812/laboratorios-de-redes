# NAT/PAT

Dos redes privadas que salen a la red pública compartiendo una sola dirección IP. Laboratorio de Enrutamiento y Direccionamiento (mayo de 2026).

## Topología

```mermaid
flowchart LR
  PC1[PC1<br/>192.168.10.0/24] --- R1
  PC2[PC2<br/>192.168.11.0/24] --- R1
  R1 ---|10.0.0.0/30| R2
  R2 --- PC3[PC3<br/>209.165.201.0/24]
  R2 --- PC4[PC4<br/>209.165.202.0/24]
```

## Qué se configuró

- Rutas estáticas entre los dos routers.
- Una lista de acceso con las dos redes privadas.
- Traducción con sobrecarga (PAT) en R2, que diferencia cada conexión por su puerto.

## Verificación

```
show ip nat translations
show ip nat statistics
```

## Configuraciones

Están en la carpeta [configuraciones](configuraciones/), un archivo por equipo. Las claves y los usuarios se reemplazaron por `<CLAVE>` y `<USUARIO>`.
