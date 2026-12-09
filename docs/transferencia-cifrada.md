# Transferencia cifrada de un archivo a través del túnel

Demostración sencilla: cifrar **un** archivo con contraseña, enviarlo de SG1 a SG2
por el túnel IPsec y descifrarlo en destino. El original **no se borra**.

## 1. En SG1: cifrar con contraseña (AES-256)
```bash
gpg --symmetric --cipher-algo AES256 -o reporte.txt.gpg reporte.txt
```
Pide una contraseña; compártela por un canal distinto al túnel.

## 2. Enviar por el túnel (IP interna de SG2)
```bash
scp reporte.txt.gpg usuario@10.20.10.254:/tmp/
```

## 3. En SG2: descifrar
```bash
gpg -o reporte.txt -d /tmp/reporte.txt.gpg
```

## 4. Comprobar que viaja cifrado por ESP
En SG1, mientras haces el `scp`:
```bash
sudo tcpdump -ni enp0s3 esp      # se ven paquetes ESP, no SSH/SCP en claro
```

## Notas
- Funciona igual en la topología nueva usando las IPs del profesor (10.2.1.0/24, 10.10.1.0/24).
- Guarda la contraseña fuera del repositorio; nunca la subas.
