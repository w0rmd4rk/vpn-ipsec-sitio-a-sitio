# WAN por DHCP en ambos gateways

Los dos SG toman la IP de la WAN por DHCP al encender, así funcionan en cualquier red
(casa, escuela, hotspot) sin editar Netplan. No es un error: lo único que cambia es **cómo SG2 encuentra a SG1**,
porque SG1 ya no tiene una IP conocida de antemano. Solución: SG2 usa el **nombre** `sg1.local` (mDNS).

## En ambos SG (una sola vez)
```bash
sudo apt install -y avahi-daemon libnss-mdns
sudo hostnamectl set-hostname sg1        # en SG2: sg2
sudo systemctl enable --now avahi-daemon
```
Comprobar desde SG2: `ping -c2 sg1.local` (debe resolver a la IP WAN de SG1).

## Qué se aplica
- `sg1/01-netcfg.yaml` y `sg2/01-netcfg.yaml`: `dhcp4: true` en enp0s3.
- `sg2/ipsec.conf`: `right=sg1.local` y `keyingtries=%forever` (reintenta hasta que SG1 esté arriba).
- SG1 no cambia: `right=%any` acepta a SG2 con cualquier IP.
- nftables, DNAT y masquerade usan nombres de interfaz, no IPs, así que no se tocan.

## Orden de arranque
Da igual: si SG2 enciende primero, reintenta hasta que SG1 responda.
Si SG1 cambia de IP con el túnel arriba, en SG2 basta `sudo ipsec restart`.

## Requisitos de la red
- Los dos SG en el mismo segmento (mismo router/Wi-Fi) con adaptador **puente**.
- mDNS (UDP 5353) permitido; algunas redes de escuela o con aislamiento de clientes lo bloquean.
  Si `ping sg1.local` falla: `ip -4 a show enp0s3` en SG1 y pon esa IP en `right=` de SG2, luego `sudo ipsec restart`.
- Para la prueba por DNAT usa la IP que tenga SG1: `http://<IP-WAN-de-SG1>`.
