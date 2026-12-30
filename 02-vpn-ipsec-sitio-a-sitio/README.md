# VPN IPsec sitio a sitio

Conexión cifrada entre una sede principal y una sucursal a través de un proveedor simulado. Parcial práctico de Seguridad en Redes (mayo de 2026).

## Topología

```mermaid
flowchart LR
  A[PC-HQ<br/>192.168.10.0/24] --- R1[R1-HQ]
  R1 ---|200.10.10.0/30| ISP[R-ISP]
  ISP ---|200.20.20.0/30| R3[R3-BR]
  R3 --- B[PC-BR<br/>192.168.30.0/24]
  R1 -. Túnel IPsec .- R3
```

## Qué se configuró

- Política ISAKMP, transform-set AES 256 con SHA y crypto map en las dos sedes.
- ACL 110 para definir qué tráfico se cifra.
- Acceso remoto solo por SSH y servidor web del router apagado.
- En un segundo escenario, acceso remoto con OpenVPN Access Server sobre Ubuntu. Ese servidor no está incluido aquí.

## Verificación

```
ping 192.168.30.10
show crypto isakmp sa
show crypto ipsec sa
show crypto map
```

Los primeros paquetes del ping se pierden mientras se negocia el túnel; después hay comunicación entre las dos redes privadas.

## Configuraciones

Están en la carpeta [configuraciones](configuraciones/), un archivo por equipo. Las claves y los usuarios se reemplazaron por `<CLAVE>` y `<USUARIO>`.
