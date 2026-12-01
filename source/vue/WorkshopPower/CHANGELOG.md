# WorkshopPower -- historial de versiones

## 2.13.0 -- 2026-11-29

- Tuya accounts have their own card, apart from the meters. Several accounts can be saved, added or removed one by one, and a search lists the devices of all of them. Needs WorkshopService 2.69.0 or later
- Period, Jobs and History say which meter they show and what Total adds up
- With more than one meter, the health card shows each one on its own: good and failed readings, last reading, answer time, retries and last failure
- Fields and buttons of the meter and tariff forms are aligned

## 2.12.0 -- 2026-11-29

- A meter is added without typing its local key: with the Access ID and Access Secret of a Tuya cloud project, the search lists your devices by name and the service takes the key. The key can still be typed by hand
- A meter that was paired again, so its key changed, is marked in the search
- The search says what it found on the network and what it found in the accounts

## 2.11.1 -- 2026-11-28

- fix: buttons, chips and tabs no longer show a framed shadow around them (the invisible touch area was drawing Vuetify's raise shadow)

## 2.11.0 -- 2026-11-23

- rediseno de la familia (23-nov) con las piezas de front: barra compacta (la frase de la pagina queda solo para lectores de pantalla), la escala de la familia (botones de 32 con area de toque de 40, el principal 36, campos 36) y ningun x-small (chips de dato de 24, iconos de 16)
- cada seccion es UNA tarjeta: su cabeza es CardHead (icono 20 en el color de la seccion, titulo 16/600, franja del 4 %, estado y acciones a la derecha) y lo que eran tarjetas dentro de ella son grupos con divisor, sin relleno gris
- Resumen: el estado de las lecturas en la cabeza; potencia, hoy, mes y proyeccion como cifras de la familia; "sin datos" y "sin lecturas" como nota de la familia dentro de la tarjeta; el tope mensual con su estado
- Por periodo e Historial: exportar y el rango en la cabeza, los segmentos y la navegacion en una fila; las cifras del historial y del trabajo en curso como cifras de la familia
- una ayuda plegable al pie de cada seccion (Resumen, Por periodo, Trabajos, Historial) en lugar de las lineas sueltas de pista
- sin medidor: la tarjeta con su cabeza, una linea y el boton principal de 36

## 2.10.2 -- 2026-11-23

- optional files are never requested when absent

## 2.10.1 -- 2026-11-22

- select arrows, one focus ring per field, shared family stylesheet split

## 2.10.0 -- 2026-11-22

- One common page bar and 44 px fields

## 2.9.3 -- 2026-11-22

- Rebuild with shared update: start-up card split into modules, neutral Spanish texts, service texts resynced, unused .wf-index rule dropped

## 2.9.2 -- 2026-11-22

- Tuteo in texts (no voseo in es.json).

## 2.9.1 -- 2026-11-22

- Visual review round: single hover and focus for inputs and controls (family styles), 44 px switch and checkbox rows, range picker field 44 px.

## 2.9.0 -- 2026-11-21

- Style unification: tariff save, meter save, meter settings and remove-meter are family actions with result line (double touch for remove), help popovers become help lines and folds, 44 px controls, nothing under 12 px.

## 2.8.12 -- 2026-11-20

- Unchecked state when the machine cannot be read, no false 'missing'; SD reads keep the last value; positions and materials refuse to save without reading; not-in-use setup items

## 2.8.11 -- 2026-11-20

- Own calendar in the date range picker (no native date/time fields); PiHealth: the stored-data table moves to the service

## 2.8.10 -- 2026-11-18

- accessRev: the page asks whoami at once when the service says the access changed

## 2.8.9 -- 2026-11-18

- Access changes (users or roles switched off or on, a role changed) reach the page: it asks whoami again while in view

## 2.8.8 -- 2026-11-18

- Session sign-in buttons with their icon and a softer blink (shared notice); WorkshopPower rebuilt

## 2.8.7 -- 2026-11-17

- Back to the previous look: the family design pieces of the last rounds are removed (steppers, docks, big readings, token fills)

## 2.8.6 -- 2026-11-13

- Phase 6: family design pieces (docks, step numbers, fills and dark palette as shared tokens)

## 2.8.5 -- 2026-11-13

- Access notices name what they lock (JS and Vue), locked covers say which section they cover

## 2.8.4 -- 2026-11-13

- Safe state and accent colors moved to family tokens; off-scale sizes and monospace fonts aligned

## 2.8.3 -- 2026-11-12

- Session reconcile, access notices name what they lock, kiosk native number keyboard

## 2.8.2 -- 2026-11-12

- Kiosk PIN: read-only field and number pad only, no full keyboard

## 2.8.1 -- 2026-11-11

- User report 2026-11-11: shutdown without session, kiosk PIN pad, hive confirm color, wheel release and Z keys, version in every page bar

## 2.8.0 -- 2026-11-11

- Block with reason: the buttons of the meter, the tariff and the machine profile say why they are blocked (auth.can, one call per screen); stop buttons are never asked or blocked

## 2.7.33 -- 2026-11-10

- Recipes relative to the G-code (Printing), session role switch and UI fixes (26), SD layout manifest

## 2.7.32 -- 2026-11-09

- SD layout: mode files move to sys/workshop/modes, hook macros, templates for air assist, status LEDs and CNC buttons, bar buttons with a missing macro locked, unmigrated modes notice

## 2.7.31 -- 2026-11-07

- UI fixes from the 18 screenshots: session and role locks, floating camera and Jog, Model colours, bed editor, calibration assistant

## 2.7.30 -- 2026-11-06

- Refusals: the sign-in chip and only the note nearest to the touch blink; a reason fits its text so the blink rings the words

## 2.7.29 -- 2026-11-06

- Side bar and session: the bar follows the session, the real icon with a small lock, the needed role under the name; a page follows a sign-in made in another tab

## 2.7.28 -- 2026-11-06

- Roles y permisos: una razon por grupo, rechazos nunca en rojo, controles bloqueados visibles, secciones con candado, permisos con allow/deny

## 2.7.27 -- 2026-11-06

- Macros of sys/workshop/macros are now in folders (axis, zcal, focus, work, guard, laser, probe, system); install together with the service and the SD migration

## 2.7.26 -- 2026-11-05

- Shared family.css: subsection spacing, color input, touch help geometry

## 2.7.25 -- 2026-11-05

- Session state, refusals and notices unified; errors kept as objects; 403 names the action

## 2.7.24 -- 2026-11-05

- Session notices and help standard: one voice for sign-in and role refusals, shared help tips, identity change resets what the session showed

## 2.7.23 -- 2026-11-04

- Help of fields and cards is the shared help-tip; sign out no longer reopens the PIN dialog

## 2.7.22 -- 2026-11-04

- Rebuilt with the readable text colours, the shared start-up card and the session notice

## 2.7.21 -- 2026-11-04

- SideTabs: rebuilt with the side bar fix (the v-for template was missing)

## 2.7.20 -- 2026-11-04

- ErrorNotice: no second sign-in notice (the page bar chip says it)

## 2.7.19 -- 2026-11-04

- Start-up card locked without a session; shared help tip; session chip class

## 2.7.18 -- 2026-11-04

- Signed out: sign-in refusals stay visible and the notice blinks on tab clicks (shared session notice); Power says it needs a sign-in

## 2.7.17 -- 2026-11-03

- Power: live job note shows the M118 form of the bridge lines

## 2.7.16 -- 2026-11-03

- Session: standard login notice (shared ErrorNotice)

## 2.7.15 -- 2026-11-03

- Jobs grouped by machine mode (CNC, laser, FFF) with totals per group

## Unreleased

- Jobs (DWC 3.6): group the finished jobs by machine mode (CNC, Laser, FFF (3D), Unknown) with count, energy, cost and average per job per group plus a grand total; groups fold and the choice is remembered in the browser; the mode filter now uses the same groups; help for the new controls

## 2.7.14 -- 2026-10-31

- Consumption: icon with the loading text in the energy-per-period card

## 2.7.13 -- 2026-10-31

- Lot 2: one relay client, camera client folder, single gallery, one presence helper, shared resources released at the last plugin, flash for the operator

## 2.7.12 -- 2026-10-31

- Hides what names a plugin that is absent; a plugin is active only by the machine list

## 2.7.11 -- 2026-10-31

- Merged work: config write path, exchange standard, review fixes

## 2.7.10 -- 2026-10-30

- The temperature chart no longer fails in DWC 3.6 (zoom plugin); the side bar scrolls inside when it is taller than the window

## 2.7.9 -- 2026-10-30

- Range picker: the button of the 3.6 line shows its range; the side bar group is called Probing

## 2.7.8 -- 2026-10-30

- The history takes a time range like CloudWatch; a scanned meter that is already set up opens its card; the meter test sends no name; the history shows an icon while it loads

## 2.7.7 -- 2026-10-30

- Pellet feed select readable in the dark theme; Power: scanned meters already set up open their card, the test sends no name, history empty state with icon

## 2.7.6 -- 2026-10-30

- Manifest: sbcRequired true (needs WorkshopService); side bar keeps the group names

## 2.7.5 -- 2026-10-30

- Job list: no program-name rewriting

## 2.7.4 -- 2026-10-29

- Phone layout fixes (44 px touch targets, no overflow), Workbench full-screen section picker, clamps hint, interrupted jobs off the table, Machine scale label

## 2.7.3 -- 2026-10-29

- Audit and UX fixes: Jog owns workzeroaxis.g, restart notice with time, shared pulse table with update and download, side bar tooltips, spacing, wider field

## 2.7.2 -- 2026-10-29

- State chips with an icon: the icon carries the color and there is no dot (family.css); chosen chip tinted

## 2.7.1 -- 2026-10-29

- PID chart read from the service (any screen), Activity shows its active filters, health state without the duplicate icon

## 2.7.0 -- 2026-10-29

- Side bars: no gray line, a chosen item goes to the start of its section; Printing: start-up chip without the mode rows, tests notice only when the chip is not green, no-sensor fault reading; Vision: settings cards packed in columns, laser crosses only with Laser mode; Zones: visible mode dot

## 2.6.10 -- 2026-10-28

- Design family: final shared styles

## 2.6.9 -- 2026-10-28

- Design family: page bar with lead, own design css removed, section color as --wf-sec

## 2.6.8 -- 2026-10-28

- Header badge icon always white; Lights: how-it-works note inside the Summary, save bar only with changes

## 2.6.7 -- 2026-10-28

- Minimalist design: neutral page bar with a solid badge, text side items with a section line, neutral cards with a 2 px top line, dot and word states, outline buttons, collapsible How it works

## 2.6.6 -- 2026-10-28

- Risk dialogs get their colored side bar back; one type scale (Roboto in the panels, no half sizes)

## 2.6.5 -- 2026-10-28

- Risk dialogs get their colored side bar back; one type scale (Roboto in the panels, no half sizes)

## 2.6.4 -- 2026-10-28

- Tapping the calendar again hides the history date fields

## 2.6.3 -- 2026-10-27

- Plan warnings in words, risk dialogs in DWC style, mesh point selection, link to Machine modes

## 2.6.2 -- 2026-10-27

- Consumption: long ranges (30 days) cover the whole range with averaged points; side bar no longer makes the page jump; start-up chip as in every page

## 2.6.1 -- 2026-10-26

- Run-time guard: the 3.6 build refuses to start on a host with window.DWC and the 3.7 build outside DWC 3.7.x (visible warning); shipped as a strict per-line zip (dwcVersion 3.6 / 3.7)

## 2.6.0 -- 2026-10-26

- Job view redesigned as cards (energy bar, cost, comparison with similar jobs of the same mode and material), with 7 / 30 day, mode and cancelled filters, sort order, totals, energy per process and CSV export
- Cost and energy so far of the job running now (live job or file), idle (standby) power in the history, monthly kWh limit with a warning in the page header, CSV export of the period bars
- Live panel says what to do when there is no meter or it stopped answering
- Meters: one card per meter (status, live power, ID / IP / version / key) and the new-meter form as a block of its own (divider, accent border, "New meter" title, Cancel / Test / Save and use); the guide to get the ID and key can be hidden
- Consumption.vue split into LiveSummary, PeriodSection, JobsSection (JobItem, JobSummary, RunningJob), HistorySection, BudgetCard, MeterCard and MeterHealth; the same on DWC 3.6 and 3.7

## 2.5.21 -- 2026-10-24

- Start-up assistant: active lines highlighted, single-step way back, dark select options; Lights time picker and defaults; Printing FFF switch; Mesh handles above the points

## 2.5.20 -- 2026-10-24

- Start-up card reports its pending count to the service (machine setup list)

## 2.5.19 -- 2026-10-23

- Follow a sign-in or logout made in another tab

## 2.5.18 -- 2026-10-23

- One sign-in for every tab (token in localStorage)

## 2.5.17 -- 2026-10-23

- Header: no health chip while signed out

## 2.5.16 -- 2026-10-23

- Compact live job strip in the bar; page header treats an expired session as sign in; numeric PIN field

## 2.5.15 -- 2026-10-23

- Page header asks who is signed in; PIN field is numeric

## 2.5.14 -- 2026-10-23

- Common page header: health chip, session chip, quiet start-up icon when ready

## 2.5.13 -- 2026-10-23

- Side bar sections no longer overflow the page on narrow screens (under 900 px)

## 2.5.12 -- 2026-10-22

- Side-bar pin only while the bar is open; Lights panel counts only the faults the service marks

## 2.5.11 -- 2026-10-22

- Pin on every side bar, thin scrollbars, one sign-in dialog

## 2.5.10 -- 2026-10-22

- Sign-in never opens by itself; keyboard only on touch

## 2.5.9 -- 2026-10-22

- Fix names, values and catalog markers the English rename left behind

## 2.5.8 -- 2026-10-22

- Sessions made clear: not-signed-in chip, sign-in on visitor 403, refusal toast

## 2.5.7 -- 2026-10-22

- Sign-in dialog focus and kiosk keyboard helper; Jog blocked touches explained

## 2.5.6 -- 2026-10-22

- Kiosk keyboard helper call, sign-in dialog font

## 2.5.5 -- 2026-10-22

- Jog and bars tell why an action is blocked and ask for the session; Jog loses the Machine pointer sections

## 2.5.4 -- 2026-10-22

- Sign-in dialog redesign and on-screen keyboard; single floating panel for power actions; risk bar on one line; Jog gear and scrollbar; side tabs transition

## 2.5.3 -- 2026-10-21

- PIN sign enters by itself when the PIN has the length that worked last time

## 2.5.2 -- 2026-10-21

- Side bar: pin next to the fold arrow keeps the bar open

## 2.5.1 -- 2026-10-21

- Page routes in English with redirects from the old ones, localStorage keys migrated to English

## 2.5.0 -- 2026-10-21

- No fixed currency or meter assumption, no-meter message, tariff and meter settings for technicians

## 2.4.5 -- 2026-10-21

- Add meter opens in its own card with a title and a Close button

## 2.4.4 -- 2026-10-21

- Consumption bars and meter editor receive their props again (renamed bindings repaired)

## 2.4.3 -- 2026-10-21

- Page reloads when the DWC language changes; Vision pins dsf-python below 3.7; meter wizard copy over http

## 2.4.2 -- 2026-10-21

- English migration: texts through the catalog, no in-browser translator, interfaces per part

## 2.4.1 -- 2026-10-20

- English names: remaining values, ids, theme panels and the Vision backend keys (fixes a mismatch with the page)

## 2.4.0 -- 2026-10-20

- All the code, data keys and enum values are in English; stored data is converted by the one-off migration script

## 2.3.2 -- 2026-10-18

- Start-up entry is a chip in the page header

## 2.3.1 -- 2026-10-17

- Start-up strip under the page header, same place as the other plugins

## 2.3.0 -- 2026-10-16

- Start-up card is now a dialog opened from a strip on the page (one card per function, progress, step-by-step assistant), with a plain explanation for every row

## 2.2.8 -- 2026-10-16

- Start-up assistant (shared piece), Lights: the strip pin is chosen in Advanced (plain LED removed)

## 2.2.7 -- 2026-10-15

- Start-up card (shared piece): Printing assistant renamed so it no longer collides with the card

## 2.2.6 -- 2026-10-15

- Rebuilt with the shared start-up card piece

## 2.2.5 -- 2026-10-15

- Spanish texts with accents and enie

## 2.2.4 -- 2026-10-14

- Hide every mention of another plugin when it is absent

## 2.2.3 -- 2026-10-14

- Cleanup: no more lookups of the old service Id (PiCustomCodes) or mentions of the removed custom G-codes

## 2.2.2 -- 2026-10-14

- One header only: the live reading moved to a Summary section

## 2.2.1 -- 2026-10-14

- Header is its own card above the live card, like the other pages

## 2.2.0 -- 2026-10-14

- The page has the side bar (By period, Jobs, History, Meter); the live card on top is the header and always shows

## 2.1.0 -- 2026-10-13

- Recent jobs: file and live job merged into one row, more detail per job (expandable, real power from the meter), the live job name without the third-party program

## 2.0.2 -- 2026-10-13

- Files and macros written by the plugin are in English; bilingual risk texts

## 2.0.1 -- 2026-10-13

- Official localization completed: no Spanish text left in the sources, texts with parameters are single keys

## 2.0.0 -- 2026-10-13

- Needs WorkshopService 2.0: calls its central API (POST /machine/WorkshopService/api) instead of the custom codes M9003 / M9010, which are gone
- The local key of the energy meter goes as plain text (no hex)

## 1.6.0 -- 2026-10-13

- Official DWC localization: es.json / en.json via registerPluginLocalization

## 1.5.2 -- 2026-10-12

- Heartbeat; system wording; origin tags

## 1.5.1 -- 2026-10-12

- Consumo: estado desde DWC y solo con la pagina a la vista; dwcVersion 3.6

## 1.5.0 -- 2026-10-11

- Carpetas en ingles bajo 0:/sys/workshop (datos, disenos, malla, cortar por partes); arreglos de la Mesa de trabajo

## 1.4.1 -- 2026-10-11

- Las paginas vuelven a cargar (punto y coma en safe-saving.js)

## 1.4.0 -- 2026-10-11

- Id nuevo en ingles (Workshop...) y guardado seguro ante cortes de luz

# TallerConsumo -- historial de versiones

## 1.3.1 -- 2026-10-10

- Compatibilidad con los Id nuevos en ingles (busca el servicio por el Id nuevo o el viejo); sin cambiar ningun Id todavia

## 1.3.0 -- 2026-10-10

- Varios medidores (por ejemplo la cama aparte): cada uno con su lectura y el total; consultas e historial por medidor

## 1.2.12 -- 2026-10-10

- Estilo comun segun DESIGN.md (alto de botones, colores de la paleta, encabezados)

## 1.2.11 -- 2026-10-10

- Los comandos de la pagina van por HTTP desde el primero (antes salian por G-code mientras cargaban los plugins) y reintentan ~15 s si el servicio se esta reiniciando

## 1.2.10 -- 2026-10-10

- Estandar de advertencias y nombre visible del servicio (Servicio de la Pi)

## 1.2.9 -- 2026-10-10

- Comandos M9003 en ingles; los nombres en español siguen como alias; traducciones al ingles completas

## 1.2.8 -- 2026-10-10

- Comunicacion: el aviso de falta el servicio de la Pi explica en el lugar como se comunica la Pi con la Duet (antes enlazaba a GitHub)

## 1.2.7 -- 2026-10-10

- Aviso con enlace a la explicacion cuando falta el servicio de la Pi (sin modo SBC, sin PiCustomCodes o detenido)

## 1.2.6 -- 2026-10-10

- Los trabajos en vivo (por red o USB) se nombran 'trabajo en vivo' en vez de un nombre de programa

## 1.2.5 -- 2026-10-10

- Linea de diseno comun: colores por significado, encabezado con el icono del menu, textos legibles con el tema claro de DWC

## 1.2.4 -- 2026-10-10

- Textos legibles con el tema claro de DWC

## 1.2.3 -- 2026-10-09

- Ctrl+rueda / Ctrl+tecla pasan al zoom de Chrome

## 1.2.2 -- 2026-10-09

- Salud del medidor: ultima lectura, lecturas buenas y fallas (% de exito), tiempo entre lecturas, duracion y reintentos, ultima falla

## 1.2.1 -- 2026-10-09

- Medidor: sin respaldo al original; estado 'configura un medidor' y boton Olvidar medidor (doble toque)

## 1.2.0 -- 2026-10-09

- Pagina redisenada: en vivo + hoy/mes/proyeccion, comparacion con el periodo anterior, trabajos con costo, historial 24h/7d/30d sin rampas falsas en huecos, y configuracion del medidor (buscar/probar/guardar)

## 1.1.3 -- 2026-10-09

- Graficos: el tooltip se ve tambien en escala 'sin picos' (antes quedaba fuera del grafico)

## 1.1.2 -- 2026-10-09

- Graficos: en escala logaritmica el eje Y muestra numeros (1, 2, 5 de cada decada)

## 1.1.1 -- 2026-10-08

- Escala de graficos: cambiar uno cambia todos

## 1.1.0 -- 2026-10-08

- Graficos: escala lineal / logaritmica / sin picos (boton abajo a la izquierda)

## 1.0.3 -- 2026-10-08

- Icono del menu: medidor (antes un rayo parecido al de Servicios)

## 1.0.2 -- 2026-10-08

- Nombre visible en ingles

## 1.0.1 -- 2026-10-08

- Graficos: los ejes mantienen el formato (3k, sin diagonal) despues de zoom/pan

