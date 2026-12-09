# VPN sitio a sitio con IPsec (strongSwan) + DMZ + nftables

Laboratorio en VirtualBox que conecta dos sedes, **Matriz** y **Sucursal**, con un túnel **IPsec IKEv2** autenticado con **certificados X.509**. La Matriz publica un servidor web **Apache** en una **DMZ**, y los dos gateways filtran el tráfico con **nftables** (política `drop`) y hacen NAT para salir a Internet.

> Proyecto de la carrera de Ingeniería en TIC (especialidad Ciberseguridad), Instituto Tecnológico de Morelia.

> **Este repo tiene dos laboratorios:** el de aquí (Ubuntu, `ipsec.conf` y certificados) y el de la topología del profesor (Debian 13, `swanctl.conf` y PSK) en [`lab-debian13-swanctl/`](lab-debian13-swanctl/).

## Topología

Dos gateways (**SG1** Matriz y **SG2** Sucursal), una **DMZ** en la Matriz y un cliente **Windows 7** en cada LAN.

```
 ┌──────────────── MATRIZ ────────────────┐                ┌──────── SUCURSAL ────────┐
 │                                        │                │                          │
 │  ┌─ DMZ_MATRIZ 10.10.10.0/24 ─┐        │                │                          │
 │  │  Servidor Web (Apache)     │        │                │                          │
 │  │  10.10.10.1                │        │                │                          │
 │  └────────────┬───────────────┘        │                │                          │
 │               │ enp0s9 .254            │                │                          │
 │        ┌──────┴───────┐                │                │       ┌──────────────┐   │
 │        │     SG1      │ enp0s3         │ ══ túnel IPsec ══ enp0s3 │     SG2      │   │
 │        │   (Matriz)   │ DHCP           │   IKEv2 · ESP  │ DHCP  │  (Sucursal)  │   │
 │        └──────┬───────┘                │   AES-256      │       └──────┬───────┘   │
 │               │ enp0s8 .254            │                │              │ enp0s8 .254│
 │  ┌─ LAN_MATRIZ 10.10.20.0/24 ─┐        │                │ ┌─ LAN_SUCURSAL ───────┐ │
 │  │  Win7 Matriz  10.10.20.1   │        │                │ │ 10.20.10.0/24        │ │
 │  └────────────────────────────┘        │                │ │ Win7 Sucursal        │ │
 │                                        │                │ │ 10.20.10.1           │ │
 └────────────────────────────────────────┘                │ └──────────────────────┘ │
                                                           └──────────────────────────┘
```

## Direccionamiento

| Equipo | Interfaz | Adaptador VirtualBox | IP | Gateway |
|---|---|---|---|---|
| **SG1** | enp0s3 | Puente (WAN) | DHCP | del DHCP |
| | enp0s8 | Red interna `LAN_MATRIZ` | 10.10.20.254/24 | — |
| | enp0s9 | Red interna `DMZ_MATRIZ` | 10.10.10.254/24 | — |
| **SG2** | enp0s3 | Puente (WAN) | DHCP | del DHCP |
| | enp0s8 | Red interna `LAN_SUCURSAL` | 10.20.10.254/24 | — |
| **Servidor web** | enp0s3 | Red interna `DMZ_MATRIZ` | 10.10.10.1/24 | 10.10.10.254 |
| **Win7 Matriz** | — | Red interna `LAN_MATRIZ` | 10.10.20.1/24 | 10.10.20.254 |
| **Win7 Sucursal** | — | Red interna `LAN_SUCURSAL` | 10.20.10.1/24 | 10.20.10.254 |

Sistema de los gateways y del servidor: Ubuntu Server con Netplan, strongSwan 5.9.13 (backend clásico `ipsec.conf`).

## Decisión de diseño: WAN por DHCP

Los dos gateways toman la IP de la WAN por DHCP y SG2 encuentra a SG1 por nombre (`sg1.local`, mDNS). Es una **decisión de laboratorio**: el equipo se conecta a redes distintas (casa, escuela, hotspot) y así no hay que editar Netplan en cada cambio. En **producción** el gateway que recibe conexiones llevaría **IP pública fija** (o reserva DHCP) o un **nombre DNS/DDNS** real, no mDNS. Detalles en `docs/wan-dhcp.md`.

## Estructura del repositorio

```
sg1/          netplan, ipsec.conf, nftables.conf, ipsec.secrets.example
sg2/          netplan, ipsec.conf, nftables.conf, ipsec.secrets.example
server-web/   netplan del servidor de la DMZ
docs/
  certificados.md   creación de la CA y de los certificados de SG1/SG2
  verificacion.md   comandos de prueba y resultados obtenidos
  wan-dhcp.md       WAN por DHCP en los dos SG y cómo se encuentran
  windows7.md       IP estática y reglas de los dos clientes Win7
```

## Qué hace cada componente

| Componente | Función |
|---|---|
| **Netplan** | DHCP en la WAN de **ambos** gateways (SG2 encuentra a SG1 por el nombre `sg1.local`, ver `docs/wan-dhcp.md`); IPs fijas en LAN y DMZ. |
| **IP forwarding** | `net.ipv4.ip_forward=1` para que los SG enruten entre interfaces. |
| **strongSwan** | Túnel IKEv2 que protege `10.10.10.0/24, 10.10.20.0/24 ⇄ 10.20.10.0/24`. SG1 espera (`auto=add`, `right=%any`) y SG2 inicia (`auto=start`), así SG2 puede cambiar de IP sin tocar SG1. DPD cada 30 s reinicia el túnel si se cae. |
| **nftables** | Política `drop` en `input` y `forward`. Permite IKE (UDP 500/4500), ESP, ICMP y el tráfico entre sedes. NAT `masquerade` hacia Internet, **excepto** el tráfico hacia la otra sede, que tiene que conservar sus IPs para coincidir con la política IPsec. |
| **DNAT** | En SG1, el puerto 80 de la WAN se redirige a `10.10.10.1`, así el servidor web queda publicado sin exponer la DMZ completa. |
| **Apache** | Sirve la página en la DMZ. |

## Criptografía

| Fase | Algoritmos |
|---|---|
| IKE (SA de control) | AES-CBC-256 · HMAC-SHA2-256 · PRF-HMAC-SHA2-256 · DH MODP-2048 (grupo 14) |
| ESP (datos) | AES-CBC-256 · HMAC-SHA2-256-128 |
| Autenticación | Firma RSA con certificados emitidos por una CA propia (`CN=sg1`, `CN=sg2`) |

## Despliegue

En **cada gateway**:

```bash
# 1. Red
sudo cp 01-netcfg.yaml /etc/netplan/ && sudo netplan apply

# 2. Reenvío de paquetes
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ipforward.conf
sudo sysctl --system

# 3. Paquetes
sudo apt install strongswan strongswan-pki nftables tcpdump

# 4. Certificados: ver docs/certificados.md

# 5. VPN
sudo cp ipsec.conf /etc/ipsec.conf
sudo cp ipsec.secrets.example /etc/ipsec.secrets && sudo chmod 600 /etc/ipsec.secrets
sudo ipsec restart

# 6. Firewall
sudo cp nftables.conf /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf           # validar sintaxis
sudo systemctl enable --now nftables
```

En el **servidor web**:

```bash
sudo cp 01-netcfg.yaml /etc/netplan/ && sudo netplan apply
sudo apt install apache2 && sudo systemctl enable --now apache2
```

## Resultados

- Túnel **ESTABLISHED** con el CHILD_SA **INSTALLED, TUNNEL** y contadores de bytes aumentando.
- `tcpdump -i enp0s3 esp`: entre `192.168.100.20` y `192.168.100.114` solo se ven paquetes **ESP** (contenido ilegible).
- `tcpdump -i enp0s9 icmp` en SG1: el mismo tráfico ya **descifrado**, con las IPs internas `10.20.10.1 → 10.10.10.1`.
- Win7 Sucursal abre `http://10.10.10.1` **a través del túnel**.
- Desde la red externa, `http://192.168.100.20` muestra la página de Apache (**DNAT**).
- Los dos gateways y sus redes internas salen a Internet.

Comandos y salidas completas: [docs/verificacion.md](docs/verificacion.md).

## Decisiones de seguridad

- **La DMZ no puede iniciar conexiones hacia la LAN.** Solo LAN → DMZ está permitido; las respuestas regresan por `ct state established,related`. Si el servidor web es comprometido, el atacante no tiene acceso directo a la LAN.
- **Solo se publica el puerto 80** del servidor web, mediante DNAT, no la DMZ completa.
- **Política `drop` por defecto** en `input` y `forward` de los dos gateways.
- **Exclusión del NAT para el tráfico entre sedes**: sin ella, el tráfico saldría enmascarado, no coincidiría con la política IPsec y no se cifraría.
- **Las llaves privadas y `ipsec.secrets` no se versionan** (`.gitignore`).

## Limitaciones y trabajo futuro

- Este laboratorio usa el método clásico (`ipsec.conf` con `starter`/`stroke`), que strongSwan ya considera heredado. strongSwan recomienda `swanctl.conf` (VICI), que se trabajó aparte en la versión del laboratorio con Debian 13 y PSK.
- La WAN de ambos SG es por DHCP y SG2 encuentra a SG1 por `sg1.local` (mDNS). Si la red bloquea mDNS, hay que poner a mano la IP de SG1 en el `right=` de SG2 (ver `docs/wan-dhcp.md`).
- HTTP sin TLS en el servidor web: se puede agregar HTTPS (443) con un certificado.
- Las redes Wi-Fi con aislamiento de clientes impiden que los dos gateways en modo puente se vean entre sí.
