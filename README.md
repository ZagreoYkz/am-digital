# AM DIGITAL | IT Support & Systems Implementation

**Matías Leandro Belbruno Echegaray · Mendoza, Argentina · 2026**

AM Digital is a portfolio of three solutions designed to digitalize operations in an industrial supply business. I defined the requirements, guided AI-assisted implementation, configured and validated services, and reviewed functionality and incidents with the team.

## Three projects

| Project | Purpose | Status |
|---|---|---|
| **AM Gestión** | Order management, quotations, collaborative preparation and PDF documents | **In production** |
| **AM Caja** | Desktop prototype for cash operations, user roles, reports and reconciliation | **Prototype; tested with synthetic data, not deployed in the business** |
| **AM Tienda** | Digital product catalog integrated with quotation requests | **Private pilot** |

The screenshots below are **actual captures of the current application interfaces**, taken in isolated environments. The Gestión screen uses synthetic orders; Caja is the official 1.0.5 practice version with fictitious movements; Tienda is the current catalog preview. They are not AI-generated mockups. No production source code, credentials, internal URLs, customer records, actual cash movements or confidential prices are published.

## AM Gestión — Operations and collaboration

![AM Gestión 2.2.1 actual interface with sample orders](AM_Gestion_Captura.jpg)

- Installable Progressive Web App (PWA), used by the team on desktop and mobile.
- Order preparation, quotations, shortages, document previews and team access.
- DNS, HTTPS, Cloudflare Workers and R2 storage.
- WebSocket notifications, revision handling, and fallback checks for multi-user synchronization.

## AM Caja — Cash register and management prototype

![AM Caja 1.0.5 practice interface with fictional movements](AM_Caja_Captura.jpg)

- Windows desktop prototype with a WebView2 interface and Node.js/SQLite local service.
- Separate operator, management and administrator roles; opening and closing responsibilities; reports and manual transfer reconciliation.
- Internal backup, recovery and access tests used fictitious data. Workplace installation has not been performed.

## AM Tienda — Catalog and requests

![AM Tienda current catalog preview](AM_Tienda_Captura.jpg)

- Catalog search and navigation by product category and tool brand.
- Customers prepare quote requests rather than purchase online. The team confirms availability and prices.
- Request integration with AM Gestión, including duplicate-request protection and review before quoting.
- Private pilot; no public launch or online payments.

## Architecture overview

```mermaid
flowchart LR
  T[AM Tienda - private pilot] -->|Quote request| G[AM Gestión - production]
  U[Authorized team devices] -->|HTTPS| G
  G --> D[(Authoritative storage)]
  G --> N[WebSocket notifications]
  N --> U
  C[AM Caja - prototype] --> S[(Local database)]
```

## IT support cases and verification

| Requirement or incident | Response | Verification |
|---|---|---|
| Concurrent preparation changes | Per-item revision handling and real-time invalidation with reconnect recovery | Simultaneous-device tests and fallback path |
| iPhone PDF download | Native share/save route and clearer controls | Release verified; physical iPhone validation remains necessary |
| Ambiguous product descriptions | Grouped-quantity and measure parsing, manual review of uncertain matches | Regression examples; no doubtful automatic substitutions |
| Same-list quotations for different customers | Independent quotation preserving prices | Synthetic test: same prices, no former customer identity |
| Unavailable catalog item | Preserve history, exclude line and prepare a notification draft | Synthetic testing of removal, restoration and remaining items |
| Cash register prototype | Separate roles, opening/closing, backups and recovery | Internal tests with fictional records; not deployed |

**Skills demonstrated:** IT support · Help Desk · Incident triage · Troubleshooting · User support · Requirements analysis · Functional testing · Release validation · DNS/HTTPS · Cloud services · Access control · Documentation · AI-assisted development.

## Resumen en español

AM Digital reúne tres proyectos de digitalización de procesos. AM Gestión está en producción; AM Caja es un prototipo que no se instaló en el negocio; AM Tienda es un piloto privado conectado al circuito de cotizaciones. Mi aporte incluye requisitos, orientación del desarrollo asistido por IA, configuración y validación de servicios, diagnóstico de incidencias y pruebas funcionales. Las imágenes son capturas reales de las aplicaciones: Gestión y Caja se muestran con datos ficticios, y Tienda en su vista previa del catálogo.

Este repositorio documenta el caso de estudio para un portfolio profesional. No distribuye código privado de producción ni afirma ahorros económicos no medidos.
