# IS2 Kata 5 — Balanceo de carga dinámico con NGINX y Consul

### Objetivo

El objetivo de esta kata es configurar **NGINX** como punto de entrada (reverse proxy) con enrutamiento por ruta hacia distintos grupos de réplicas (`upstream`), integrando **Consul** para el registro de servicios, comprobación de salud (`/health`) y descubrimiento dinámico mediante registros **DNS SRV**. Se busca comprobar cómo se adapta el reparto de peticiones en tiempo real al dar de baja e incorporar nuevas réplicas sin necesidad de editar la configuración ni recargar NGINX, manteniendo intactas las URLs públicas consumidas por el cliente.

---

### Cómo compilar, desplegar y ejecutar

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/TextBox75/kata5.git
   cd kata5
   ```

2. **Compilar el proyecto Java (si aplica compilación previa al despliegue):**
   Abrir la carpeta con **IntelliJ IDEA** utilizando **JDK 21** (o superior) o ejecutar desde terminal:
   ```bash
   mvn clean package
   ```

3. **Arrancar la infraestructura (NGINX, Consul y réplicas de los servicios):**
   Levantar el entorno completo mediante Docker Compose:
   ```bash
   docker compose up -d --build
   ```

4. **Ejecutar el cliente / script de verificación:**
   Ejecutar la clase `Main` del cliente desde IntelliJ IDEA o mediante el script `start.sh` para lanzar ráfagas de peticiones contra las rutas públicas y observar la cabecera `X-Node` devuelta por cada réplica.

**Requisitos y dependencias:**
- **JDK 21** (o superior) y **Maven** (`pom.xml`).
- **Docker** y **Docker Compose**.
- **NGINX** (`1.27.3` o superior, requerido para soporte de resolución dinámica DNS SRV en `upstream`).
- **HashiCorp Consul** (agente servidor con interfaz API HTTP en `8500`).

---

### Arquitectura, topología de red y correspondencia de rutas

Todos los contenedores operan dentro de una misma red interna compartida de Docker Compose para garantizar que las direcciones anunciadas en Consul sean alcanzables directamente desde NGINX.

**Branch master**

| Ruta pública (NGINX) | Bloque `upstream` | Servicio en Consul |
|:---------------------|:------------------|:-------------------|
| `GET /powers1/`      | `powers1`         | `powers_service_1` |
| `GET /powers2/`      | `powers2`         | `powers_service_2` |

**Branch odd**

| Ruta pública (NGINX) | Bloque `upstream` | Servicio en Consul |
|:---------------------|:------------------|:-------------------|
| `GET /odd1/`         | `odd1`            | `odd_service_1`    |
| `GET /odd2/`         | `odd2`            | `odd_service_2`    |

**Branch even**

| Ruta pública (NGINX) | Bloque `upstream` | Servicio en Consul |
|:---------------------|:------------------|:-------------------|
| `GET /even1/`        | `even1`           | `even_service_1`   |
| `GET /even2/`        | `even2`           | `even_service_2`   |

**Estructura del proyecto:**
- `src/`: Código fuente en Java del servicio web (endpoints de negocio, endpoint `/health` y cabecera identificativa `X-Node`) y del cliente de pruebas.
- `nginx/webservice.conf`: Configuración de NGINX.
- `docker-compose.yml`: Orquestación de Consul y NGINX.

---

### Estructura de la entrega y repeticiones de la kata

Para cumplir con la dinámica de repetición deliberada requerida, la kata se ha replicado en **3 ramas** con arquitectura equivalente pero variando el dominio matemático expuesto por los servicios, los identificadores de las réplicas y la configuración de puertos/rutas:

- **Rama `master` (Versión final evaluable — Potencias de dos):**
  Implementación principal donde los servicios calculan y sirven sucesiones/operaciones de **potencias de dos** ($2^n$). Incluye la configuración completa de balanceo dinámico con NGINX, registro automático en Consul y verificación de alta/baja de nodos.

- **Rama `impares` (Segunda repetición — Números impares):**
  Réplica completa del despliegue aplicando el mismo esquema de enrutamiento por ruta, descubrimiento DNS SRV y chequeos de salud, orientada al cálculo y entrega de **números impares** ($2n + 1$), introduciendo variaciones en los identificadores de nodo y puertos expuestos.

- **Rama `pares` (Tercera repetición — Números pares):**
  Tercera iteración equivalente centrada en el servicio de **números pares** ($2n$), consolidando la configuración de caché DNS, intervalos de *health check* en Consul y pruebas de tolerancia a fallos ante la caída de réplicas.

---

### Enlace al vídeo explicativo

https://www.youtube.com/watch?v=FsyA3SGt8EQ

---

### Verificación

La verificación se realiza en tiempo real en el vídeo explicativo adjuntado anteriormente.