# Red empresarial segura TecnoRed

Red de una empresa ficticia con segmentación por áreas, una sede remota conectada por VPN y monitoreo de seguridad. Fue el proyecto final de Seguridad en Redes (junio de 2026), en equipo de dos personas. Mi parte fue el diseño de la red y la configuración de los dispositivos.

## Topología

```mermaid
flowchart LR
  R2[R2-REMOTO] ---|VPN IPsec, 10.0.0.0/30| R1[R1-CORE]
  REM[Sede remota<br/>192.168.100.0/24] --- R2
  R1 ---|Troncal 802.1Q| SW[SW1-CORE]
  SW --- A[VLAN 10 Administración]
  SW --- F[VLAN 20 Finanzas]
  SW --- T[VLAN 30 Soporte TI]
  SW --- I[VLAN 40 Invitados]
  SW --- S[VLAN 50 Servidores]
  SW --- M[VLAN 60 Monitoreo]
```

| VLAN | Uso | Red | Puerta de enlace |
|---|---|---|---|
| 10 | Administración | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finanzas | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Soporte TI | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Invitados | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servidores | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Monitoreo | 192.168.60.0/24 | 192.168.60.1 |

## Qué se configuró

- Enrutamiento entre VLAN con subinterfaces y DHCP para las VLAN 10 a 40.
- Una ACL que impide a los invitados entrar a las redes internas.
- NAT con sobrecarga para la salida a la red externa.
- VPN IPsec con AES y SHA entre las dos sedes.
- Monitoreo con Wazuh y simulación de un ataque de fuerza bruta por SSH.

## Verificación

```
show vlan brief
show ip dhcp binding
show access-lists
show ip nat translations
show crypto isakmp sa
```

En las pruebas, Administración llegó a los servidores, Invitados quedó sin acceso a Administración y el túnel VPN se activó con el tráfico desde la sede remota.

## Configuraciones

Están en la carpeta [configuraciones](configuraciones/), un archivo por equipo. Las claves y los usuarios se reemplazaron por `<CLAVE>` y `<USUARIO>`.
