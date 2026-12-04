# KILOCAL69 — Admin real + Firebase (pasos manuales, NO verificado)

Esto NO está probado. No metas contraseñas/secretos en el frontend. No uso claves que no me diste.

## Por qué hace falta
El `index.html` actual usa **solo `signInAnonymously`** y no hay `signInWithEmailAndPassword`, ni admin-uid, ni reglas `admin`. Sin esto, **CA-06→CA-11 no se pueden cumplir ni verificar**. No considero la auth anónima como protección de admin (igual que el encargo).

## Pasos en Firebase Console (proyecto `kiosco-8ae45`, o uno nuevo)
1. **Authentication → Sign-in method**: habilitar **Email/Password**.
2. Crear el usuario admin (email + clave **fuerte**, NO en el repo/frontend).
3. **Authentication → Users**: copiar el **UID** de ese usuario.
4. **Realtime Database → Data**: crear nodo `kilocal/admins/<UID>: true` (ajustar namespace si el app usa otra raíz que no sea `/kilocal`).
5. **Realtime Database → Rules**: pegar `firebase-rules-kilocal.json`, ajustar namespace, **Publish**.
6. En el app, agregar login admin real: `firebase.auth().signInWithEmailAndPassword(email, pass)` y mostrar admin SOLO si `kilocal/admins/<uid> === true`. Quitar la pestaña `Publicá tu lista` / pestaña `mayorista` pública.
7. **Probar CA-11**: con usuario sin permisos, intentar `set/update/remove` en `mayoristas/productos` → debe **rechazar**. No basta con ocultar botones.

## No verificado aquí
No pude aplicar reglas ni autenticar admin desde este entorno (sin proyecto Firebase activo + sin admin creds + CDP cerrado). Queda como **BLOQUEADO** hasta que lo apliques y pruebes.

## Si querés que YARVIS implemente el resto
Confirmar: (a) proyecto (`kilocal69` vs canónico `kilocal`), (b) que creaste admin + UID + reglas, (c) proveedor de **distancia por ruta** (Google Maps Directions / OSRM / Mapbox) + API key (NUNCA pegada acá), (d) namespace Firebase real. Recién ahí implemento + pruebo + entrego informe con CA-XX reales.
