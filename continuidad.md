# Continuidad — Radar Emprende (antes Radar Pyme)

## 2026-12-08 — respuesta de CORFO a la AH004T0008155 archivada (desde la sesión «Raíz»)

### Hecho
- La respuesta del 30-11 a la aclaración AH004T0008155 llegó reenviada por CORFO el 07-12 (Gmail 1a251f00c6bbaab2).
  Archivada en `data-raw/transparencia/corfo-AH004T0008155/`: carta de respuesta y una resolución adjunta («SLI_RE_22_04_2024_00073
  CIERRA INSTRUMENTOS DE FINANCIAMIENT…», por su nombre de archivo). Sin el acuse. No leídas.

### Pendiente
- Leer la carta y la resolución (en el sandbox, material de terceros) y cotejar con los tres puntos de la aclaración
  (comuna, «Localización», programas regionales; entrada del 02-11). Con eso, decidir si se reclama al CPLT.

### Estado del repo
- Solo cambia esta continuidad. `data-raw/` sigue fuera de git.

## 2026-12-04 — respuesta de SERCOTEC a la AH012T0003223 (desde la sesión «Raíz»)

### Hecho
- Respuesta del 23-11 (carta G.G. N° 320, firmada por Gerhard Brandt Jara por orden del gerente general) archivada en
  `data-raw/transparencia/sercotec/AH012T0003223/`: carta, `Beneficiarios_Crece_Antofagasta_x_comuna_2023.xlsx`,
  `Respuesta_punto_3___Transparencia_3223.xlsx` y acuse. Registro: `transparencia/solicitudes.csv`, estado `parcial`.
- Qué trae, punto por punto de la solicitud:
  1. Crece por comuna, postulaciones y beneficiarios por separado: no lo entrega. Remite al Explorador Territorial
     (explorador.sercotec.cl, «Presupuesto y Cobertura Comunal»), 2023-2025; 2026 en adjudicación. Adjunta un
     ejemplo exportado: Antofagasta 2023, 7 comunas, 81 adjudicados, $405.000.000 (filtro «Estado del Proyecto es
     Adjudicado»). Si el Explorador da las postulaciones por separado: no verificado.
  2. Monto total por convocatoria: dice que ya se remitió en la 3197 y precisa que el monto de Crece regular es
     «máximo y único» de $5.000.000, y de $9.000.000 en Crece Sostenible desde 2025. En el ejemplo, cada comuna da
     exactamente $5.000.000 por adjudicado.
  3. Rendición aprobada: planilla de Crece oferta regular, por región, 2023-2025 («rendido 100 % del subsidio
     aprobado»); nota de O'Higgins: excluye 343 beneficiarios FNDR 2023. Sin comuna ni 2026.
- Cotejo con el amparo C16118-26 (fundamentos de la entrada del 16-11):
  - (1) monto total: no viene; la frase «máximo y único» permite calcular el total de Crece regular, pero no separa
    las convocatorias de Crece Sostenible y no dice nada de los otros cinco programas.
  - (2) rendición aprobada: viene solo para Crece regular, por región; faltan los otros cinco programas de la 3197
    (Emprende, Abeja, Mejora Negocios, Almacén, Modo Empleo), la comuna y 2026.
  - (3) Crece por comuna y las 106 convocatorias: remite a una fuente pública, con un solo ejemplo.
  - Veredicto: trae parte de lo omitido, solo de Crece. El resto del amparo sigue sin respuesta.

- Decisión de Sergio, 04-12: «lo de sercotec no lo escales». No se avisa al CPLT en el C16118-26 ni se presenta
  amparo por la 3223. Se descartó avisar (recomendación de Claude). La fila de la 3223 queda `cerrada` en el registro.

### Pendiente
- El C16118-26 sigue su curso en el CPLT sin aviso nuevo; las notificaciones llegan por correo.
- Bajar del Explorador la cobertura comunal de Crece 2023-2025 y ver si separa postulaciones de beneficiarios.

### Estado del repo
- Solo cambia esta continuidad. `data-raw/` sigue fuera de git.

## 2026-11-16 — amparo al CPLT por SERCOTEC AH012T0003197 (desde la sesión «Postulaciones»)

### Hecho
- **Amparo ingresado, rol C16118-26** (correo del CPLT, 16-11). Por respuesta incompleta a la AH012T0003197. Claude llenó el formulario en línea (extranet.consejotransparencia.cl, «Respuesta incompleta o parcial»); Sergio subió los adjuntos, completó el código de validación y lo envió. Notificaciones solo por correo a sergio.molina@terceraletra.cl.
- Fundamento (1.207 caracteres): (1) la carta G.G. N° 283 entrega el «monto máximo adjudicado por beneficiario», no el monto total; (2) faltan los beneficiarios con rendición aprobada; (3) en Crece, «Postulaciones_comuna» suma postulaciones y beneficiarios en 144 de 146 convocatorias (ej. 661989), y faltan 106 convocatorias en «Beneficiarios_comuna»; (4) la carta no invoca ninguna causal de reserva ni dice que lo omitido no exista; (5) cronología: el correo al encargado del 27-oct rebotó y la AH012T0003223 sigue pendiente. Las cifras salen de `investigacion/2026-10-27-transparencia-respuestas.md`, y el texto de la carta se leyó en `data-raw/`.
- Adjuntos: `ACUSE_RECIBO.pdf` (solicitud) y `_F__Respuesta_de_transparencia_3197.pdf`. El sistema rotuló el acuse como «Poder» y no permite cambiarlo, así que se aclaró en «Otros antecedentes».
- Decisión: se eligió presentar el amparo y no solo esperar la AH012T0003223. La alternativa descartada era confiar solo en la AH012T0003223. Es mejor porque deja a salvo la primera solicitud, cuyo plazo vencía hoy, y la cronología muestra que se agotó la vía directa. Para nosotros es más trabajo, por los dos trámites en paralelo, pero eso no decidió.

### Pendiente
- Seguir el rol C16118-26 en «Seguimiento de Casos» del CPLT. Las notificaciones llegan por correo.
- SERCOTEC AH012T0003223 vence alrededor del 24-nov. Si responde lo omitido, se avisa al CPLT en el C16118-26.
- CORFO AH004T0008055: el plazo del CPLT vence alrededor del 19-nov (cálculo propio), si la aclaración AH004T0008155 no llega antes.

### Estado del repo
- Solo cambia esta continuidad. `data-raw/` sigue fuera de git.

## 2026-11-02 — respuesta de CORFO a la AH004T0008055 (desde la sesión «Licitaciones»)

### Hecho
- **CORFO respondió el 29-oct** (correo del Portal, 23:57; carta de Fiscalía firmada el 29-oct). Bajada por Sergio el
  02-11 y extraída en `data-raw/transparencia/corfo-AH004T0008055/` (ignorado por git), **sin el acuse**, que trae datos
  del solicitante. Archivos: carta PDF (2 págs.) y `AH004T0008055.xlsx`.
- La carta dice que se entrega «la lista de proyectos postulados, con la información disponible… desagregada
  únicamente por región». La planilla: 22.421 postulaciones de Semilla Inicia (14.048), Semilla Inicia mujeres
  (3.694), Semilla Expande (3.597) y Semilla Expande mujeres (1.082), 2023-2026, una fila por proyecto, con estado,
  condición de término (incluye CIERRE ANTICIPADO 15 y DESISTIMIENTO POSTCOMITE 97), montos postulados y aprobados,
  fechas de informe final (606 con fecha de aprobación), total pagado, rendido aprobado y devolución.
- Lo pedido que se puede reconstruir por región: postulaciones, adjudicados, monto, informe final aprobado y término
  anticipado. **Falta:** (a) la comuna (ni la entregan ni declaran expresamente que no exista, como se pidió); (b) los
  «programas regionales de apoyo al emprendimiento y a empresas de menor tamaño», que no vienen ni se mencionan;
  (c) qué es «Localización»: 16.285 filas dicen «Metropolitana» y 1.318 «Direccion Regional Metropolitana»; si es el
  domicilio del postulante o la oficina que tramita, **no verificado** (73 % en la RM hace dudar).

- **Solicitud de aclaración AH004T0008155** (Sergio eligió aclaración), ingresada el 02-11 por el Portal: (a) comuna
  por código de proyecto o agregada, o declaración expresa de que no existe; (b) qué es «Localización»; (c) los
  programas regionales o cuáles cuenta CORFO en esa categoría. Claude llenó el formulario; Sergio completó el captcha y
  envió. Un primer intento se perdió porque el portal comparte la sesión entre pestañas (se había llenado la del MINVU
  en otra pestaña).

### Pendiente
- Acuse de la AH004T0008155 por correo; respuesta en 20 días hábiles, ~30-nov (cálculo propio). El plazo del CPLT por
  la AH004T0008055 (~19-nov) sigue abierto si la aclaración no llega a tiempo.
- Cotejo y cifras a `investigacion/` y `datos/` según `solicitudes-transparencia.md` («Al recibir respuesta»).

## 2026-10-27 (tarde) — transparencia FOSIS y SERCOTEC, página nueva, portada de diario y deploy

### Hecho

- La corrida programada del 26-oct (run 40377211841) abrió el **PR #1** «corte 2026-08-eco-2026-09». Es el primer caso real del camino del pull request, que no se había probado: funciona. Solo cambia `datos/economia_res.json`, con el informe de Economía de septiembre (actualizado el 22-oct): agrega 2026-09 y no corrige meses anteriores. El Registro sigue en agosto porque datos.gob.cl todavía no republica el CSV.
- Cotejo propio contra la planilla bajada hoy (`figuras-y-cuadros-informe-res-septiembre-2026.xlsx`). Septiembre calza en las cuatro figuras: DO 1.565 (fig. 2); socios 22.523 = 13.978 H + 8.509 M + 36 s/d (fig. 6); solo mujeres 5.374, solo hombres 9.612, mixtas 2.294, s/d 30 (fig. 7); chilenas 15.014, extranjeras 2.007, mixtas 289, total 17.310 (fig. 9).
- Que los cortes no coincidan no rompe el sitio. Cada fuente rotula su propio tramo (`socios.ts` y `QuienLasCrea.tsx`), y `EmpresasCreadas.tsx` suma el DO solo hasta el corte del Registro (`doCubre`). En /quien-las-crea van a convivir «enero a septiembre» (socios) y «enero a agosto» (capital), cada uno con su rótulo.
- `.netlify/` ya no está en la raíz del repo; ese pendiente se cierra.
- El texto del PR dice «al aceptarlo, el sitio se publica», y hoy es falso: el sitio no está conectado a GitHub. Solo será cierto si se adopta la Action.

- **PR #1 fusionado** con el ok de Sergio (`5138fd4`).
- **Transparencia.** Con el ok de Sergio se bajaron con Chrome los 9 adjuntos a `data-raw/transparencia/{sercotec,fosis}/`, que queda fuera de git. Quedan copias en `Descargas`. El cotejo está en `investigacion/2026-10-27-transparencia-respuestas.md`:
  - FOSIS respondió completo, y la hoja `datos` reproduce exacto la hoja `tabla`.
  - Sercotec no entrega el monto total ni los terminados con rendición aprobada.
  - El desglose comunal de Crece trae los beneficiarios pegados en la hoja de postulaciones.
  - No hay RUT ni nombres en ninguna planilla.
  - Corfo 8055 sigue sin respuesta.
- Mi aviso de que Sercotec omitía Capital Semilla y Abeja era falso: vienen en la hoja «Emprende». Lo había deducido solo de los nombres de los archivos.

- **Decisiones de Sergio (27-oct):** sacar hoy la página nueva y escribirle a Sercotec, con el reclamo al CPLT como respaldo. Eligió las dos opciones recomendadas.
- **Página nueva `/fosis-y-sercotec`** («Cuántos postulan y cuántos quedan»).
  - Datos: `scripts/fomento.py` genera `datos/fomento_comuna.json` con 2023–2025 (2026 sigue en selección).
  - FOSIS va por programa y por comuna, sumado entre programas. El script lo controla, porque Semilla SyO atiende a personas en extrema pobreza.
  - Sercotec va por programa y región (Crece incluido) y por comuna (solo Emprende y Almacenes).
  - Controles: FOSIS reproduce su tabla resumen y los beneficiarios de Sercotec cuadran con cada convocatoria.
  - Alias nuevos en `comunas.py` (Puerto Saavedra, Treguaco, Paiguano, Chol Chol, «Otro lugar»). Los demás JSON siguen iguales; solo cambiaba la fecha, que se restauró.
  - El sitio quedó conectado en ruta, menú, portada, RouteMeta, index.html, prerender, Metodología, fuentes y pie, y `og.png` se regeneró.
- **Revisor:** aprobado con observaciones, todas aplicadas.
  - `solicitudes-transparencia.md` mandaba guardar los originales en una carpeta versionada. Corregido: los acuses traen el teléfono de Sergio.
  - Se agregó el rótulo «renuncias o restituciones» y se completó el texto de la regla n<5.
  - Las 8 comunas con menos de 5 postulaciones a Sercotec se publican con «n = k». La decisión está escrita con sus cuatro líneas en la nota de investigación.
- **Verificador:** la primera pasada dio FALLA. Había puesto «Semilla Modo Empleo» como parte de 2023–2025, pero sus 48 convocatorias son de 2026; lo tomé de la carta sin cruzarlo con los años. Faltaban además el pie y la imagen para redes, y el «—» de FOSIS. Todo corregido. Las cifras pasaron completas: 346 comunas comparadas celda por celda contra las planillas originales.
- `prerender.py` dejaba huérfano el servidor `vite preview` en Windows, y eso hizo fallar un build por `--strictPort`. Arreglado con `taskkill /T`.
- **Borrador del correo a Sercotec** en Gmail (sin enviar), dirigido a encargadodai@sercotec.cl. Pide tres cosas: Crece por comuna (ejemplo 661989), monto total adjudicado y terminados con rendición aprobada. Pasó el guardia de correo con un verificador.
- Borradores de Netlify: `6ae0f4fe…` (el primero) y `6ae0fa47664e56a3eb46a5c2` (con las correcciones).
- **Cambios editoriales de Sergio (tarde del 27-oct).** El verificador pasó cada borrador; el último es `6ae112d0041ef07e456b1eb3`.
  - **Mayúsculas:** SERCOTEC, FOSIS y CORFO en todo texto visible. También en los `_meta` de `corfo.py` y `fomento.py`. El componente `Corfo` y su archivo quedan igual.
  - **Titular de portada:** «Cómo nacen, crecen y se financian las pequeñas empresas de Chile.», elegido por Sergio. Lo marqué como sobreafirmación y él pidió aclararlo abajo. La bajada acota: el financiamiento medido es el de los fondos públicos, lo que se sigue es la situación ante el SII, y el crédito, las ventas y el empleo no están en los datos.
  - **Menú y pestañas con verbo, en tono de consultoría:** «Cuántas empresas nacen en cada comuna», «Quién crea las empresas y con cuánto capital», «Cuántos consiguen apoyo de FOSIS y SERCOTEC», «Cuántos emprenden en la informalidad».
  - **Títulos de página periodísticos, calculados de los datos:**
    - «7 de cada 100 postulaciones a SERCOTEC consiguen el fondo»
    - «Las mujeres son el 37,8 % de los nuevos socios»
    - «En 98 comunas no encontramos proyectos de CORFO». Dice «no encontramos» porque la ausencia sale de nuestro cruce con el SII: hay 235 proyectos sin comuna.
    - «Más de la mitad de los microemprendedores trabaja en la informalidad». La definición del INE exige no tener registro en el SII y tampoco contabilidad; el intervalo de confianza del 95 % va de 52,6 a 55,8 %.
  - **Tipografía, como experimento de la familia Radar:** Libre Caslon Text (400 y 700) en titulares y Public Sans en el texto, en reemplazo de Newsreader y Libre Franklin. Va autohospedada y la CSP no cambia. `og.png` se regeneró. Si a Sergio le convence, se lleva a Radar Circular y Radar CI.
  - El texto del post para LinkedIn y WhatsApp quedó en el chat (no está en el repo).
- **Portada de diario** (pedido de Sergio: «menos IA»).
  - Titular sin punto final, a todo el ancho, un poco más chico y con interlineado 1,16 (antes chocaban la q y la l).
  - Se quitaron los botones, la franja de indicadores y la grilla de tarjetas.
  - Las cifras van en una lista sin título, y las secciones en un sumario de dos columnas.
  - El gráfico parte a la altura de la primera línea de la bajada.
  - El verificador pasó.
- **Push** `5138fd4..87214b5`, con ok de Sergio.
- **Deploy de producción** `6ae126463c425ac82c85ddd2`, autorizado por Sergio, desde `--cwd sitio`. Costó 15 créditos y es el primer deploy de producción de la sesión.
  - El verificador en vivo pasó: los archivos son idénticos a `dist`, están las seis cabeceras de seguridad (corrige lo del 14-oct), el manifiesto tiene su tipo correcto, las redirecciones 301 funcionan, el 404 es real, los enlaces a GitHub responden 200 y la consola no tiene errores con la CSP en 9 rutas.
- Posts para LinkedIn, WhatsApp y Facebook entregados en el chat, con la línea de CORFO corregida.

- **Correo a SERCOTEC:** Sergio lo envió y rebotó (`550 5.7.1 XGEMAIL_0011 Command rejected`, filtro Sophos de sercotec.cl). Lectura no verificada: encargadodai@ no recibe correo externo. Sergio ingresó una **solicitud nueva por el portal, AH012T0003223**, el 27-oct (Crece por comuna, monto total y rendición aprobada). Registrada en `solicitudes-transparencia.md` §4 y en el calendario de `ESTADO.md`.
- **Repo público:** las notas internas pasaron a `privado/`, que está en `.gitignore` (commit `be455aa`).
  - Los originales íntegros quedaron en `privado/originales-2026-10-27/`, y `investigacion/2026-10-05-marcas-alternativas.md` se movió entera.
  - En los archivos públicos, cada pasaje dice «(movido a nota privada, fuera de git)».
  - Desde ahora, esos temas no se escriben en archivos versionados.
- **vite 8.3.2 → 8.3.5** (`d090efd`). Eran seis avisos de GitHub, todos del servidor de desarrollo; no afectaban al sitio servido. El build nuevo tiene el mismo texto y el mismo HTML en las 10 páginas, y solo cambian los hashes, así que no hizo falta otro deploy.
- **Aviso a la web de Tercera Letra:** quedó en su `TERCERA-LETRA-WEB-CONTINUIDAD.md`, commit local `ad962c0`, sin push. Dice que «cuántas siguen vivas» es falso (×6), que faltan FOSIS y SERCOTEC, que «Corfo» va en minúscula y que la captura está desactualizada.
- **Memoria** de esta sesión respaldada en el repo del arnés (`bac8363`, push hecho por Sergio): titulares con verbo, repo público sin temas internos, no deducir de nombres de archivo.
- Descartado por Sergio: la GitHub Action para publicar sola, porque se saltaría el guardia de deploy, que exige autorización expresa.

### Pendiente

- **SERCOTEC AH012T0003197:** si al ~12-nov no corrigió nada, reclamo al CPLT por respuesta incompleta antes del **16-nov** (cálculo propio).
- **SERCOTEC AH012T0003223:** responde hasta el **24-nov** (20 días hábiles, prorrogables 10; cálculo propio). Cuando llegue, va a `data-raw/transparencia/sercotec/` y se coteja; si trae Crece por comuna, se suma a `scripts/fomento.py`.
- **CORFO AH004T0008055:** sin respuesta; vence alrededor del **2-nov**. Desde ahí corre el plazo del reclamo por falta de respuesta.
- **Sergio:**
  - Antes de difundir y de decidir si se reescribe el historial de git, revisar la consulta pendiente que está en `privado/`.
  - Publicar los posts, que quedaron en el chat del 27-oct.
  - Probar el sitio en un teléfono físico.
  - Decidir la retención de `data-raw/` antes del 1-dic.
  - Cambiar el titular del dominio a la SpA.
  - Borrar las copias de los adjuntos en `Descargas`, que traen su teléfono.
- **Otra sesión de web-tercera-letra**, antes de su deploy del 28-oct: aplicar el aviso `ad962c0`.
- **Si la tipografía convence:** llevar Libre Caslon y Public Sans a Radar Circular y Radar CI.
- **Arnés:** `guard-push-continuidad` evalúa la continuidad del repo donde se abrió la sesión, no la del repo de `git -C`. Frenó un push de `~/.claude` hecho desde aquí y no ofrece cómo confirmarlo.
- Anotado sin cambiar, porque son patrones previos: la portada fecha «Datos generados» con la fecha de constituciones; las insignias N1/N2 son enlaces de 28×21 px; el buscador de comuna mide 40 px; el índice de memoria del revisor pesa 20,4 KB.
- Las redes pueden mostrar la imagen anterior hasta que refresquen su caché.

### Estado del repo

- Rama `main` = `origin/main`. Producción es el deploy `6ae126463c425ac82c85ddd2`, construido desde `87214b5`. Lo que se commiteó después no cambia el sitio: documentación y `package-lock` con vite 8.3.5, con salida equivalente salvo hashes.
- Quedan fuera de git, por diseño: `data-raw/` (incluye `transparencia/`), `privado/` y `sitio/dist`.
- No hay nada a medio camino.

## 2026-10-27 — aviso desde la sesión raíz: llegaron dos respuestas de Transparencia

Sesión raíz, solo lectura de Gmail. Nada se bajó ni se tocó en este repo. Sergio trabaja esto aquí.

### Hecho (leído en Gmail)

- **Sercotec AH012T0003197, respondida el 26-oct 16:48 (hora de Chile)**, hilo `1a179c201d4e00ab`. Adjuntos: `_F__Respuesta_de_transparencia_3197.pdf`, `Datos_Emprende_Crece_Almacen_Modo_Empleo_2023_al_2026.xlsx`, `Datos_Mejora_Negocios_2023_2024_2025.xlsx`, `ACUSE_RECIBO.pdf`. Contenido sin leer.
- **FOSIS AI004T0002258, respondida el 22-oct 16:09**, hilo `1a16504ac20015fe`. Adjuntos: `EE4D5AF7B2B1_RESPUESTA_TRANSPARENCIA_AI004T0002258.pdf`, `Base_Datos_AI004T002258.xlsx`, `16968655_RESPOSITIVA.odt`, `16968884_RESPOSITIVA.pdf`, `ACUSE_RECIBO.pdf`. Contenido sin leer.
- **Corfo AH004T0008055: sin respuesta** (acuse del 2-oct). Vence alrededor del 2-nov (20 días hábiles, cálculo propio que coincide con la entrada del 6-oct).
- No es de este proyecto: Corfo AH004T0008031 (Bienes Públicos 2020-2026) es de `patentes-ia`, respondida el 23-oct.

### Pendiente

- Bajar los adjuntos a `data-raw/` (fuera de git; retención antes del 1-dic). El conector de Gmail no baja adjuntos: Chrome o Sergio.
- Cotejar cada respuesta con lo pedido (postulantes, admisibles y adjudicados por región y comuna, 2023-2026). Si viene incompleta o denegada: amparo al CPLT en 15 días hábiles desde la notificación (cálculo propio, sin verificar feriados: FOSIS hacia el 12-nov, Sercotec hacia el 16-nov).
- Revisor antes de usar o publicar: las bases de beneficiarios pueden traer RUT o nombres.
- Lo que entre al sitio va junto con la corrección de cabeceras: borrador con `--cwd …\sitio`, verificador y un solo deploy con autorización nueva.
- **Conexión con GitHub (27-oct, Sergio pidió conectarla y después la postergó: «dejalo para otro día»).** Hay un
  bloqueo técnico: `npm run build` corre `scripts/prerender.py`, que usa Playwright con Chromium, y el build de Netlify
  no lo trae. Conectar el repo tal cual hace fallar cada build, o, con `build:sin-prerender`, saca todas las rutas con el
  `index.html` genérico (se pierden el SEO y las vistas previas). Además, conectar dispara un deploy de producción.
  - Elegido como recomendación: una GitHub Action que construye con Playwright y despliega con la CLI, solo cuando
    cambian `sitio/` o `datos/`, o a mano.
  - Descartada: conexión directa con Chromium instalado en el build de Netlify (no verificado que el servidor tenga las
    librerías).
  - Por qué es mejor para el producto: el resultado es idéntico al sitio verificado, con prerender y cabeceras.
  - Costo para nosotros (no decide): una sesión de trabajo; los créditos por deploy son los mismos.
  - Falta: ok de Sergio, secreto `NETLIFY_AUTH_TOKEN` en el repo (lo pone él) y autorización del primer deploy.
- Sigue pendiente el ok para borrar `.netlify/` de la raíz.

## 2026-10-14 — publicación en producción (con un error de cabeceras)

### Hecho

- Cuenta Netlify destrabada: período nuevo 12-oct → 11-nov. Saldo y consumo: nota privada, fuera de git.
- NIC ya delega a p05.nsone.net; HTTPS emitido (válido hasta 4-ene-2027).
- **Deploy de producción** `6acfa1f59f3f6616f9dfaa04` (autorizado por Sergio) desde `sitio/dist` del 6-oct (md5 idéntico, no se reconstruyó). radaremprende.cl en vivo.
- **Verificador: FALLA.** Error mío: lancé el deploy desde la raíz del repo y `netlify.toml` vive en `sitio/`, así que producción quedó sin CSP, X-Frame-Options, nosniff, Referrer-Policy ni Permissions-Policy, y el manifiesto sale como `application/octet-stream`. Lo demás pasa: http→https y www→apex con 301, 8 rutas en 200, 404 real sin canónica, og e íconos, celular sin desborde, md5 = dist, 0 errores de consola (medido sin CSP).
- Corrección probada en borrador (0 créditos) con `netlify deploy --dir=dist --site <id> --cwd …\sitio`: borrador `6acfa3ce170a342ef486c24b` trae todas las cabeceras y el manifiesto como `application/manifest+json`. Memoria `netlify-deploy-desde-sitio`.
- (movido a nota privada, fuera de git)

### Pendiente

- **Producción sigue sin cabeceras de seguridad.** Sergio difirió el segundo deploy al cierre: quiere hacer otros cambios antes y desplegar todo junto. Al retomar: cambios → build → borrador con `--cwd …\sitio` y verificador → `! touch ~/.claude/DEPLOY-AUTORIZADO` → un deploy de producción. **Claude:** mismo comando del borrador con `--prod`; después `curl -sI` de cabeceras y consola con CSP en vivo (verificador).
- **Sergio, ok pendiente:** borrar `.netlify/` suelto en la raíz del repo (sin seguimiento en git, creado por el deploy equivocado).
- **Otra sesión, patentes-ia:** revisar peso de portada y datos; iterar en local en vez de borradores cuando no dependa de Netlify.
- (movido a nota privada, fuera de git)
- Cerrado: `custom_domain` y alias www ya estaban en Netlify; delegación NIC comprobada.

### Estado del repo

`main`, sin cambios de código. Solo esta entrada de continuidad sin commitear. `.netlify/` sin seguimiento en la raíz.

### Incumplimientos

- Deploy de producción sin borrador previo con el mismo comando: costó un segundo deploy.

## 2026-10-06 — adversarial, audit de diseño y publicación

### Hecho

**Adversarial sobre publicar** (pedido de Sergio)
- **Sergio eligió el sitio indexable desde el 6-oct.** El contexto de esa decisión está en una nota privada, fuera de git.
- **Conectar Netlify a GitHub se salta `guard-creditos-netlify`** (un push a `main` publica y cobra). Decisión de Sergio: deploy a mano hoy. La conexión se decide con el primer PR mensual (~28-oct), con regla `ignore` en `netlify.toml`.
- Comprobado: datos al día (`actualizar.py`: sin publicación nueva, corte ago-2026). Las cifras de `eme8_limitantes` no aparecen en el sitio (búsqueda con control positivo en los 18 archivos).

**Dominio y Netlify**
- `ORIGEN = https://radaremprende.cl` en `RouteMeta.tsx` y `prerender.py`. `robots.txt` con la línea `Sitemap`.
- Sitio Netlify `radar-emprende` (id ed125311-2659-499e-a183-8fa974754d78), creado por Sergio. Zona DNS creada por Sergio: nameservers dns1–dns4.p05.nsone.net, puestos en NIC el 6-oct. El clasificador de permisos bloquea a Claude los cambios de DNS y dominio.

**Audit de impeccable** (subagente): 15/20, sin P0. Corregido:
- Peso: `fuentes.ts` ya no importa datos (`meta_fuentes.json` generado por `copiar-datos.mjs`); el prerender escribe todo al final (antes la portada ya renderizada servía de plantilla y sus modulepreload se copiaban a todas las páginas). Acerca y 404 no bajan datos; `fuentes` pasó de 176 KB a 3,4 KB.
- Táctiles de 44 px: menú, orden de tablas, menú lateral, sello N1/N2 (ahora enlace a `/metodologia#niveles`). `ScrollToTop` respeta anclas.
- 404 sin canónica ni og:url (el prerender lo controla). Letra mínima 12 px (incluye `.rc-ax`). Gris de gráficos `--c2` → `--c5` (3,5:1). Caption en la tabla de fuentes. Ejes de los múltiplos sin decimal.
- Portada: el indicador repetido (44,8 %) pasa a % de mujeres entre socios, desde `src/data/socios.ts`, compartido con /quien-las-crea. Indicadores en negro.
- /empresas-creadas: 3 límites a la vista (Registro, comuna tributaria, mes) + enlace; Metodología lista ahora los límites de cada serie. En /cohortes y /formales-e-informales no se recortó: sus advertencias definen la cifra.
- Detector mecánico: 0 hallazgos (con control positivo).

**Verificador** sobre el borrador de Netlify: FALLA (solo `.rc-ax` a 11,5 px) → corregido → PASA sobre el borrador 6ac53a080a35fedc4e29c4f2 (letra ≥ 12 px en 8 rutas a 320 y 1280, ejes sin solaparse, assets idénticos a `dist/`). Antes había pasado los otros 8 puntos: canónicas, 404 real sin canónica, chunks por página, 37,8 % igual en portada y /quien-las-crea, anclas, táctiles, cifras contra `datos/`, 0 errores de consola con la CSP real.

**Revisión web completa** (Sergio: «chequeaste en celular?… el logo al descargarlo en el celu… el og… todo»)
- Faltaba ícono de pantalla de inicio: `apple-touch-icon.png`, `icon-192/512.png`, `icon-maskable-512.png` (marca «ping» estática, punto rojo; `scripts/iconos.py` los regenera), `manifest.webmanifest` con Content-Type en `netlify.toml`, `theme-color`. Favicon con el punto rojo de la marca.
- Verificador, revisión completa (iPhone 13 en WebKit, Pixel 7, 320 px; 9 rutas; ícono, manifest, og, cabeceras, 37 enlaces externos, cifras): PASA con menores → corregidos: táctiles de 44 px en filtros, selector, buscador, botones, marca, enlaces de servicios y 404; título de tabla fuera del área desplazable (`.rc-itable-cap` visible + `<caption class="rc-sr">`); botón de la 404 como el de portada. Reverificado: PASA (borrador 6ac54882289a6b95f97af0a7). N2: área táctil efectiva 46×47.
- Regla llevada a `~/.claude/agents/verificador.md` para todos los proyectos y memoria `revision-web-completa`.
- No verificado: teléfono físico, ícono guardado de verdad, vista previa en redes con el dominio (aún no resuelve).

**Deploy de producción: bloqueado por Netlify**
- Sergio asignó el dominio (`updateSite`: custom_domain radaremprende.cl, alias www); Netlify creó los registros NETLIFY de apex y www; NIC delegó a p05.nsone.net; `ssl: true`.
- Push hecho (`3a8c7d3`; el sitio no tiene repo enlazado, `build_settings` vacío: 0 créditos).
- `netlify deploy --prod` → `JSONHTTPError: Forbidden`. No se creó deploy de producción; no se reintentó. Estado de la cuenta: nota privada.
- Sergio: «ok... esperemos».

### Pendiente

- (movido a nota privada, fuera de git)
- **Claude, cuando Sergio destrabe la cuenta:** un deploy de producción de `sitio/dist` (= borrador verificado 6ac54882289a6b95f97af0a7; si se reconstruye, comparar md5). `~/.claude/DEPLOY-AUTORIZADO` ya se consumió (el guardia lo confirmó al bloquear el push de cierre): Sergio tiene que crearlo de nuevo. Después, en vivo: HTTPS, www → apex, portada, 404, og, ícono, celular.
- **Sergio:** abrir el sitio en su celular (iPhone/Android) y probar compartir el link cuando el dominio resuelva.
- **Sergio:** `netlify api updateSite` con `custom_domain` radaremprende.cl y el alias www (sin eso Netlify no sirve el dominio ni emite HTTPS).
- **Sergio:** `! touch ~/.claude/DEPLOY-AUTORIZADO` → un deploy de producción.
- **Claude:** cuando NIC delegue, comprobar NS, HTTPS y el sitio en vivo en radaremprende.cl.
- **Sergio:** cambio de titular del dominio a Tercera Letra SpA (consultar costo y requisitos con soporte NIC) y factura a nombre de la SpA.
- (movido a nota privada, fuera de git)
- **Claude, ~28-oct:** primer PR mensual del workflow; decidir con Sergio la conexión a GitHub con regla `ignore`.
- Sin cambios: retención de `data-raw/` antes del 1-dic; recalcular `eme8_limitantes.json` antes de publicar esas cifras; transparencia hacia el 2-nov.

### Estado del repo

`main`. Cambios del 6-oct en el commit de cierre (incluye el nuevo `sitio/src/data/socios.ts`). `sitio/.netlify/` ignorado.

### Incumplimientos

- Encadené `cd` en el tercer comando de la sesión (memoria `no-encadenar-cd` actualizada).

## 2026-10-05 — radar mensual, Diario Oficial, socios y capital

### Hecho

**Decisiones**
- **Radar, no guía ni herramienta** (Sergio: «no haremos una herramienta, solamente haremos un radar»). Reemplaza «Entrevistas antes que contenido» y «Núcleo angosto» del 2-oct; F1–F3 sin objeto. Las dos llamadas del 3-oct no se fichan. Registrada con sus cuatro líneas en README y PLAN §0.
- **Ritmo mensual** (Sergio). El RES republica el archivo del año en datos.gob.cl cerca de una vez al mes: `package_activity_list` de la API CKAN da cambios entre el día 6 y el 28 de cada mes en 2026. Mismo recurso, otro nombre de archivo.
- **Qué agregar.** Elegido: el Diario Oficial y los socios (planilla del informe mensual de Economía) y el capital declarado (CSV del RES). Descartado: rubros (el cuadro trae solo 5 giros y cada sociedad cuenta varios), liquidaciones Superir (PDF en imagen, 541 contra 148.405 invita a leer «nadie cierra»), ENE (sin serie regional descargable vigente, CC BY-SA), INDAP (solo agro). Por qué es mejor para el producto: son series mensuales, automatizables y verificables contra fuente. Costo (no es criterio): bajo, porque reusan archivos que ya se bajan.

**Mecanismo mensual**
- `scripts/actualizar.py` lee la API CKAN, baja cada año con versión nueva a `data-raw/res/<año>-...csv` y recalcula. Sale sin hacer nada si `corte.versiones` del JSON coincide con lo publicado; si el cálculo falla, borra `_ckan.json`.
- `scripts/economia_res.py` busca el informe en la página de la categoría y baja la planilla. Control positivo: su serie RES reproduce la nuestra en 150 de 160 meses, y el resto difiere en 1–3. Sale sin escribir si el informe es el mismo.
- `.github/workflows/actualizar.yml` corre cada lunes y abre un pull request si cambia `datos/`. Sergio activó el permiso de Actions para crear pull requests el 5-oct. Corrida manual del 5-oct (run 37360273523): PASA por el camino «sin datos nuevos». Se agregó la entrada `forzar` (corrida manual) para probar el camino del pull request y para reparar.
- `constituciones.py`:
  - Sin años fijos: `corte`, `mensual`, `mensual_region`, `acumulado` y `capital`; `por_mil_hab_2025` pasa a `por_mil_hab`.
  - Se detiene ante meses faltantes o años intermedios incompletos.
  - Reproduce exacto el JSON de HEAD.
  - El mes es el de aprobación del SII (calza en el 100 % de las filas de 2025 y 2026).

**Hallazgos**
- **Portada corregida antes de publicar.** El titular «3,9 veces 2014» contaba solo el RES. Con el Diario Oficial, 2025 suma 221.262 y 2014 suma 98.349: 2,2 veces. El DO bajó de 46.802 a 18.856. Columnas apiladas.
- **Censo 2024 bajo CC BY-SA 4.0.** Leído en ine.gob.cl/terminos-de-uso-y-licencia-de-datos-abiertos. La población y la tasa por mil se declaran bajo esa licencia (fuentes.ts y `_meta` de constituciones).
- **Comuna social = comuna tributaria en el 98,7 % de 2025.** No resuelve lo de Providencia.
- **Capital** (columna «Capital», sin decir si está pagado):
  - 2025: mediana $1,5 millones; 47,7 % declara $1 millón o menos.
  - Solo se comparan 2025 y el año en curso (pesos nominales).
  - 497 sociedades de 2025 declaran menos de $1.000 (unidad no verificada).
- **Socios:** mujeres 37,8 % ene–ago 2026 (31,7 % en 2014); sociedades solo extranjeras 10,8 % (2,8 % en 2014).

**Sitio**
- `/empresas-creadas`: sección «Mes a mes» (KPI, 25 meses, tabla regional).
- Página nueva `/quien-las-crea`.
- Metodología con los scripts y la serie nuevos.
- Los 10 enlaces de servicios se volvieron a comprobar el 5-oct con control positivo.
- Verificador:
  - FALLA (`_ckan.json` antes del recálculo y 4 menores) → corregido.
  - FALLA (10 puntos visuales y de texto, ninguna cifra mal) → corregido.
  - Tercera pasada: PASA.
- Investigador: `investigacion/2026-10-05-fuentes-mensuales.md`.

**Textos generales** (pedido de Sergio)
- Titular nuevo: «Las empresas que nacen en cada comuna de Chile / y lo que pasa con ellas.»
- Entradilla, meta description (index.html y RouteMeta) y pie de página actualizados con las secciones y fuentes nuevas.
- Excepción CC BY-SA 4.0 del Censo agregada en el pie, Acerca, LICENSE-CONTENIDO.md y README.

**Workflow probado en GitHub**
- Corrida forzada (run 37360518254): recalculó todo en un runner limpio y los JSON salieron idénticos a los del repo (cálculo reproducible). El camino que crea el pull request sigue sin probar: se probará con la primera publicación real (~28-oct).

**Imagen para redes**
- `sitio/public/og.png` (1200×630), generada desde `sitio/scripts/og-imagen.html` con Playwright y las tipografías del sitio. `RouteMeta` emite og:image y twitter:card solo cuando `ORIGEN` tenga dominio (exigen URL absoluta). Si cambia la marca, se regenera.

**Netlify**
- Crear el sitio (`netlify sites:create --name radar-emprende --account-slug sergiomolinam --disable-linking`) fue denegado por el clasificador de permisos. Sin sitio ni borrador. Queda para Sergio. No conectar el repo a GitHub sin decidirlo: cada push a `main` sería un deploy de producción de 15 créditos.

(movido a nota privada, fuera de git)
- Dominios .cl el 5-oct: radaremprende.cl y radar-emprende.cl libres; vigia.cl, atalaya.cl y mirador.cl inscritos por terceros; vigiaemprende.cl, atalayaemprende.cl y miradoremprende.cl libres.
- (movido a nota privada, fuera de git)

**Incumplimientos**
- Encadené `cd X && …` en muchos comandos. Memoria `no-encadenar-cd`.
- El commit `eeb1620` dice «opción para forzar» y solo trae la continuidad: el guardia de push bloqueó el comando compuesto entero, incluida la edición del workflow, y no lo revisé antes de commitear. El cambio real va en `90fbb36`.

### Pendiente

**Publicación del 6-oct (Sergio: «mañana publicamos»).** Orden:
1. **Sergio:** terminar la inscripción de radaremprende.cl a nombre de Tercera Letra SpA (NIC: $9.990/año, exento de IVA; pedir factura a nombre de la SpA).
2. **Sergio:** `! netlify sites:create --name radar-emprende --account-slug sergiomolinam --disable-linking`.
3. **Claude:** fijar `ORIGEN` en `RouteMeta.tsx` y `scripts/prerender.py`, build y borrador `netlify deploy --dir=dist` (0 créditos); verificador sobre la URL del borrador.
4. **Sergio con guía:** dominio en Netlify y DNS en el panel de NIC; HTTPS automático.
5. **Decisión de Sergio:** conectar el sitio a GitHub (recomendado: el pull request mensual aceptado publica solo, ~15 créditos/mes; commits de documentación con `[skip ci]`) o deploys a mano.
6. **Sergio:** crear `~/.claude/DEPLOY-AUTORIZADO` con `!`; un solo deploy de producción.

- (movido a nota privada, fuera de git)
- **Sergio:** crear el sitio en Netlify (comando arriba) o autorizar que Claude lo cree; después, borrador `netlify deploy --dir=dist` (0 créditos) y verificador sobre esa URL.
- **Claude, al tener dominio:** fijar `ORIGEN` en `RouteMeta.tsx` y `scripts/prerender.py` (canónica, og:url, og:image, sitemap).
- **Sergio:** retención de `data-raw/` antes del 1-dic-2026 (sin cambios; `data-raw/economia/` solo trae agregados).
- **Claude, primer lunes con datos nuevos (después del ~28-oct):** revisar la primera corrida real del workflow y su pull request. Si no corrió, ver el registro en Actions.
- **Claude:** recalcular `datos/eme8_limitantes.json` con el método INE antes de publicar esas cifras (sin cambios).
- **Claude, opcional:** decidir si la EME 8 (coproducida por el INE, bajada de economia.gob.cl) cae bajo CC BY-SA. No verificado.
- Respuestas de transparencia hacia el 2-nov (sin cambios).

### Estado del repo

`main`; cambios del 5-oct en el commit de cierre. `data-raw/res/` tiene un archivo por año y `_ckan.json`; `data-raw/economia/` tiene la planilla de agosto. Sin deploy. La preview del 2-oct sigue en el puerto 4321 (sirve `dist/` del disco).

## 2026-10-03 — gráfico de portada y página «Formales e informales» (EME 8)

### Hecho

**Contexto de Sergio:** hizo dos encuestas telefónicas; respuestas generales (clientes, financiamiento, «muchos trámites para abrir»), ninguna con caso concreto. Se le respondió adversarial: n = 2, respuesta esperable a una pregunta abierta (los guiones exigen «la última vez»); propuesta de umbral para descartar la premisa: si en las cinco entrevistas largas nadie trae un caso concreto de papeleo con costo, la premisa de la guía cae.

**Decisiones**
- **Radar es neutral entre formales e informales** (Sergio, 3-oct: «no somos esos de "formalízate es mejor"… entiende la filosofía de radar»). Mide y no prescribe (R1 de `radar-circular/PROTOCOLO-VERACIDAD-VEREDICTOS.md`); la ley se cita como fuente, no para empujar. Memoria `neutral-formales-informales`.
- **Formalización entra como dato, no como guía que duplique la Ruta de la Pyme** (Sergio aceptó, 3-oct).
  - Elegido: página de datos de la EME 8 (informalidad por región y rama, razones para iniciar o no actividades) + «Fuentes y servicios» neutral.
  - Descartado: replicar la Ruta de la Pyme (Sergio lo ofreció: «si hay que duplicarlo no tengo problema»).
  - Por qué es mejor para el producto: el motivo eran dos llamadas sin caso; un duplicado contradice la postulación de `patentes-ia` a Bienes Públicos RM (se presenta como lo que falta a la Ruta y a Pyme Ágil); y un paso a paso de trámites no es lo que hace un radar. La EME además mostró que «caro o lento» + «no sabe cómo» es el 13,7 % de las razones para no iniciar.
  - Costo para nosotros (no es criterio): la página de datos es más barata que una guía; no decidió.

**Portada** (`sitio/src/pages/Portada.tsx`): gráfico de columnas en el hueco a la derecha del titular: sociedades constituidas 2014–2025 (años completos; 2025 en rojo, 202.406, «3,9 veces las 51.547 de 2014»), con advertencia de que el alza puede incluir el paso desde escritura pública (no medido). Componente `Columnas` en `charts.tsx` (tabindex móvil, flechas). Verificador: FALLA (barra de 2025 un 10 % baja, desborde a la derecha) → arreglos → PASA. La clase se renombró a `.rc-colchart` porque `.rc-cols` desarmaba la lista de comunas de /corfo.

**EME 8** (`scripts/eme8_informalidad.py` → `datos/eme8_informalidad.json`; nota `investigacion/2026-10-03-eme8-informalidad.md`): diccionario, cuestionario, manual y estándar de calidad INE 2020 leídos en original (PDF en `data-raw/eme/`). Errores de diseño (estrato, conglomerado, Taylor). Calidad INE + cv del total ≤ 15 % (reproduce la única marca oficial, Aysén). Redondeo en dos pasos. **Control positivo: reproduce las 23 cifras de la síntesis (nacional, 16 regiones, 6 ramas) y la marca; si no, se detiene.** Resultados: no iniciaron porque el negocio es muy chico o poco frecuente 52,9 %, no es esencial 20,4 %, caro/lento 7,3 %, no sabe cómo 6,4 %; iniciaron para cumplir la ley 42,1 %, formalizar 26,9 %, exigencia de clientes o proveedores 26,1 %.

**Página `/formales-e-informales`** (`sitio/src/pages/Informalidad.tsx`, `datos-informalidad.ts`, `servicios.ts`; ruta, menú, RouteMeta, prerender, Metodología, tarjeta en portada). «Fuentes y servicios»: 10 enlaces oficiales verificados por el investigador (`investigacion/2026-10-03-fuentes-servicios.md`) y releídos por Claude con curl (200 y cita); cláusula de Capital Semilla («quien resulta seleccionado debe iniciar actividades») leída en las bases RM 2026, p. 4. Verificador: FALLA → PASA. Errores míos que cazó: citaba «E10» por la E6; decía que la E4 incluía a quienes están «en proceso» (saltan a E8); el código 3 de e6 tiene etiqueta distinta en cuestionario («financiamiento (créditos)») y diccionario («descontar IVA») → fuera del gráfico con nota. Memoria `cuestionario-pdf-leer-renderizado`.

### Pendiente

- **Claude:** recalcular `datos/eme8_limitantes.json` (2-oct) con el método de esta sesión (diseño + estándar INE); hoy usa solo n < 60 («criterio propio»). Desbloquea: nada; hacerlo antes de publicar esas cifras.
- **Claude, opcional:** tabular `e4_otro` (n = 171; incluye «no es rentable o no le conviene»).
- **Claude:** reverificar los 10 enlaces de «Fuentes y servicios» antes de cualquier deploy (consultados el 3-oct-2026); Emprendamos Semilla: requisito de inicio de actividades no verificado en sus bases (no se afirma en el sitio).
- (movido a nota privada, fuera de git)
- **Sergio:** sondeo de WhatsApp y cinco entrevistas largas; anotar las dos llamadas del 3-oct como fichas T1 y T2 («queja general, sin caso»). Propuesta pendiente de respuesta: sumar al guion «¿Conoce la Ruta de la Pyme? ¿La usó? ¿En qué paso se quedó?».
- **Sergio:** retención de `data-raw/` antes del 1-dic-2026 (sin cambios).
- Respuestas de transparencia hacia el 2-nov (sin cambios).

### Estado del repo

`main`; todo lo de esta sesión en el commit de cierre y pusheado. `data-raw/eme/` trae ahora diccionario, cuestionario y manual en PDF (no versionado). Un `vite preview` del sitio corre en el puerto 4321 desde el 2-oct (PID 320): sirve `sitio/dist/` del disco. Sin deploy.

## 2026-10-02 — de la idea a datos verificados y sitio local

### Hecho

**Origen y decisiones** (detalle y respaldo en `README.md` y `PLAN.md` §0)
- Sergio pidió ver qué software libre (GitHub, Hugging Face) se podía dar a pymes «como favor a la patria». Barrido en `investigacion/2026-10-02-barrido-open-source.md`. Decisión: **información, no software de impuestos** (un ERP o facturador gratis abandonado deja a la pyme multada; el SII ya da gratis la facturación).
- Abierto y libre: repo público, contenido CC BY 4.0, código MIT. Fichas de entrevistas y contactos fuera de git.
- Nombre: Trastienda → Radar Pyme → **Radar Emprende**. radarpyme.cl es un producto comercial de un tercero (alertas de Compra Ágil, landing en radar-publico-delta.vercel.app); por eso F6 ya no incluye Compra Ágil. `investigacion/2026-10-02-nombre.md`.
- (movido a nota privada, fuera de git)
- Formalización y permisos **fuera del núcleo**: los cubren Ruta de la Pyme (GORE RM/UAI), Pyme Ágil, SUPER y el propio `patentes-ia`. Radar Emprende empieza donde termina la Ruta de la Pyme (tesis de la propuesta archivada al GORE del 12-jun, `_propuestas-archivadas/lobby-gore-rm/`).

**Investigación F0** (`investigacion/`, todas del 2-oct): contratar (A), formalizarse + calendario + herramientas oficiales (B/C/D), catálogo de herramientas libres (E), benchmark (F), datos públicos (G, verificado con descarga real), sistema Radar (H), fondos (I), encuestas previas, Ruta de la Pyme, canales de transparencia, desafíos de las empresas (ELE y otras: no hay ranking oficial de obstáculos por tamaño con micro; EME 5 2017: falta de clientes 29,5 %, financiamiento 25,4 %).

**EME 8 por dentro y otras encuestas** (tarde del 2-oct): `scripts/eme8.py` → `datos/eme8_limitantes.json`, nota `investigacion/2026-10-02-eme8-limitantes.md`. La pregunta de limitantes sigue en la EME 8 (base, no síntesis): clientes 26,9 %, financiamiento 14,1 %, regulaciones/impuestos 3,3 %, contratar 2,0 %; Corfo: conoce 24, postuló 2, recibió 1 de cada 100; 1,7 % vende principalmente al Estado u otras organizaciones. Control: la base reproduce el 54,2 % de informalidad. Subagente investigador: `investigacion/2026-10-02-encuestas-otras.md` (Superir/UGM 2025 releída por Claude: 73,7 % se informa por Google, 19,1 % en servicios públicos; ninguna encuesta mide por qué no se postula a fondos, contratar el primer trabajador ni vender al Estado).

**Datos verificados** (`datos/`, generados con `scripts/`; bases en `data-raw/`, no versionado, `scripts/descargar.py` las regenera)
- `contratar.json` y `fondos.json`: citas releídas por Claude contra la fuente (script de relectura con control positivo y PDF de la Ley 21.735). La reforma de pensiones es la **Ley 21.735** (no la 21.720). SIS dentro del 3,5 % desde ago-2026. Semilla Expande: Corfo pone hasta 75 % del costo total (aporte ≥ 1/3 del subsidio).
- `constituciones_comuna.json` (RES 2013-2026 × Censo 2024), `cohortes_comuna.json` (cohortes 2020-2024 × nóminas SII: término de giro / en nómina 2024 / fuera) y `corfo_comuna.json` (DataInnovación 2016-2025 × domicilio SII; Ley I+D aparte; 98 comunas sin proyectos). Corfo se baja de la API pública de DataInnovación.
- Verificador: FALLA (RUT con DV pegado, Ley I+D contada, límites) → PASA. Revisor: APROBADO con observaciones (aplicadas: licencia acotada al cálculo, sin bytecode, regla n<5).

**Sitio** (`sitio/`, solo local, sin deploy)
- Diseño de Radar CI con **paleta «Diario» elegida por Sergio** (negro y rojo #c8102e sobre blanco). Descartadas: «blanco de imprenta» (Sergio: «el mismo diseño de CI, otros colores») y «Mar» (no le gustó el color).
- Portada al estilo de Radar Circular; páginas de empresas creadas, cohortes (paneles por año), Corfo, Metodología y Acerca. Regla n<5 en base y parte. Textos revisados sin lenguaje de IA ni muletillas (pedido de Sergio). Contacto: contacto@terceraletra.cl (existe). Barra de desplazamiento visible (pedido de Sergio al cierre).
- Verificador: FALLA ×3 → PASA en la cuarta pasada (datos, n<5, enlaces, accesibilidad, 320–1440 px, sin cookies ni terceros).

**Otros**
- `guion-entrevistas.md` y `guion-whatsapp.md` (sondeo de 6 preguntas).
- Solicitudes de transparencia a Sercotec, Corfo y Fosis (postulantes, admisibles, adjudicados por región y comuna 2023-2026) **enviadas por Sergio el 2-oct**; canales en `solicitudes-transparencia.md`.

### Pendiente

- (movido a nota privada, fuera de git)
- **Sergio:** mandar el sondeo de WhatsApp (15–20 emprendedores) y hacer las cinco entrevistas largas; fichas en `fichas/` (no versionadas), contactos en `contactos.md`. Desbloquea F2 (elegir el núcleo de la guía).
- **Sergio:** decidir la retención de `data-raw/` (direcciones y razones sociales de todas las personas jurídicas): borrar tras cada cálculo o fijar plazo, antes del 1-dic-2026 (Ley 21.719). No se borró: «sigamos» no fue un sí.
- Frase de portada sobre la guía: sacada (decisión de Sergio, 2-oct). Se anuncia la guía cuando exista.
- Respuestas de transparencia hacia el 2-nov (20 días hábiles, cálculo propio): Sercotec AH012T0003197, Corfo AH004T0008055, Fosis AI004T0002258 (acuses en Gmail, 2-oct). Al llegar, guardar en `investigacion/transparencia/` y pasar cifras a `datos/`.
- Deploy del sitio: requiere autorización expresa y antes la marca y el dominio.
- Opcional: leer el cuestionario EME 8 (módulo K, limitantes) desde la base ya descargada en `data-raw/eme/`.

### Estado del repo

`main` = `origin/main` tras el push de cierre (github.com/SergioMolinaM/radar-emprende, público). `data-raw/`, `sitio/node_modules/`, `sitio/dist/` y las copias `sitio/src/data/*.json` están ignorados. Nada a medio camino.
