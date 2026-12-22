    -                -                          -                 -    # Memoria Técnica v1.0          -           -               -                           - 

* **Proyecto:** Tarea 3
* **Roles:** Infraestructura `Angel Lopez`, Red y Seguridad `Samir illescas`, Servicios e Identidad `J.Antonio cali`

## 1. Red y topología
![Topología de red](nombre-de-tu-imagen.png)

* **Red de acceso:** `192.168.1.0/24`
* **Red interna aislada:** `10.10.10.0/24`
* **Acceso remoto:** Tailscale con **VM1** haciendo de *subnet router*
* **Nota:** Packet Tracer muestra el diseño lógico de red; el montaje real está en VirtualBox con las 3 VMs

| Máquina | Rol | IPs | Puertos | Reglas principales |
| :--- | :--- | :--- | :--- | :--- |
| **VM1** | Infraestructura / Router / VPN | `192.168.1.201`, `10.10.10.1` + Tailscale | `22/tcp`, Tailscale | `ufw` activo; permite SSH autorizado y tráfico entre redes |
| **VM2** | Web (Django / Nginx / Gunicorn) | `192.168.1.202`, `10.10.10.2` | `22/tcp`, `80/tcp` | Conecta a **VM3** por el puerto `5432` |
| **VM3** | Base de datos (PostgreSQL 18) | `10.10.10.3` | `22/tcp`, `5432/tcp` | Solo acepta `5432` desde `10.10.10.2/32`; sin internet directo |

## 2. Máquinas y servicios
* **VM1:** `[1 vCPU, 2 GB RAM, 15 GB disco]` — `[Ubuntu Server TLS]` — Enrutamiento, `ufw` y Tailscale
* **VM2:** `[2 vCPU, 4 GB RAM, 20 GB disco]` — `[Ubuntu Server TLS]` — Aplicación web Django + Nginx + Gunicorn
* **VM3:** `[2 vCPU, 4 GB RAM, 20 GB disco]` — `[Ubuntu Server TLS]` — PostgreSQL 18 (`inventario_db`, usuario `vm3_user`)
* **Otros servicios (DNS / DHCP / identidad):** `[todavia no insertadas en este version 1.0]`

## 3. Cómo se monta (sin contraseñas reales)
> No pongas contraseñas ni claves reales aquí; usa `<TU_PASSWORD>` o `.env` local.

1. Preparar red y `ufw` en **VM1** y comprobar Tailscale.
2. Instalar PostgreSQL 18 en **VM3**, crear la base de datos y abrir `5432/tcp` solo a **VM2** (`10.10.10.2/32`).
3. Desplegar la app en **VM2** conectada a `10.10.10.3:5432`.

## 4. Pruebas y estado actual
* **Hecho:** `[Ejemplo: ping entre VMs, prueba de puerto 5432, repo creado]`
* **Problemas resueltos:** `[Ejemplo: dar internet temporal a VM3 para instalar paquetes]`
* **Siguiente paso:** `[Ejemplo: terminar VM2, subir evidencias y preparar los 5 minutos de defensa]`
