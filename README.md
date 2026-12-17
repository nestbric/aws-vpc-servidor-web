# VPC en AWS con un servidor web en EC2

Laboratorio guiado realizado durante mi formación en **AWS re/Start**. La documentación está redactada con mis palabras y recoge lo que construí, cómo lo comprobé y qué mejoraría.

**Servicios:** Amazon VPC, Amazon EC2, Internet Gateway, NAT Gateway, tablas de rutas y grupos de seguridad. **Región:** Oregón (us-west-2).

## Arquitectura

```mermaid
flowchart TB
    U([Usuario en Internet]) -->|HTTP 80| IGW[Internet Gateway]
    subgraph VPC["Lab VPC · 10.0.0.0/16 · us-west-2a"]
        subgraph PUB["Subredes públicas"]
            P1["Public Subnet 1 · 10.0.0.0/24"]
            WEB["EC2 Web Server 1<br/>(en Public Subnet 1)"]
            NAT["NAT Gateway<br/>(en Public Subnet 1)"]
            P2["Public Subnet 2 · 10.0.2.0/24"]
        end
        subgraph PRI["Subredes privadas"]
            R1["Private Subnet 1 · 10.0.1.0/24"]
            R2["Private Subnet 2 · 10.0.3.0/24"]
        end
    end
    IGW --> WEB
    P1 --- WEB
    R1 -.->|salida| NAT
    R2 -.->|salida| NAT
    NAT -.-> IGW
```

## Diseño de la red

| Subred | CIDR | Tabla de rutas | Salida a Internet |
|---|---|---|---|
| Public Subnet 1 | 10.0.0.0/24 | Public Route Table | Internet Gateway |
| Public Subnet 2 | 10.0.2.0/24 | Public Route Table | Internet Gateway |
| Private Subnet 1 | 10.0.1.0/24 | Private Route Table | NAT Gateway |
| Private Subnet 2 | 10.0.3.0/24 | Private Route Table | NAT Gateway |

Las subredes privadas pueden iniciar conexiones hacia Internet, pero no reciben conexiones iniciadas desde fuera.

## Pasos para replicarlo

### 1. Crear la red base
Con el asistente **VPC y más**: CIDR `10.0.0.0/16`, una zona de disponibilidad, una subred pública, una privada y un NAT Gateway.

![Creación correcta de la VPC](img/01-vpc.png)

### 2. Añadir dos subredes
`Public Subnet 2` (`10.0.2.0/24`) y `Private Subnet 2` (`10.0.3.0/24`) dentro de la misma VPC.

![Las cuatro subredes](img/02-subredes.png)

### 3. Asociar las rutas
Cada subred nueva se asocia a la tabla pública o privada.

![Mapa de recursos con las asociaciones](img/03-rutas.png)

### 4. Crear el grupo de seguridad
`Web Security Group`, con una única regla de entrada: HTTP (puerto 80) desde `0.0.0.0/0`. No se abre SSH.

![Regla de entrada HTTP](img/04-grupo-seguridad.png)

### 5. Lanzar el servidor web
Instancia `t3.micro` con Amazon Linux 2, en `Public Subnet 1`, con IP pública y el grupo de seguridad anterior. Un script de arranque (*user data*) instala Apache y PHP, despliega la aplicación de ejemplo del curso y arranca el servicio.

![Instancia en ejecución](img/05-ec2.png)

## Comprobación

La instancia superó las 3/3 comprobaciones de estado y la web respondió por HTTP, mostrando su identificador y su zona de disponibilidad.

![Página servida por la instancia](img/06-web.png)

## Qué aprendí

- Una subred es pública o privada según su tabla de rutas, no según su nombre.
- **Poner dos subredes no garantiza dos zonas de disponibilidad.** Las nuevas se crearon "sin preferencia" y las cuatro quedaron en `us-west-2a`. Para alta disponibilidad hay que elegir la zona de forma explícita, por ejemplo `us-west-2b`.

## Mejoras pendientes

- Repartir las subredes en dos zonas, con un NAT Gateway en cada una.
- Añadir un balanceador de carga y Auto Scaling.
- Servir la web por HTTPS.
- Usar Amazon Linux 2023, ya que el soporte de Amazon Linux 2 terminó en 2026.
- Definir la infraestructura con CloudFormation.
