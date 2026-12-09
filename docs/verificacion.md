# Verificación

## 1. Estado del túnel

```bash
sudo ipsec statusall
```

Resultado en SG1:

```
Connections:
  net-to-net: %any...%any IKEv2, dpddelay=30s
  net-to-net:   local:  [CN=sg1] uses public key authentication
  net-to-net:   remote: [CN=sg2] uses public key authentication
  net-to-net:   child:  10.10.10.0/24 10.10.20.0/24 === 10.20.10.0/24 TUNNEL, dpdaction=start
Security Associations (1 up, 0 connecting):
  net-to-net[2]: ESTABLISHED 13 minutes ago, 192.168.100.20[CN=sg1]...192.168.100.114[CN=sg2]
  net-to-net[2]: IKE proposal: AES_CBC_256/HMAC_SHA2_256_128/PRF_HMAC_SHA2_256/MODP_2048
  net-to-net{2}: INSTALLED, TUNNEL, reqid 1, ESP SPIs: c412eeab_i cd9e4551_o
  net-to-net{2}: AES_CBC_256/HMAC_SHA2_256_128, 3751 bytes_i (38 pkts), 10820 bytes_o (36 pkts)
  net-to-net{2}: 10.10.10.0/24 10.10.20.0/24 === 10.20.10.0/24
```

Qué revisar:
- `ESTABLISHED`: la SA de IKE está arriba.
- `INSTALLED, TUNNEL`: la SA de ESP (datos) está instalada.
- `bytes_i` y `bytes_o` aumentan cuando hay tráfico.
- Los SPI se cruzan entre los dos lados: `c412eeab_i` en SG1 es `c412eeab_o` en SG2.

## 2. Políticas y SA en el kernel

```bash
sudo ip xfrm policy     # qué tráfico entra al túnel (src/dst + dir in/out/fwd)
sudo ip xfrm state      # SA activas: SPI, algoritmos
ip route show table 220 # rutas que instala strongSwan
```

> strongSwan **no** pone sus rutas en la tabla principal, por eso `ip route show` no las muestra. Las instala en la **tabla 220**. IPsec en Linux funciona por políticas XFRM, no por rutas estáticas.

## 3. Tráfico cifrado vs. en claro

En SG1, abre dos terminales y haz `ping 10.10.10.1` desde Win7 Sucursal:

```bash
# Terminal 1 — WAN: solo ESP, contenido ilegible
sudo tcpdump -ni enp0s3 esp

# Terminal 2 — DMZ: el mismo tráfico ya descifrado
sudo tcpdump -ni enp0s9 icmp
```

Salida en la WAN:

```
IP 192.168.100.114 > 192.168.100.20: ESP(spi=0xc412eeab,seq=0x1f), length 104
IP 192.168.100.20 > 192.168.100.114: ESP(spi=0xcd9e4551,seq=0x1d), length 104
```

En la WAN solo se ven las IPs públicas de los gateways y el SPI. Las IPs internas y el ICMP van dentro del ESP cifrado. En `enp0s9` aparece `10.20.10.1 > 10.10.10.1: ICMP echo request`.

> Si hay NAT entre los gateways, IPsec usa NAT-T y el ESP va dentro de UDP 4500: `sudo tcpdump -ni enp0s3 'esp or udp port 4500'`.

## 4. Conectividad

| Desde | Comando | Prueba |
|---|---|---|
| Win7 Sucursal | `ping 10.10.10.1` y `http://10.10.10.1` | Sucursal → DMZ por el túnel |
| Win7 Sucursal | `ping 10.10.20.1` | Sucursal → LAN Matriz por el túnel |
| Win7 Matriz | `http://10.10.10.1` | LAN → DMZ |
| Equipo de la red externa | `http://192.168.100.20` | DNAT al servidor web |
| SG1, SG2, Win7 | `ping 8.8.8.8` | Salida a Internet (masquerade) |
| Servidor web | `ping 10.10.20.1` | **Debe fallar**: la DMZ no puede iniciar hacia la LAN |

> Windows 7 bloquea el ping entrante por defecto. Para permitirlo:
> `netsh advfirewall firewall add rule name="Ping" protocol=icmpv4:8,any dir=in action=allow`

## 5. Firewall y NAT

```bash
sudo nft list ruleset
sudo conntrack -L | grep 10.10.10.1     # conexiones traducidas por DNAT
```

## 6. Reconexión automática

1. Apaga SG2 y vuelve a encenderlo.
2. Sin hacer nada más, `sudo ipsec statusall` debe volver a mostrar `ESTABLISHED`, porque SG2 tiene `auto=start` y SG1 espera con `auto=add`.
