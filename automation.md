# Roadmap único: Automatización vendible (Python + Bash/PowerShell + WhatsApp)

## 0. Reglas del roadmap

- **Un proyecto a la vez, en este orden. No saltar.**
- **No empezar el módulo siguiente hasta publicar y hacer outreach del anterior.**
- **Objetivo del roadmap:** portafolio de automatización vendible + primer ingreso recurrente. **No** cubrir el stack entero.
- **Fuera del roadmap (Fase 3+ o paid-maintenance):** FastAPI, Django, PostgreSQL, Docker, CI/CD, Kubernetes, microservicios, ML, algoritmos avanzados. Solo entran cuando un cliente pague por ellos.
- **Regla anti-tentación:** si aparece FastAPI, Docker, PostgreSQL o CI/CD antes de tener cliente, se pospone.

---

## 1. Stack constante

**Lenguaje y datos**
- Python
- `pandas`, `openpyxl`, `csv`
- `pathlib`, `re`, `shutil`, `subprocess`

**HTTP y scraping**
- `httpx` o `requests`
- `parsel`
- `playwright` solo si la página requiere JS

**PDF**
- `pdfplumber`, `pypdf`

**Bots y notificaciones**
- `python-telegram-bot` o `telegram`
- **WhatsApp:** `pywa` (wrapper de la Cloud API oficial de Meta) como opción principal; SDK oficial vía `httpx`/`requests` solo si se necesita control absoluto.

**Email**
- `smtplib` + `email` (API simple más adelante si hace falta)

**Robustez**
- `tenacity`, `logging`

**Empaquetado**
- `pyinstaller` (solo si el cliente no puede correr Python)

**Versión y testing**
- Git/GitHub
- `pytest` solo cuando ayude a entregar con fiabilidad

**Shell (transversal, no módulo aparte)**
- **Bash:** básico en Fase 0; intermedio aplicado en Módulos 1-6 y 9; avanzado solo en Módulo 10 o clientes VPS/enterprise.
- **PowerShell:** básico en Fase 0 (si habrá clientes Windows); intermedio aplicado en Módulos 4, 6, 9; avanzado (remoting, DSC, módulos, firma) solo año 2+ o cliente enterprise.

**Solo con cliente pagando**
- Docker, VPS, `systemd`, CI/CD, monitoreo, `n8n`.

---

## 2. WhatsApp: stack y limitaciones del free tier

**Stack recomendado**
- **`pywa`** sobre la **Cloud API oficial de Meta**. MIT, activo, tipado, incluye CLI (`pywa dev` / `pywa run`) que levanta un servidor de webhooks listo para desarrollo.
- **SDK oficial vía `httpx`/`requests`** solo si en el futuro necesitas control absoluto o ya tienes un backend propio maduro.
- **No usar** librerías no oficiales de WhatsApp Web (riesgo de baneo, violan ToS).

**Limitaciones reales del free tier (importante para no vender humo)**
- **1,000 conversaciones de servicio gratis al mes** por cada número de teléfono de negocio.
- **Conversación de servicio** = la inicia el cliente y tú respondes dentro de las 24 horas.
- **El límite es por número de negocio**, no por cuenta de Meta, y se reinicia cada mes.
- **Configurar la Cloud API es gratis**; se paga solo si superas el límite o si envías mensajes proactivos (plantillas de marketing/utilidad).
- **Requisitos no monetarios:** cuenta de Meta Business, verificación, número de teléfono exclusivo para el bot (no el WhatsApp personal del dueño), y una URL pública para recibir webhooks (túnel en desarrollo, VPS en producción).

**Cómo venderlo sin prometer de más**
- “Hasta 1,000 conversaciones de servicio al mes sin costo de plataforma.”
- “Número exclusivo para el bot, API oficial de Meta, sin riesgo de baneo.”
- Si el cliente supera el volumen, es señal de que ya puede pagar excedente o mantenimiento.

**Ubicación en el roadmap:** después de M4 (Telegram) y antes de Email. Ya sabrás qué es un webhook, un handler y un evento; WhatsApp es una variante, no un salto al vacío.

---

## 3. Formato de entregables por módulo

Cada módulo produce **tres cosas separadas**, no una:

**A. Spikes (aprendizaje)**
- Scripts pequeños que prueban una librería o concepto aislado.
- No se publican necesariamente; viven en `spikes/` o en un repo aparte.
- Sirven para aprender el stack sin ensuciar el proyecto final.
- Criterio: “entendí esta pieza y puedo explicarla sin tutorial”.

**B. Proyecto cliente-envoltorio (vendible)**
- El proyecto completo, presentable, con README en español, datos de ejemplo ficticios, demo funcional y limitaciones documentadas.
- Es lo que se muestra al cliente y lo que va al portafolio.
- Criterio: “un cliente potencial lo entiende en 2 minutos y ve el before/after”.

**C. Decisiones pendientes (investigación de venta)**
- Lista explícita de cosas que **debes investigar** antes o durante el módulo para saber cómo venderlo: competencia, precios, canales, nichos, objeciones.
- No se resuelven en el documento; se resuelven con investigación real (Workana, Fiverr, LinkedIn, grupos locales, llamadas a negocios).
- Criterio: “sé a quién se lo vendo, por cuánto y por qué me elegirían”.

**Regla de oro:** sin A no aprendes; sin B no vendes; sin C vendes a ciegas.

---

## 4. Fase 0 — Fundamentos mínimos

**Objetivo:** escribir scripts que corran solos, sin tutoriales abiertos.

**Python**
- Sintaxis: variables, tipos, condicionales, bucles, funciones, listas/dicts/tuplas/sets.
- Errores: `try/except/finally`, tipos de excepción, cuándo capturar y cuándo no.
- Archivos: `open`, encoding (`utf-8`, `latin-1`), lectura/escritura.
- `pathlib`: `Path`, `glob`, `iterdir`, `exists`, `mkdir`, `rename`, `suffix`, `stem`.
- Entorno: `venv`, `pip`, `requirements.txt`, estructura (`src/`, `data/`, `output/`).
- `logging` básico: niveles, formato, a archivo.

**Git/GitHub**
- `init`, `add`, `commit`, `push`, `.gitignore`, README básico.

**Bash básico**
- Navegación, archivos, permisos (`chmod`), pipes, redirección (`>`, `>>`, `2>&1`), variables, `echo`.
- `grep`, `find`, `which`, `man`, exit codes.
- Variables de entorno y `PATH` (por qué `python` vs `python3`, por qué importa `venv`).
- `cron`: `crontab -e`, sintaxis `* * * * *`, programar un script.

**PowerShell básico (si habrá clientes Windows)**
- `Get-ChildItem`, `Set-Location`, `Copy-Item`, `Move-Item`, `Remove-Item`.
- Pipelines, `Where-Object`, `ForEach-Object`.
- Execution policy y cómo correr un `.ps1`.
- `Task Scheduler` para programar tareas.

**A. Spikes**
- Un script por concepto: organizador simple, conversor CSV→JSON, contador de palabras, limpiador de nombres, script Bash con `cron`, equivalente PowerShell con Task Scheduler.

**B. Proyecto cliente-envoltorio**
- 3-5 scripts CLI pulidos, cada uno con README corto, datos de ejemplo y comando de uso.
- Repo público con estructura clara (`src/`, `data/`, `output/`).

**C. Decisiones pendientes**
- ¿Qué nicho local (Pariaguán/Anzoátegui) tiene más dolor administrativo repetitivo?
- ¿Qué canales de venta existen para scripts pequeños en Venezuela/LATAM?
- ¿Qué rango de precios se está cobrando por automatizaciones básicas en Workana/Fiverr?

**Criterio de listo**
- Creas un script nuevo desde cero, con `venv`, sin copiar de tutorial, y lo subes a GitHub.

---

## 5. Módulo 1 — CSV/Excel cleaner + report generator

**Objetivo:** primer servicio vendible. “Te limpio y automatizo tu reporte mensual.”

**Temas Python**
- `pandas` esencial: `read_csv`, `read_excel`, `to_csv`, `to_excel`, `head`, `info`, `describe`.
- Selección y filtrado: `loc`, `iloc`, boolean indexing, `query`.
- Limpieza: nulos (`isna`, `dropna`, `fillna`), duplicados (`drop_duplicates`), tipos (`astype`), strings (`str.strip`, `str.lower`, `str.replace`).
- Agrupación: `groupby`, `agg`, `pivot_table`.
- Combinación: `merge`, `concat`, `join`.
- Fechas: `to_datetime`, `dt.year/month/day`, resample básico.
- `openpyxl`: formato a Excel (negritas, anchos, colores, múltiples hojas), fórmulas simples.
- `re` básico-intermedio: `match`, `search`, `findall`, `sub`, grupos, patrones comunes (emails, teléfonos, fechas, montos).
- `csv` module: cuándo usarlo en vez de pandas (archivos enormes, streaming).
- Robustez: archivos faltantes, encoding raro, columnas inconsistentes, errores claros.

**Temas Bash (intermedio aplicado)**
- `run.sh` con `set -euo pipefail`, logging a archivo.
- `cron` para ejecución diaria.
- Manejo de rutas con espacios, encoding, archivos faltantes desde Bash.
- `sed`/`awk` básicos para preprocesar CSV antes de pandas.

**A. Spikes**
- Un spike por operación: `groupby` con datos sucios, `merge` de dos CSV, `pivot_table`, formato condicional con `openpyxl`, regex de emails/montos.

**B. Proyecto cliente-envoltorio**
- Script que toma un CSV/Excel sucio, lo limpia, genera reporte Excel con formato y lo guarda.
- Repo público con datos ficticios, README en español con before/after, `run.sh` + `crontab` documentado.

**C. Decisiones pendientes**
- ¿Qué tipo de negocio local genera reportes mensuales repetitivos (contabilidad, ventas, inventario)?
- ¿Cómo se cobra esto en Workana/Fiverr/LinkedIn? ¿Por hora, por reporte, por mes?
- ¿Qué rango piloto ($10-30) es aceptable sin desvalorizar el trabajo?
- ¿Cómo presentar el before/after para que un no-técnico lo entienda?

**Oferta vendible**
- “Limpieza y reporte automatizado de tus datos mensuales. Piloto $10-30.”

**Criterio de listo**
- Corre con un archivo que no viste antes y falla con mensajes claros, no con traceback crudo.
- Publicado en LinkedIn + perfiles en Workana/Fiverr creados.

---

## 6. Módulo 2 — PDF data extraction → Excel/CSV

**Objetivo:** mismo comprador del #1 suele tener PDFs (facturas, estados de cuenta, reportes).

**Temas Python**
- `pdfplumber`: texto página por página, `extract_tables`, coordenadas básicas.
- `pypdf`: metadatos, unir/dividir páginas, rotar.
- Regex avanzado aplicado a PDFs: multilínea, grupos con nombre (`(?P<name>...)`), lookahead/lookbehind básico.
- Estrategias de parseo: por tabla, por texto lineal, por coordenadas; cuándo cada una.
- Consolidación con pandas: unir muchas facturas en un Excel.
- PDFs problemáticos: escaneados (OCR con `pytesseract` solo como opción futura), encriptados, columnas rotas.
- Validación: totales cuadran, campos vacíos, alertas.

**Temas Bash**
- Script que recorra carpeta de PDFs y llame al Python por cada uno, con logging y manejo de errores.
- `find` + `xargs` para procesamiento por lotes.

**A. Spikes**
- Un spike por estrategia: tabla con `extract_tables`, texto lineal con regex, coordenadas, PDF encriptado, PDF con columnas rotas.

**B. Proyecto cliente-envoltorio**
- Script que procesa una carpeta de PDFs y produce un Excel consolidado con campos clave (fecha, monto, proveedor, etc.).
- Repo con 3 PDFs ficticios distintos, README que documenta qué tipos soporta y cuáles no.

**C. Decisiones pendientes**
- ¿Qué tipo de PDFs abundan en negocios locales (facturas de proveedores, estados de cuenta, recibos)?
- ¿Se puede cobrar por “extracción puntual” vs “extracción recurrente”?
- ¿Cómo manejar PDFs escaneados sin prometer OCR que no dominas?
- ¿Qué competencia hay en Fiverr/Workana para “PDF to Excel” y a qué precio?

**Oferta vendible**
- “Extraigo datos de tus facturas/estados de cuenta PDF a Excel.”

**Criterio de listo**
- Funciona con al menos 3 PDFs distintos del mismo tipo y documenta qué tipos NO soporta.

---

## 7. Módulo 3 — Scraper simple → CSV/Excel

**Objetivo:** agregar un servicio nuevo sin meterse en anti-bot.

**Temas Python**
- HTTP con `httpx`/`requests`: GET, headers, status codes, timeouts, sesiones.
- HTML y selectores CSS con `parsel`: `css()`, `xpath()` básico, atributos, texto.
- Ética y legalidad: `robots.txt`, términos de servicio, rate limiting, no saturar servidores.
- Estructura: paginación, listas + detalle, guardar a CSV/Excel.
- Errores: 403, 429, timeouts, páginas vacías; reintentos con `tenacity`.
- `playwright` solo si la página requiere JS (mención y ejemplo mínimo, sin profundizar).
- Logging de cada paso.

**Temas Bash**
- `cron` para scraping periódico.
- `curl` para probar endpoints antes de escribir Python.
- `logrotate` (mención, sin profundizar).

**A. Spikes**
- Un spike por bloque: GET con headers, selectores CSS, paginación, manejo de 429 con `tenacity`, guardado a CSV.

**B. Proyecto cliente-envoltorio**
- Scraper de una página pública (productos, noticias, licitaciones) que guarda a CSV/Excel con campos limpios.
- README con justificación legal, rate limit y limitaciones.

**C. Decisiones pendientes**
- ¿Qué fuentes públicas son valiosas para negocios locales (licitaciones, precios de competencia, listados)?
- ¿Cómo se vende “scraping ético” sin que suene a algo ilegal?
- ¿Qué rango de precios maneja el mercado para scrapers simples?
- ¿Conviene ofrecerlo como one-shot o como suscripción mensual?

**Oferta vendible**
- “Te extraigo datos públicos de un sitio a Excel, una vez o periódicamente.”

**Criterio de listo**
- Corre de principio a fin sin intervención, respeta rate limit, y puedes explicar por qué es legal en tu caso.

---

## 8. Módulo 4 — Telegram alert bot

**Objetivo:** convertir scraping en servicio recurrente: “te aviso cuando algo cambie”.

**Temas Python**
- `python-telegram-bot`: bot con BotFather, comandos, handlers, `JobQueue`.
- Combinar con scraper: comparar estado anterior vs nuevo, detectar cambios.
- `tenacity`: reintentos con backoff.
- `logging` estructurado: archivo, niveles, rotación.
- Persistencia simple: JSON o SQLite para último estado (SQLite aquí sí, PostgreSQL no).
- Configuración: tokens en `.env`, no hardcodeados.

**Temas Bash/PowerShell**
- `systemd` (Linux) o `Task Scheduler` (Windows) para mantener el bot 24/7 en local.
- Script de arranque/parada con `trap` para limpieza.
- PowerShell intermedio aquí si el cliente es Windows.

**A. Spikes**
- Un spike por pieza: bot que responde “hola”, `JobQueue` que ejecuta cada X, comparación de estado JSON, persistencia SQLite, arranque con `systemd`.

**B. Proyecto cliente-envoltorio**
- Bot que monitorea una página/feed y envía alerta a Telegram cuando hay cambio.
- README con instrucciones de BotFather, `.env` de ejemplo y limitaciones.

**C. Decisiones pendientes**
- ¿Qué tipo de monitoreo paga un negocio local (precios, stock, licitaciones, noticias)?
- ¿Telegram es el canal correcto para el cliente objetivo o es solo tu canal de aprendizaje?
- ¿Cómo se cobra un bot de alertas: setup + mensualidad?
- ¿Qué competencia existe y a qué precio?

**Oferta vendible**
- “Monitoreo tu página de interés y te aviso por Telegram cuando cambie.”

**Criterio de listo**
- Corre 24-48 h sin caerse, maneja errores de red y no spamea.

---

## 9. Módulo 5 — WhatsApp bot (pywa + Cloud API oficial)

**Objetivo:** atención al cliente automatizada con la API oficial de Meta, sin riesgo de baneo. Es el canal más vendible en LATAM.

**Temas**
- **pywa:** instalación, `WhatsApp` client, decoradores (`@wa.on_message`), handlers de texto, botones y listas.
- **CLI de pywa:** `pywa dev` para túnel local, `pywa run` para servidor.
- **Cloud API de Meta:** cuenta Business, verificación, número exclusivo, tokens, webhooks.
- **Free tier:** 1,000 conversaciones de servicio/mes por número; qué cuenta como servicio; cuándo se paga.
- **Manejo de estado:** conversaciones, sesiones, persistencia simple (JSON/SQLite).
- **Robustez:** reintentos con `tenacity`, logging, manejo de errores de Meta.
- **Seguridad:** tokens en `.env`, verificación de firma de webhook.
- **SDK oficial vía `httpx`:** mención y spike mínimo para entender qué hace pywa por debajo.

**A. Spikes**
- Un spike por pieza: echo-bot con pywa, handler de botones, webhook local con `pywa dev`, verificación de firma, envío de plantilla simple.

**B. Proyecto cliente-envoltorio**
- Bot de WhatsApp que responde preguntas frecuentes de un negocio ficticio (horarios, precios, ubicación) usando pywa y la Cloud API.
- README con: requisitos de Meta Business, cómo obtener número, cómo correr en local, cómo desplegar en VPS (mencionado, no implementado), límites del free tier.

**C. Decisiones pendientes**
- ¿Cómo se vende un bot de WhatsApp en Venezuela/LATAM? ¿Setup + mensualidad?
- ¿Qué tipo de negocio local ya usa WhatsApp Business y necesita automatización?
- ¿Cómo explicar el free tier sin prometer “gratis ilimitado”?
- ¿Qué competencia hay (agencias, freelancers) y a qué precio?
- ¿Conviene usar pywa o construir sobre FastAPI más adelante? (Decisión post-cliente, no ahora.)

**Oferta vendible**
- “Te configuro un bot de WhatsApp con la API oficial de Meta para responder automáticamente las preguntas frecuentes de tu negocio. Hasta 1,000 conversaciones de servicio al mes sin costo de plataforma.”

**Criterio de listo**
- El bot responde en local con `pywa dev`, maneja al menos 3 tipos de consulta, documenta límites del free tier y no promete nada que Meta no permita.

---

## 10. Módulo 6 — Email automation

**Objetivo:** entregar reportes automáticamente. Base para ofertas recurrentes.

**Temas Python**
- `smtplib` + `email`: texto, HTML, adjuntos.
- Plantillas simples (string formatting o Jinja2 ligero).
- Programación: `schedule` o `cron`.
- Combinar con Módulos 1-3: “data → clean → report → email”.
- Seguridad: contraseñas de aplicación, variables de entorno, no commitear credenciales.

**A. Spikes**
- Un spike por pieza: enviar texto, enviar HTML, enviar adjunto, programar con `cron`, leer credenciales desde `.env`.

**B. Proyecto cliente-envoltorio**
- Script que cada X tiempo genera un reporte y lo envía por email con adjunto.
- README con configuración de contraseña de aplicación y `.env` de ejemplo.

**C. Decisiones pendientes**
- ¿Qué reportes paga un negocio por recibir automáticamente (ventas diarias, inventario, cobranza)?
- ¿Se vende como parte del paquete de M1 o como servicio separado?
- ¿Qué competencia hay y a qué precio?

**Oferta vendible**
- “Te envío tu reporte automáticamente cada semana/mes.”

**Criterio de listo**
- El email llega, el adjunto abre, y las credenciales no están en el repo.

---

## 11. Módulo 7 — File/folder organizer (Bash + PowerShell)

**Objetivo:** proyecto de confianza, útil para negocios locales. Es el módulo natural del shell.

**Temas Python**
- `pathlib` + `shutil`: mover, copiar, renombrar, crear estructura.
- `subprocess` con cuidado: quoting, inyección, exit codes.
- Reglas configurables: por fecha, por tipo, por cliente.
- `pyinstaller` solo si el cliente no puede correr Python.

**Temas Bash**
- `find`, `mv`, `rename`, `tar`, `zip`, `rsync` básico.
- Modo `dry-run`.

**Temas PowerShell**
- `Get-ChildItem`, `Move-Item`, `Rename-Item`, `Compress-Archive`.
- Modo `dry-run`.

**A. Spikes**
- Un spike por operación: mover por extensión, renombrar por patrón, dry-run en Bash, dry-run en PowerShell, `subprocess` con quoting seguro.

**B. Proyecto cliente-envoltorio**
- Script que organiza una carpeta según reglas configurables, con modo simulación.
- Versión Bash y versión PowerShell, README comparando cuándo usar cada una.

**C. Decisiones pendientes**
- ¿Qué tipo de negocio local acumula carpetas desordenadas (estudios contables, agencias, consultorios)?
- ¿Se vende como servicio puntual o como mantenimiento?
- ¿Vale la pena empaquetar con `pyinstaller` o basta con scripts?

**Oferta vendible**
- “Organizo automáticamente tus carpetas de trabajo.”

**Criterio de listo**
- No borra nada sin confirmación y tiene modo simulación.

---

## 12. Módulo 8 — Scraper con anti-bot básico (opcional)

**Solo si ya hay clientes o demanda clara.**

**Temas**
- `playwright`: navegación, esperas, clicks, extracción.
- Rotación de user-agents y proxies (mención, sin obsesionarse).
- Captchas: cuándo es legal/ético resolverlos y cuándo no.
- Reintentos y manejo de bloqueos.

**A. Spikes**
- Un spike por pieza: navegar con `playwright`, esperar selector, click, extraer tabla, manejar 403.

**B. Proyecto cliente-envoltorio**
- Scraper robusto de un sitio con JS o protección ligera.

**C. Decisiones pendientes**
- ¿Hay un cliente real que justifique este módulo?
- ¿Vale la pena el riesgo legal/ético para el tipo de cliente que tienes?

**Criterio de listo**
- No viola leyes ni ToS evidentes, y hay un cliente que lo justifica.

---

## 13. Módulo 9 — Desktop packaging (opcional)

- `pyinstaller`, `logging`, CLI o `tkinter` mínimo.
- Solo cuando un cliente no pueda instalar Python.

**A. Spikes**
- Empaquetar un script simple, empaquetar uno con dependencias, probar en una máquina sin Python.

**B. Proyecto cliente-envoltorio**
- Un script de M1 o M7 empaquetado como ejecutable.

**C. Decisiones pendientes**
- ¿Realmente el cliente no puede instalar Python o es solo una percepción?
- ¿Vale la pena el peso del ejecutable y el mantenimiento?

---

## 14. Módulo 10 — Orquestación

**Objetivo:** servicio recurrente mensual: “data → clean → report → alert → email”.

**Temas**
- Combinar scraper + limpieza + reporte + alerta + email en un flujo.
- `cron`, `systemd` timers, `Task Scheduler`.
- Bash como pegamento entre Python, scrapers y reportes.
- `n8n` solo si el cliente lo prefiere.

**A. Spikes**
- Un spike por unión: scraper→CSV→reporte, reporte→email, alerta→Telegram, todo con `cron`.

**B. Proyecto cliente-envoltorio**
- Flujo completo documentado y corriendo, con un caso de uso ficticio realista.

**C. Decisiones pendientes**
- ¿Qué flujo completo pagaría un negocio local mes a mes?
- ¿Cómo se cotiza un servicio recurrente (setup + mensualidad)?
- ¿`n8n` aporta algo real o es overkill para tus clientes?

---

## 15. Módulo 11 — Deployment/DevOps mínimo (solo con cliente pagando)

**Temas**
- VPS, `systemd`, Docker básico, logs, monitoreo.
- Bash avanzado aquí: `systemd`, `trap`, `getopts`, logs, `rsync`, `ssh`, `ufw`.
- PowerShell remoting solo si hay cliente Windows enterprise.

**A. Spikes**
- Un spike por pieza: desplegar un script en VPS con `systemd`, logs, `ufw`, backup.

**B. Proyecto cliente-envoltorio**
- Uno de los proyectos anteriores corriendo en VPS con logs y monitoreo básico.

**C. Decisiones pendientes**
- ¿El cliente paga mantenimiento mensual o solo setup?
- ¿Vale la pena Docker para su escala o es overkill?

**Regla**
- **No antes.** Solo cuando haya cliente de mantenimiento pagando.

---

## 16. Transversal (todo el roadmap, sin módulo propio)

- **Git/GitHub:** cada proyecto en repo con README en español, before/after, instrucciones, limitaciones.
- **Comunicación:** 1 post de LinkedIn por proyecto + 10-15 mensajes de outreach tras cada módulo.
- **Pricing:** piloto $10-30 al inicio; subir con casos.
- **Portafolio:** 6 proyectos publicados valen más que 20 a medias.
- **Revisión semanal:** 5 métricas (sueño, sesiones, avance, contactos, ingresos).
- **Shell:** Bash y PowerShell se practican **dentro** de cada módulo, no como módulo aparte.
- **Spikes vs proyecto:** los spikes viven en `spikes/` o repo aparte; el proyecto cliente-envoltorio es lo que se publica y se muestra.
- **Decisiones pendientes:** cada módulo cierra con una lista de investigación de venta; sin eso, no se pasa al siguiente.

---

## 17. Orden canónico

**Fase 0 → M1 (CSV/Excel) → M2 (PDF) → M3 (Scraping simple) → M4 (Telegram bot) → M5 (WhatsApp bot con pywa) → M6 (Email) → M7 (Organizador Bash+PowerShell) → M8 (anti-bot, opcional) → M9 (packaging, opcional) → M10 (Orquestación) → M11 (DevOps, solo con cliente).**

**Criterio de avance:** no se empieza el siguiente hasta publicar el proyecto cliente-envoltorio, hacer outreach, y tener una lista escrita de decisiones pendientes resueltas o en investigación activa.