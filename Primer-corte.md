# Proyecto Infraestructura de TI — AndesMiner S.A. (2026-1)

## Introducción
AndesMiner S.A. es una compañía colombiana dedicada a la extracción y procesamiento de minerales, con operación distribuida entre:

- **Corporate Headquarters (HQ): 2000 empleados**
- **Regional Office: 1000 empleados**
- **Remote Mining Site: 1000 empleados**

Debido a condiciones de conectividad limitada e intermitente en las sedes remotas, la compañía adopta un **modelo híbrido de infraestructura**, donde:

- Los servicios críticos operan **on-premise**, garantizando continuidad operativa.
- Los servicios públicos y especializados se implementan en **la nube**.

Este entregable incluye:

- Diagrama de arquitectura con zonas y servicios.
- Segmentación de red con direccionamiento IP privado.
- Politicas de Seguridad inter-zonas
- Tabla de servidores con roles y exposición.
- Consideraciones de continuidad del negocio.

---

## Objetivos y Alcance

### Objetivos funcionales
- Implementar **Active Directory** como sistema central de identidad y aplicación de GPO.
- Implementar **Keycloak** como proveedor central de autenticación (SSO).
- Integrar **Zammad** delegando autenticación a Keycloak.
- Implementar **Enterprise File Sharing** con mínimo 15GB por usuario.
- Implementar **Jump Server/Bastion** como único punto administrativo.
- Implementar **sistema de monitoreo** para CPU, RAM, disco y red.
- Implementar en la nube:
  - Sitio web institucional público (HTTPS).
  - Asistente IA (LLaMA 2/3) en IaaS.
  - Storage serverless para repositorio documental.

### Objetivos de seguridad
- Separación en zonas de red:  
  **LAN, Internal Servers, DMZ, Management/Administration, Cloud Services, AI Services Zone**
- Política de Default Deny.
- Control explícito de tráfico entre zonas mediante firewall.
- Uso obligatorio de FQDN + HTTPS.
- TLS 1.2/1.3 únicamente.
- Certificados internos (CA interna) y externos (CA pública).

### Fuera de alcance
- Alta disponibilidad obligatoria.
- Redundancia completa de hardware.

---

<img src="https://raw.githubusercontent.com/Yuly2222/infraestructura_proyecto/main/Diagrama%20Infra%20TI-Proyect_T.png" width="3000"/>

## Arquitectura General

La solución implementa un modelo híbrido compuesto por:

### On-Premise (HQ)
- LAN Zone
  - Workstations Windows 11 Pro
  - Joined to Active Directory domain

- Internal Servers:
  - Active Directory + DNS + DHCP + Internal CA (AD CS)
  - Keycloak (SSO / Identify Federation)
  - Zammad (Help Desk Platform)
  - Enterprise File Sharing
  - Monitoring Server

- DMZ Zone
  - Firewall (inter-zone routing + VPN endpoint)
  - RustDesk Server (restricted remote support service)

- Management / Administration Zone
  - Jump Server (Bastion Host – único punto administrativo)

### Sedes Remotas
- Regional Office (LAN propia)
- Remote Mining Site (LAN propia)
- Conectadas mediante VPN Tunnel hacia HQ

### Cloud
- Cloud Services Zone
  - Public Website (IaaS instance)
  - Public DNS managed via Cloud Provider (PaaS)
  - Serverless Object Storage (Knowledge Base Repository)

- AI Services Zone
  - AI Assistant (LLaMA 2/3 deployed on IaaS)
  - Private connectivity to HQ via VPN

---

## Segmentación de Red

### Criterios de diseño

1. Separación por zonas de confianza.
2. Crecimiento proyectado (5% a 5 años).
3. No solapamiento entre sedes.
4. Control granular mediante firewall.

---

## Plan de Direccionamiento IP

Rango privado base utilizado: `10.0.0.0/8`

### Bloques por sede

- HQ: `10.10.0.0/16`
- Regional Office: `10.20.0.0/16`
- Remote Mining Site: `10.30.0.0/16`
- Cloud: `10.40.0.0/16`

---

## Subredes por Zona

### HQ — 10.10.0.0/16

| Zona | Subred | Propósito |
|------|--------|------------|
| LAN HQ | 10.10.0.0/20 | Usuarios (2000+) y crecimiento |
| Internal Servers | 10.10.16.0/24 | AD, Keycloak, Zammad, EFS |
| DMZ | 10.10.17.0/24 | Servicios frontera |
| Management | 10.10.18.0/28 | Jump + Monitoring |
| VPN Clients | 10.10.19.0/24 | Pool usuarios remotos |

---

### Regional Office — 10.20.0.0/16

| Zona | Subred |
|------|--------|
| LAN Regional | 10.20.0.0/21 |

---

### Remote Mining Site — 10.30.0.0/16

| Zona | Subred |
|------|--------|
| LAN Mining | 10.30.0.0/21 |

---

### Cloud — 10.40.0.0/16

| Zona | Subred |
|------|--------|
| Cloud Services | 10.40.10.0/24 |
| AI Services Zone | 10.40.20.0/24 |

---

## Política de Seguridad entre Zonas

Política base: Default Deny (deny all traffic unless explicitly allowed).

Flujos Permitidos:

- LAN → Internal Servers:
  - DNS (53)
  - Kerberos (88)
  - LDAP/LDAPS (389/636)
  - HTTPS (443)

- LAN → RustDesk (Internal Support Access only via VPN)
- Management → Internal Servers:
  - SSH / RDP (solo desde Jump Server)
- Remote Sites → HQ:
  - Acceso únicamente mediante VPN Site-to-Site
- Internet → On-Prem:
  - Solo acceso al endpoint VPN en Firewall
- Cloud ↔ HQ:
  - HTTPS (443) para integración AI
  - Monitoring traffic from Cloud agents to Monitoring Server

No existe acceso directo desde Internet hacia servidores internos.

---

## Tabla de Servidores

| Server Name     | Exposure Type                | IP Address  | Server Role             | Observations                                                                                    |
| --------------- | ---------------------------- | ----------- | ----------------------- | ----------------------------------------------------------------------------------------------- |
| SRV-HQ-AD-001   | On-Premise – Virtual Machine | 10.10.16.10 | Active Directory + DNS  | Domain Controller. Enforces GPO (password, lockout, software restriction). Provides DNS and DHCP services for HQ LAN. Active Directory Certificate Services (AD CS) implemented as internal CA. |
| SRV-HQ-KC-001   | On-Premise – Virtual Machine | 10.10.16.20 | Keycloak                | Provides SSO via OIDC/SAML. Federated with AD via LDAP. Only accessible internally.             |
| SRV-HQ-ZMD-001  | On-Premise – Virtual Machine | 10.10.16.30 | Zammad Help Desk        | Internal web application. Authentication delegated to Keycloak. PostgreSQL and Redis services hosted locally on the same VM for simplicity. Not exposed to Internet.        |
| SRV-HQ-EFS-001  | On-Premise – Virtual Machine | 10.10.16.40 | Enterprise File Sharing | Provides ≥15GB per user. Integrated with AD authentication. HTTPS with internal CA.             |
| SRV-HQ-JMP-001  | On-Premise – Virtual Machine | 10.10.18.10 | Jump Server             | Only administrative entry point. SSH/RDP to internal servers restricted to this host.           |
| SRV-HQ-MON-001  | On-Premise – Virtual Machine | 10.10.18.20 | Monitoring Server       | Monitors CPU, RAM, disk and network usage of on-prem and cloud servers. Monitoring agents installed on cloud IaaS instances. Access restricted to NOC personnel only.        |
| SRV-CLD-WEB-001 | Cloud – IaaS Instance        | 10.40.10.10 | Public Website          | Hosted in cloud. HTTPS with public CA certificate. Exposed to Internet.                         |
| SRV-CLD-AI-001  | Cloud – IaaS Instance        | 10.40.20.10 | AI Assistant (LLaMA)    | LLaMA-based assistant deployed on IaaS. Retrieval-based architecture using documents stored in cloud object storage. Accessible only to Help Desk and NOC via secure VPN connectivity.  |
| SRV-CLD-STO-001 | Cloud – Serverless (Bucket)  | 10.40.10.20 | Document Storage        | Serverless object storage. Used as knowledge base repository for AI.                            |
| FW-HQ-001 | On-Premise – Virtual Appliance | 10.10.17.1 | Firewall | Routes traffic between LAN, DMZ, Internal, Management. VPN endpoint exposed to Internet. Default deny policy. |
| SRV-HQ-RDS-001 | On-Premise – Virtual Machine | 10.10.17.10 | RustDesk Server | Self-hosted remote support solution. Only Help Desk allowed. Not exposed publicly. |

---

## DNS y Certificados

- Dominios
  - Dominio público: `andeminer.com`
  - Dominio interno: `internal.andeminer.local`

- DNS
  - DNS público gestionado en Cloud Provider (PaaS).
  - DNS interno proporcionado por Active Directory.

Certificados:

- Servicios internos: certificados emitidos por AD CS.
- Servicios externos: certificados emitidos por CA pública.
- Solo TLS 1.2 y TLS 1.3 habilitados.

---

## Acceso Remoto

- Conectividad sedes y teletrabajo mediante VPN.
- Administración únicamente desde Jump Server.
- Soporte remoto mediante herramienta autohospedada (ej. RustDesk).
- Monitoreo centralizado para todos los servidores.

---

## Continuidad del Negocio

En caso de caída del proveedor cloud, permanecen operativos:

- Active Directory
- Keycloak
- Zammad
- Enterprise File Sharing
- Monitoreo
- Conectividad VPN entre sedes

Servicios afectados:

- Sitio Web Público
- Asistente IA
- Acceso a almacenamiento cloud

Esto garantiza continuidad operativa de los procesos críticos de minería y gestión corporativa.

## Equipo de Trabajo

- Nicolas Esteban Munoz Sendoya — Rol
- Juan Jose Campos Covaleda — Rol
- Juan David Orozco Rodriguez — Rol
- Yuly Dayana Rodríguez Salcedo — Rol
