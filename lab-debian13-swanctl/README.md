# Laboratorio 2: Debian 13 + `swanctl.conf` (PSK), topología del profesor

Dos gateways Debian (**SG1** y **SG2**), una **DMZ** con servidor web y un Win7 en cada LAN.
Túnel IPsec IKEv2 con **PSK** usando el backend moderno `swanctl` (VICI). Firewall y NAT con **nftables**.

```
        Web DMZ 10.1.1.1
              │ enp0s8 10.1.1.254
   ┌──────────┴─────────┐                          ┌────────────────────┐
   │ SG1  (enp0s3 DHCP) │═══ túnel IPsec (enp0s3) ═│ SG2  (enp0s3 DHCP) │
   └──────────┬─────────┘                          └──────────┬─────────┘
              │ enp0s9 10.2.1.254                             │ enp0s8 10.10.1.254
        Win7-SG1 10.2.1.1                               Win7-SG2 10.10.1.1
```

| Equipo | Interfaz | IP |
|---|---|---|
| SG1 | enp0s3 (WAN/túnel/Internet, DHCP) | ej. 10.28.201.50 |
| SG1 | enp0s8 (DMZ) | 10.1.1.254/24 |
| SG1 | enp0s9 (LAN) | 10.2.1.254/24 |
| Web DMZ | | 10.1.1.1 (gw 10.1.1.254) |
| Win7-SG1 | | 10.2.1.1 (gw 10.2.1.254) |
| SG2 | enp0s3 (WAN/túnel/Internet, DHCP) | ej. 10.28.201.51 |
| SG2 | enp0s8 (LAN) | 10.10.1.254/24 |
| Win7-SG2 | | 10.10.1.1 (gw 10.10.1.254) |

Solo las IPs WAN (`10.28.201.x`) cambian de una práctica a otra; las internas son fijas.

## Pasos

1. **Interfaces** — añadir `sgX/interfaces.snippet` a `/etc/network/interfaces` y `sudo ifup enp0s8 enp0s9`.
2. **Forwarding permanente** (Debian 13 usa `/etc/sysctl.d`):
   ```bash
   echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
   sudo sysctl --system && cat /proc/sys/net/ipv4/ip_forward   # 1
   ```
3. **Túnel** — copiar `sgX/swanctl.conf.example` a `/etc/swanctl/swanctl.conf`, poner la misma clave en ambos
   (`openssl rand -base64 24`) y actualizar `remote_addrs` con la IP WAN del otro SG:
   ```bash
   sudo systemctl restart strongswan && sudo swanctl --load-all
   ```
4. **Firewall** — `sudo apt install -y nftables`, copiar `sgX/nftables.conf` a `/etc/nftables.conf`:
   ```bash
   sudo nft -c -f /etc/nftables.conf && sudo systemctl enable --now nftables && sudo systemctl restart nftables
   sudo nft list ruleset
   ```
5. **Levantar y comprobar** (en SG1):
   ```bash
   sudo swanctl --initiate --child int-to-int
   sudo swanctl --initiate --child int-to-dmz
   sudo swanctl --list-sas          # 2 CHILD_SA en INSTALLED
   ```
   Desde Win7-SG2: `ping 10.2.1.1` y `ping 10.1.1.1`. Cifrado visible con `sudo tcpdump -ni enp0s3 esp` en SG2.

## Por qué funciona (puntos clave)
- Los `id` (`sg1`/`sg2`) y la clave deben ser iguales en ambos extremos.
- `start_action = trap`: el túnel sube cuando pasa tráfico de Win7 a Win7. Un ping desde el propio SG no lo dispara (usa la IP WAN, que no está en los `*_ts`); se fuerza con `--initiate`.
- En `nftables`, las reglas del túnel van por subred (no por interfaz) y el NAT **excluye** el tráfico hacia la otra sede antes del `masquerade`; si no, el túnel se rompe.
- La DMZ no puede iniciar conexiones hacia la LAN.
- Win7 bloquea ping por defecto: `netsh advfirewall firewall add rule name="Ping" protocol=icmpv4:8,any dir=in action=allow`.

La clave real nunca se sube: `swanctl.conf` está en `.gitignore`.
