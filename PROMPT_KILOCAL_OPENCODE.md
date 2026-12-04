# PROMPT para OpenCode — KILOCAL69: inspeccioná, corregí, implementá y probá

> Copiá todo lo de abajo y pegalo en OpenCode. No reconstruyas desde cero.

---

Actuá como desarrollador senior, arquitecto de software y auditor de calidad. Trabajá directamente sobre mi proyecto **KILOCAL69** existente (`C:\SistemaUnico\kilocal69`, single-file `index.html`, Firebase RTDB `kiosco-8ae45`; si el proyecto real es el canónico `C:\SistemaUnico\kilocal`, usá ese, confirmalo). **No reconstruyas desde cero. No elimines funcionalidades existentes que funcionen. No te limites a recomendar: inspeccioná, corregí, implementá y probá. No inventes datos de mayoristas, precios, tarifas, distancias ni criterios "APROBADO". No metas contraseñas ni secretos en el frontend. Hacé backup antes de tocar producción. No sobrescribas ni borres archivos importantes sin respaldo.**

## Mi modelo de negocio (reglas duras)
KILOCAL es un **marketplace mayorista** para kioscos, almacenes y comercios.
- **YO** busco, contacto, negocio y agrego los mayoristas **a mano**. Cuando quieran participar, me escriben a **mi WhatsApp `+54 9 264 525-2045` = `wa.me/5492645252045`** (mi número local es `2645252045`; **NO** usar `5492646204892`, ni ningún otro número).
- **Los mayoristas NO se registran libremente ni publican sus propias listas.**
- Yo me encargo de: contactar distribuidores, negociar, consultar tarifas de envío, incorporar mayoristas manualmente, cargar/actualizar productos y precios, administrar la plataforma.

## Contacto de mayoristas (CORREGIDO)
- Botón público **"¿Sos mayorista? Sumate a KILOCAL"** + texto: *"Estamos incorporando distribuidores y mayoristas para conectar sus productos con kioscos y comercios. Si querés participar, comunicate con nosotros."*
- **WhatsApp: `https://wa.me/5492645252045`.**
- Mensaje automático: *"Hola, quiero participar como mayorista en KILOCAL. Me gustaría conocer cómo funciona y cómo incorporar mi distribuidora."*
- **`Publicá tu lista` NO debe aparecer en ninguna pestaña pública** (ni Catálogo, ni Mi pedido, ni Mayoristas). **Mover `Publicá tu lista` / "agregar mayorista" al PANEL DE ADMINISTRACIÓN** (solo admin autenticado). Cuando el admin publica, el mayorista aparece en la sección pública **Mayoristas**. Al presionar, debe abrir `wa.me/5492645252045`, **no `5492646204892`**. **Eliminar todo mecanismo de publicación libre.**

## Pantalla de inicio + navegación pública (CA-01/02)
- **Primera sección visible: Mayoristas.** Cada mayorista: nombre, ubicación, descripción, productos disponibles, compra mínima, zonas de entrega, costo estimado de envío, botón ver catálogo, botón realizar pedido.
- **Navegación pública exactamente 4, en este orden: 1) Mayoristas 2) Catálogo 3) Mi pedido 4) Entregas y cobertura.** Quitar pestañas públicas extra (`kiosco`, `mayorista`, `logistica`, `Publicá tu lista`, etc.).

## Administración privada (CA-06→11)
- Panel admin **protegido**. **Autenticación real Firebase** (Email/Password); admin SOLO si `kilocal/admins/<auth.uid> === true`. **No auth anónima para admin.** No ocultar botones/URL como "protección".
- Admin: agregar/editar/eliminar mayoristas; activar/desactivar (sin perder datos); cargar/editar/eliminar productos; precios y cantidades; importar CSV/Excel si compatible; compra mínima; zonas; tarifas; consultar pedidos; estadísticas. `Publicá tu lista` vive acá.
- **Reglas de seguridad Firebase reales y aplicadas**: lectura pública de mayoristas/productos activos; **escritura solo admin**; `admins` no escribible por clientes; pedidos: crear como cliente, leer/actualizar solo admin; `estadoConfirmado` solo admin. **Probar CA-10/11: un visitante sin permisos NO puede crear/modificar/borrar; la escritura no autorizada debe ser RECHAZADA por reglas, no solo por UI.** No secretos en frontend. Si no podés aplicar reglas, dejá `BLOQUEADO` + pasos manuales exactos.

## Sistema de envíos (CA-17→23)
Cada mayorista tiene su propia config: dirección depósito, tarifa base, precio por km, modalidad **ida** o **ida y vuelta**, compra mínima, distancia máxima, zonas habilitadas. Tarifas las cargo yo.
- **ENVÍO = TARIFA BASE + (DISTANCIA DE RUTA × PRECIO POR KM).** **Distancia real por ruta, no línea recta.** Proveedor (Google Maps Directions / OSRM / Mapbox). **Modalidad ida y vuelta aplica el criterio configurado y se explica cómo se calculó.**
- **Sin distancia verificable → "Envío pendiente de confirmación". Nunca inventar tarifa/distancia; nunca mostrar costo confirmado si no se puede verificar.** Indicar **estimado** vs **confirmado**. **Fuera de zona habilitada → aviso y no envío confirmado.** Si no hay proveedor + key + verificación, marcar `BLOQUEADO` honesto.
- No se requiere crear flota propia. No se integran pagos todavía.

## Carrito y pedidos (CA-24→29)
- **Carrito independiente por mayorista.** Mostrar mayorista, productos, cantidades, subtotal, dirección, distancia estimada, envío, total estimado.
- **Pedidos separados por mayorista** (no mezclar). **Envío individual por mayorista.** Generar **WhatsApp al distribuidor correcto** (`wa.me/...` del mayorista) con mayorista, productos, cantidades, subtotal, dirección y envío estimado/confirmado. **No mezclar.** Modificar cantidades actualiza subtotal/total. **No marcar pedido confirmado solo por abrir WhatsApp.** Un error de conexión se muestra claro y **no simula éxito**. Persistencia + sync verificadas.

## Diseño, seguridad, productos
- Profesional, consistente, **móvil excelente**, carga rápida, precios legibles, sin botones decorativos, **sin productos ficticios como reales**, conservar identidad visual si sirve.
- Cada producto asociado a un mayorista (`mayoristaId`); no cruzar entre mayoristas; precios persisten; CSV válido importa, inválido informa errores sin corromper catálogo.
- Compatibilidad: **360px, 768px, 1366px**; sin scroll horizontal; botones táctiles; **sin errores JS críticos** en consola en el recorrido principal; cambios admin persisten tras recargar; no perder productos/pedidos.

## Criterios de aceptación medibles (38) — no terminar sin informe
Hay que **probar de verdad** y marcar cada criterio `CA-01..CA-38` con: **APROBADO** (probado y funciona) / **RECHAZADO** (probado y falla) / **BLOQUEADO** (falta config externa) / **NO PROBADO**. No marcar aprobado algo que solo parece. Generar informe con: código · resultado · prueba realizada · evidencia · corrección necesaria. **Ejemplos duros:** CA-04 número `5492645252045` (no `5492646204892`); CA-05 mensaje exacto; CA-11 escritura no autorizada rechazada por reglas; CA-19 base 1000 + 100/km ×10 km = 2000; CA-24 dos mayoristas → dos pedidos; CA-31 3 tamaños; CA-38 no perder datos. **Pedir por escrito: proyecto confirmado, admin Firebase + UID + reglas aplicadas + prueba de rechazo, proveedor de distancia + key, y acceso a navegador real.** Si no se puede verificar, marcar `BLOQUEADO`/`NO PROBADO`, no inventar.

## Orden de ejecución
1. Inspeccionar todos los archivos + arquitectura. 2. Listar errores/riesgos. 3. Backup. 4. Implementar cambios directamente. 5. Conservar lo útil. 6. **No inventar. No pagos. No flota propia. No publicaciones libres. No afirmar terminado sin probar.** 7. Si falta config manual de Firebase (admin/UID/reglas/proveedor de ruta), explicar EXACTAMENTE qué hay que hacer. 8. **Entregar informe con los 38 criterios evaluados + pendientes claros.**

## Mis correcciones de hoy (ya incorporadas arriba)
1. `Publicá tu lista` actualmente solo en **Catálogo** y **Mi pedido** → **mover al panel de administración**, sacar de público; aparece en **Mayoristas** solo cuando el admin lo publica.
2. Al presionar abre **`5492646204892`** → **debe ser `5492645252045`**.
3. Mi número: `2645252045` → `wa.me/5492645252045`. El botón público correcto es **"Sumate a KILOCAL"** → `wa.me/5492645252045`; `Publicá tu lista` es **admin-only**.
