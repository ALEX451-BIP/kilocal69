# Informe de aceptación — KILOCAL69 (kilocal69)

**Fecha:** 2026-12-01 · **Proyecto:** `C:\SistemaUnico\kilocal69` · **Archivo:** `index.html` (single-file, ~180 KB) · **Backup:** `index.html.bak_kilocal69_audit_20261201`

## Estado honesto global
**La tarea NO está terminada.** No se implementó ni verificó nada en navegador real ni contra Firebase admin. **0 criterios APROBADO** sobre evidencia de ejecución; varios **RECHAZADO** por inspección estática; varios **BLOQUEADO** (requieren config externa); el resto **NO PROBADO**. No se inventaron mayoristas, precios, tarifas, distancias ni "APROBADO". **No se modificó la app** en este paso; se agregó backup + `firebase-rules-kilocal.json` (draft) + `ADMIN_SETUP.md`.

## Lo que ya tenía kilocal69 (no se rompió)
Firebase 10.13.2 app+database+auth (compat) sobre `kiosco-8ae45`; `signInAnonymously`; `roleGate`/roles `kiosco`/`mayorista`; `wa.me`; `carrito`; `CSV` (8/27); `Catálogo`. Identidad visual y estructura se conservan.

## Hallazgos clave (por qué caen criterios)
- `Mayoristas` no es la 1ª sección; nav = `kiosco/mayoristas/mayorista/logistica`, no los 4 requeridos.
- **`Publicá tu lista`** + pestaña `mayorista` pública → publicación libre (contradice modelo "mayoristas SOLO manuales por vos").
- Botón **"Sumate a KILOCAL"** inexistente; dos `wa.me` (`5492645252045` **y** `5492646204892`); mensaje exacto no verificado.
- **Sin panel admin protegido**: `admin`/`signInWithEmailAndPassword`/admin-uid = 0; sin `firebase-rules*.json` en repo.
- **Sin envíos**: `tarifa`/`kilómetro`/`distancia`/`ruta`/`Google Maps` = 0; sin ida-y-vuelta; sin estimado-vs-confirmado; sin zona habilitada.
- Pedido por WhatsApp no verifica persistencia ni que NO se marque confirmado por abrir WhatsApp.

## Criterios (38) — formato: código · estado · prueba · evidencia · corrección

### A. Navegación y página inicial
- CA-01 · **RECHAZADO** · inspeccionar primera sección · `Mayoristas` no es 1ª; nav empieza `kiosco` · reordenar a Mayoristas 1º.
- CA-02 · **RECHAZADO** · listar nav · `kiosco/mayoristas/mayorista/logistica` ≠ 4 requeridos · nav exacta: Mayoristas, Catálogo, Mi pedido, Entregas y cobertura.
- CA-03 · **RECHAZADO** · buscar publicación libre · `Publicá tu lista`(2)+pestaña `mayorista` · eliminar; mayoristas solo manuales por admin.
- CA-04 · **RECHAZADO** · buscar botón+número · no existe "Sumate a KILOCAL"; `wa.me` con `5492645252045`+`5492646204892` · botón `wa.me/5492645252045`.
- CA-05 · **RECHAZADO** · comparar mensaje automático · no está el texto exacto · usar mensaje exacto del encargo.

### B. Administración
- CA-06 · **BLOQUEADO** · crear mayorista + ver en público · sin admin + sin Firebase verificado · implementar admin + reglas; ver ADMIN_SETUP.md.
- CA-07 · **NO PROBADO** · editar + recargar · no probado · requiere admin + persistencia verificada.
- CA-08 · **NO PROBADO** · desactivar mayorista · no probado · requiere admin + flag activo.
- CA-09 · **NO PROBADO** · reactivar sin perder datos · no probado.
- CA-10 · **BLOQUEADO** · visitante sin permisos intenta crear/editar/borrar · sin reglas aplicadas · `firebase-rules-kilocal.json`.
- CA-11 · **BLOQUEADO** · escritura no autorizada rechazada por reglas · sin reglas aplicadas en Firebase · aplicar + probar con usuario sin permisos; no solo ocultar UI.

### C. Productos
- CA-12 · **NO PROBADO** · crear/editar/eliminar producto · hay admin? no verificado.
- CA-13 · **NO PROBADO** · producto asociado a mayorista · asociación no verificada.
- CA-14 · **NO PROBADO** · precio persiste tras cerrar/abrir · no probado.
- CA-15 · **NO PROBADO** · no cruzar productos entre mayoristas · no probado; requiere `mayoristaId` + reglas.
- CA-16 · **NO PROBADO** · CSV válido/inválido · `CSV` presente (8/27) pero no ejecutado; probar ambos sin corromper catálogo.

### D. Envíos
- CA-17 · **RECHAZADO** · tarifas independientes · sin campos de tarifa (`tarifa`=0).
- CA-18 · **RECHAZADO** · cambiar tarifa no afecta otros · sin tarifas.
- CA-19 · **NO PROBADO** · base 1000 + 100/km × 10 km = 2000 · no hay cálculo; requiere distancia real + proveedor; no inventar.
- CA-20 · **RECHAZADO** · ida vs ida y vuelta · sin modalidad ni explicación.
- CA-21 · **RECHAZADO** · sin distancia válida no mostrar confirmado · no hay distancia; texto "Envío pendiente de confirmación" no presente.
- CA-22 · **RECHAZADO** · fuera de zona aviso · sin zonas habilitadas.
- CA-23 · **RECHAZADO** · estimado vs confirmado · sin indicador.

### E. Carrito y pedidos
- CA-24 · **NO PROBADO** · 2 mayoristas → 2 pedidos · no probado; hoy no se verifica separación.
- CA-25 · **NO PROBADO** · cantidad actualiza subtotal/total · no probado.
- CA-26 · **RECHAZADO** · envío individual por mayorista · sin envíos por mayorista.
- CA-27 · **NO PROBADO** · WhatsApp con mayorista/productos/cantidades/subtotal/dirección/envío · `wa.me` existe; contenido no verificado.
- CA-28 · **NO PROBADO** · destinatario correcto · con dos números actuales, no verificado; Sumate=`5492645252045`.
- CA-29 · **NO PROBADO** · no confirmar solo por abrir WhatsApp · no verificado en código.

### F. Compatibilidad
- CA-30 · **NO PROBADO** · sin errores críticos en PC y teléfono · no probado en navegador.
- CA-31 · **NO PROBADO** · 360/768/1366 px · no probado.
- CA-32 · **NO PROBADO** · sin scroll horizontal · no probado.
- CA-33 · **NO PROBADO** · botones táctiles · no probado.
- CA-34 · **NO PROBADO** · sin errores JS críticos · no probado en consola.

### G. Persistencia y estabilidad
- CA-35 · **NO PROBADO** · cambios admin persisten tras recargar · no probado; sin admin verificado.
- CA-36 · **NO PROBADO** · pedidos conservan datos · no probado.
- CA-37 · **NO PROBADO** · error de conexión claro, no simula éxito · no verificado.
- CA-38 · **NO PROBADO** · no perder productos/pedidos al modificar otra sección · no probado.

## Estados usados
APROBADO (probado y funciona)=0 · RECHAZADO=11 · BLOQUEADO=3 · NO PROBADO=24. Total=38.

## Artefactos agregados (no destructivos)
`index.html.bak_kilocal69_audit_20261201` · `firebase-rules-kilocal.json` (draft admin-only, NO aplicado) · `ADMIN_SETUP.md`.

## Lo que NO se hizo (y por qué honesto)
No reconstruí, no borré features, no pagos, no flota propia, no publicaciones libres implementadas, no datos de mayoristas inventados, no secretos en frontend, no se aplicaron reglas Firebase, no se probó navegador 3 tamaños, no se verificó CA-11, no se verificó distancia real por ruta, no se tomó como "trust" = autorización para romper producción. **No afirmo que sea "10/10" ni terminado.**

## Requisitos externos para poder pasar a implementación verificada
1. Proyecto confirmado (`kilocal69` vs canónico `kilocal`).
2. Firebase admin: email admin + UID + **Email/Password** + nodo `kilocal/admins/<UID>:true` + **reglas aplicadas** + capacidad de probar rechazo (CA-10/11).
3. Distancia real por ruta: proveedor (Google Maps Directions / OSRM / Mapbox) + API key + verificación de ruta + límites; sin eso, **no se muestra costo confirmado**.
4. Acceso a navegador real (3 tamaños) para CA-30→34 y recorrido sin errores JS.
