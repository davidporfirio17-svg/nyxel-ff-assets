# Guía de continuidad — NYXEL Free Fire 2D Engine

**Actualizada:** 30 de noviembre de 2026  
**Proyecto local:** `/home/ubuntu/nyxel-engine`  
**Worker dedicado:** [`nyxel-ff-2d-engine`](https://nyxel-ff-2d-engine.davidporfirio17.workers.dev/)  
**Estado:** el lookup funciona; la generación automática del personaje vestido todavía no está validada ni implementada.

## 1. Objetivo del proyecto

Construir, primero fuera de la IPA, un motor que acepte el UID y la región de Free Fire, consulte el perfil, obtenga las prendas del jugador, identifique sus IDs y assets reales, ensamble una figura frontal 2D de cuerpo completo con fondo transparente y la muestre.

La interfaz debe conservar dos paneles separados: arriba, el render original entregado por el endpoint de outfit; abajo, el modelo 2D y el estado de construcción. El panel inferior debe acabar mostrando el personaje vestido del UID. No debe presentarse una base provisional ni una lista de texturas como si fueran el personaje terminado.

## 2. Arquitectura y límites de seguridad

El motor trabaja en un Worker nuevo e independiente: `nyxel-ff-2d-engine`. La IPA no forma parte de este trabajo todavía. El Worker consulta el perfil mediante `nyxel-freefire-outfit-api`, usando `source=bhau2`, y lee los manifiestos de assets del repositorio público `nyxel-ff-assets`.

**No tocar, editar ni desplegar** los Workers `dz` (DZ normal) ni `dz-holograma`. No modificar la IPA ni cambiar la configuración, permisos o exposición pública de R2. Las inspecciones anteriores de R2 fueron de solo lectura; no se alteraron objetos. Mantener las credenciales fuera del código, del README, de logs y de esta guía. No pegar API keys en prompts, commits ni enlaces; actualizarlas únicamente como secretos del Worker/proveedor. Si una key se considera expuesta, rotarla con el proveedor y actualizar el secreto correspondiente de forma segura.

## 3. Qué está implementado

La página del Worker acepta UID y región y consulta `/api/profile/{uid}?region={region}&source=bhau2`. Resuelve nombres de prendas contra `items.json`, busca candidatos en `catalog.json` y muestra una traza de los pasos. El render original del proveedor se mantiene en un panel superior separado. El panel inferior conserva una figura técnica provisional y explica qué se está resolviendo; aún no es el resultado vestido.

El Worker también contiene un compositor Canvas 2D manual. Acepta una base y capas PNG/WebP transparentes, permite posicionarlas y ajustar escala, giro, opacidad y orden, y exporta PNG transparente o una escena JSON. Este compositor **no** convierte automáticamente texturas UV en ropa, no extrae modelos 3D de Unity ni viste por sí solo el avatar consultado.

La ruta pública `/` y `/health` respondió HTTP 200. `node --check cloudflare_worker.js` pasó en la verificación registrada. Un error de JavaScript que impedía iniciar una consulta por UID ya fue corregido: la página usaba una variable que solo existía en el módulo del Worker antes del `try/catch`.

## 4. APIs, assets y UID de prueba

- Perfil de prueba: UID `64466722`, región `US` (Norteamérica). El perfil observado fue `DavizinGod`, nivel 79, con seis prendas y `characterId: Alok`.
- Endpoint de perfil: `https://nyxel-freefire-outfit-api.davidporfirio17.workers.dev/api/profile/{uid}?region={region}&source=bhau2`.
- Endpoint del render original: `https://nyxel-freefire-outfit-api.davidporfirio17.workers.dev/api/outfit/{uid}?region={region}&source=bhau2`.
- Manifiestos: [`items.json`](https://raw.githubusercontent.com/davidporfirio17-svg/nyxel-ff-assets/main/items.json) y [`catalog.json`](https://raw.githubusercontent.com/davidporfirio17-svg/nyxel-ff-assets/main/catalog.json), del repositorio [nyxel-ff-assets](https://github.com/davidporfirio17-svg/nyxel-ff-assets).
- El catálogo local auditado tenía aproximadamente 8.501 entradas de texturas y 473 valores de bundle. Una coincidencia de nombre, archivo, textura o ícono **no** demuestra que exista una malla compatible.
- El endpoint de outfit había entregado un PNG de 1024 × 1024 en una consulta anterior, pero después respondió HTTP 429. No repetir llamadas reales al endpoint de outfit hasta tener motivo para pensar que el límite temporal se levantó. El perfil sí se consultó correctamente después. Para pruebas de interfaz usar respuestas simuladas si no hace falta volver a pedir el render.

## 5. Lo comprobado sobre los IDs y los bundles

Los seis IDs observados para el UID de prueba son:

- `211000559` — Flaming Hollowface, cabeza/cabello. Hay candidatos de textura relacionados con los bundles 359 y 440, pero los inventarios de esos bundles no encontraron mallas.
- `211000045` — Asian Scarf. Sin candidato de archivo enlazado con confianza en el catálogo local.
- `204000103` — Angelic pants. Candidato: `outfits/200_male_bottom_cos_downjacket_obt7Th_d.webp`.
- `205000133` — Dunk Master Shoes. Candidato directo: `outfits/489_male_shoe_cos_basketball_d.webp`.
- `214000104` — Delta Flameborn, facepaint. Sin candidato enlazado con confianza.
- `203000150` — Golden Proof. Sin candidato enlazado con confianza.

Los archivos `outfits/*.webp` inspeccionados son atlas/mapas UV sobre fondo opaco, no recortes transparentes listos para dibujar encima del cuerpo. La textura del pantalón `204000103` se probó sobre `male_bottom` de `avatar_27`: no coincide la distribución UV y apenas aparece un fragmento. No usar esa combinación para un render final.

`optionalab_200` tiene muchos meshes, pero su renderer skinned observado apunta a `StreamerGuy_A03`, con un solo hueso. El mesh revisado es una pieza baja/ancha y no acredita ser el pantalón del ID. `optionalab_489` no tiene `SkinnedMeshRenderer` y contiene sobre todo VFX/previews; no acredita una malla de zapatos compatible. Los bundles 359 y 440 mostraron texturas/materiales, pero no meshes en sus inventarios conocidos.

## 6. Avatares: qué significa “base provisional”

`avatar_27` (ParkourGuy) es, por ahora, la evidencia local más clara de una figura masculina de cuerpo completo: tiene piezas separadas para torso, parte inferior, zapatos, cabeza y cabello, además de texturas y rig. Se generó un preview frontal técnico. **No está validado como Alok, como cuerpo genérico ni como base compatible con los IDs del UID.** No cambiar esa advertencia ni mostrarlo como el personaje final.

`avatar_30` (SwatGuy) tiene materiales/texturas de cuerpo, pero su renderer observado declara dos huesos y su orientación/volumen requieren validación. `avatar_31` (Professor) tiene un mesh humano con siete huesos y texturas corporales; todavía falta verificar un render frontal completo. Otros bundles inspeccionados incluyen accesorios, props o VFX, o siguen sin analizar por cifrado/errores de compresión. Ningún mapeo de `characterId` a base está validado.

En R2 se contabilizaron 71 objetos con prefijo `bundle/personajes/optionalab_avatar_*` y 1.132 objetos bajo `nyxel-bundles/gameassetbundles/`. El dominio público `r2.dev` está desactivado y no hay dominios personalizados. Estos conteos no prueban que cada objeto sea un avatar o una prenda.

## 7. Bloqueo actual de transferencia de R2

Se logró leer desde Cloudflare API un objeto de R2 con un GET de solo lectura: `optionalab_avatar_34...`, de 1.450.260 bytes. El resultado se serializó como base64 en la salida de herramienta, pero no llegó a un archivo local utilizable. Se intentó un receptor HTTP temporal en el sandbox para transferir esos bytes; la red de herramientas respondió 403 y bloqueó la petición. El receptor se cerró y se confirmó que no quedó ningún archivo parcial.

La siguiente sesión debe resolver una vía **privada y autorizada** para pasar solo los bundles necesarios al entorno de inspección. Opciones a evaluar: una función de exportación/descarga de archivos soportada directamente por Cloudflare MCP, o credenciales de acceso S3 de R2 limitadas y temporales usadas desde el sandbox, o una URL firmada de corta duración si el entorno y las políticas la permiten. No habilitar `r2.dev`, no abrir el bucket, no publicar bundles privados y no enviar archivos a un servicio de terceros. Si ninguna vía autorizada está disponible, registrar el bloqueo y avanzar con los bundles ya locales.

## 8. Archivos principales del proyecto

- `cloudflare_worker.js`: HTML, UI, lookup por UID, resolución de IDs, composición manual y estados del visor.
- `README.md`: registro técnico detallado y verificaciones anteriores.
- `asset_resolver.py`: resolución de nombres/IDs contra manifiestos; produce candidatos, no validación de mallas.
- `resolver_test_64466722.json` y `sample_profile_64466722.json`: resultado y fixture del UID de prueba.
- `bundle_inspector.py`: inventario UnityPy de objetos, meshes, renderers, materiales y referencias.
- `bundle_inventory.json`, `avatar_*_inventory.json`: inventarios estructurales de bundles ya analizados.
- `bundles/`: bundles Unity recuperados localmente. Consultar `find bundles -maxdepth 1 -type f` antes de intentar descargar de nuevo.
- `avatar_27_front_preview.png`, `avatar_27_textured_preview.png`: previews técnicos; ninguno es el outfit final del UID.
- `avatar27_obj/`, `avatar27_textures/`, `avatar30_obj/`, `avatar31_obj/`: mallas exportadas/texturas de referencia existentes.
- `/tmp/nyxel-audit/`: manifiestos e imágenes descargados para auditoría; es almacenamiento temporal, no asumir que sobreviva indefinidamente.
- `/tmp/nyxel-engine-audit.md`: notas históricas adicionales si siguen presentes.

Comandos útiles desde `/home/ubuntu/nyxel-engine`:

```bash
node --check cloudflare_worker.js
python3 bundle_inspector.py bundles/optionalab_200.unity3d bundles/optionalab_489.unity3d --output bundle_inventory.json
```

Para volver a ejecutar el resolver con el fixture, revisar primero las rutas locales de manifiestos; en la auditoría estaban en `/tmp/nyxel-audit/assets/` o `/tmp/nyxel-audit/manifests/` según la etapa. Ejemplo:

```bash
python3 asset_resolver.py \
  --profile sample_profile_64466722.json \
  --items /tmp/nyxel-audit/assets/items.json \
  --catalog /tmp/nyxel-audit/assets/catalog.json \
  --available-bundles 200,359,440,489 \
  --output resolver_test_64466722.json
```

`--available-bundles` solo indica que se localizó un bundle con ese número; no afirma que el bundle contenga la geometría de la prenda.

## 9. Plan de trabajo recomendado

1. **Resolver transferencia privada.** Probar una vía autorizada para bajar uno o pocos bundles de R2 al directorio local. Verificar tamaño, hash y encabezado UnityFS, conservar el objeto original y no cambiar permisos del bucket.
2. **Buscar una prenda verificable.** Empezar por `204000103` o elegir un ID con una asociación más clara. Inspeccionar el bundle y confirmar que contiene una malla de la parte correcta, material y UV correspondientes a la textura. No bastan nombres coincidentes ni un ícono.
3. **Validar una sola pieza de extremo a extremo.** Extraer malla y textura, confirmar orientación, UV, rig/huesos y slot de equipamiento. Renderizar una vista frontal transparente de esa única pieza o aplicarla a un cuerpo compatible. Documentar el resultado antes de avanzar.
4. **Encontrar la base del personaje.** Comparar avatares compatibles y validar qué cuerpo corresponde al `characterId` recibido. Usar Alok solo cuando la malla/base esté corroborada; diseñar el mapeo para que dependa del personaje, no de `avatar_27` fijo.
5. **Render local reproducible.** Implementar una canalización verificable que use geometría/materiales/UV/pose, exporte PNG frontal con alpha y no dependa de superponer al azar imágenes UV. Asegurar cuerpo completo, encuadre estable y transparencia.
6. **Integrar en el Worker nuevo.** Solo después de validar una prenda y una base, conectar la selección automática y mostrar progreso real. Mantener el render original arriba, independiente del PNG 2D generado abajo. Mostrar estados de error y no anunciar “generado” hasta que exista una imagen final válida.
7. **Probar antes de desplegar.** Usar fixtures/simulaciones para evitar rate limits; validar móvil, respuestas HTTP, CORS, timeout y PNG transparente. Revisar diff y `node --check`. Desplegar únicamente `nyxel-ff-2d-engine` si hay una mejora funcional validada.

## 10. Prompt para retomar en otra sesión

Puedes copiar este bloque al iniciar una sesión nueva y adjuntar esta guía si el entorno no conserva los archivos:

> Continúa el proyecto NYXEL Free Fire 2D Engine usando `GUIA_CONTINUIDAD.md` y `README.md` como contexto. Objetivo final: introducir UID/región, conservar el render original del endpoint en el panel superior y generar debajo una figura 2D frontal, de cuerpo completo, fondo transparente y vestida con las prendas reales del UID. El Worker de trabajo es `nyxel-ff-2d-engine`; nunca toques `dz`, `dz-holograma`, la IPA ni la configuración pública de R2. El lookup de perfil `source=bhau2` funciona; el endpoint de outfit dio HTTP 429, así que evita repetirlo hasta que sea seguro. Ya se comprobó que las texturas del catálogo son mapas UV, no sprites; `204000103` aplicado a `avatar_27` no coincide y debe descartarse como resultado. `avatar_27` es provisional y no está validado como Alok. La tarea inmediata es encontrar una transferencia privada autorizada de uno o pocos bundles R2 al sandbox, inspeccionar la malla real de una prenda y validar una sola pieza de extremo a extremo antes de escribir o desplegar una integración. No incluyas ni imprimas API keys; no publiques bundles privados. Informa de cada prueba y conserva evidencia en archivos.

## 11. Criterio para considerar el motor terminado

El motor solo cumple el objetivo cuando para un UID real puede demostrar: perfil y personaje correctos; IDs de prendas resueltos; mallas/UV/materiales compatibles verificados; selección de base dependiente del personaje; render inferior frontal, completo, transparente y con prendas aplicadas; render original superior preservado; errores/rate limits claros; y pruebas reproducibles. Hasta entonces, el visor debe marcar el resultado como provisional o pendiente.
