# Certificados (PKI propia con strongSwan)

La autenticación del túnel usa una CA propia que firma un certificado para cada gateway. El ID de cada lado (`leftid`/`rightid`) coincide con el CN del certificado.

## 1. Crear la CA (una sola vez)

```bash
pki --gen --type rsa --size 4096 --outform pem > ca-key.pem
pki --self --ca --lifetime 3650 --in ca-key.pem --type rsa \
    --dn "CN=VPN-Lab-CA" --outform pem > ca-cert.pem
```

## 2. Certificado de cada gateway

```bash
# SG1
pki --gen --type rsa --size 3072 --outform pem > sg1-key.pem
pki --pub --in sg1-key.pem --type rsa | \
  pki --issue --lifetime 1825 --cacert ca-cert.pem --cakey ca-key.pem \
      --dn "CN=sg1" --san sg1 --outform pem > sg1-cert.pem

# SG2
pki --gen --type rsa --size 3072 --outform pem > sg2-key.pem
pki --pub --in sg2-key.pem --type rsa | \
  pki --issue --lifetime 1825 --cacert ca-cert.pem --cakey ca-key.pem \
      --dn "CN=sg2" --san sg2 --outform pem > sg2-cert.pem
```

## 3. Dónde va cada archivo

| Archivo | SG1 | SG2 |
|---|---|---|
| `/etc/ipsec.d/cacerts/ca-cert.pem` | ✔ | ✔ |
| `/etc/ipsec.d/certs/` | `sg1-cert.pem` | `sg2-cert.pem` |
| `/etc/ipsec.d/private/` (permisos 600) | `sg1-key.pem` | `sg2-key.pem` |

`ca-key.pem` no se copia a los gateways: se guarda fuera de ellos.

Cada gateway envía su certificado durante IKE_AUTH y el otro lado lo valida contra la CA. No hace falta copiar el certificado del otro SG.

## 4. Comprobar

```bash
sudo ipsec listcerts      # certificado propio
sudo ipsec listcacerts    # CA
```

> Las llaves privadas (`*-key.pem`) **no se suben al repositorio**.
