# Clientes Windows 7

| Equipo | Red interna (VirtualBox) | IP | Máscara | Gateway | DNS |
|---|---|---|---|---|---|
| Win7 Matriz | `LAN_MATRIZ` | 10.10.20.1 | 255.255.255.0 | 10.10.20.254 (SG1) | 8.8.8.8 |
| Win7 Sucursal | `LAN_SUCURSAL` | 10.20.10.1 | 255.255.255.0 | 10.20.10.254 (SG2) | 8.8.8.8 |

## IP estática
Panel de control → Centro de redes → Cambiar configuración del adaptador → Propiedades → IPv4,
o por consola (administrador):
```cmd
netsh interface ip set address "Conexión de área local" static 10.10.20.1 255.255.255.0 10.10.20.254
netsh interface ip set dns "Conexión de área local" static 8.8.8.8
```
(En Win7 Sucursal usa `10.20.10.1` y gateway `10.20.10.254`.)

## Permitir ping entrante (Win7 lo bloquea por defecto)
```cmd
netsh advfirewall firewall add rule name="Ping" protocol=icmpv4:8,any dir=in action=allow
```

## Pruebas
- Win7 Matriz → `http://10.10.10.1` (LAN → DMZ).
- Win7 Sucursal → `http://10.10.10.1` y `ping 10.10.20.1` (por el túnel).
- Ambos → `ping 8.8.8.8` (salida a Internet por masquerade).
