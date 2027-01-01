# SmartConstruct

Simulador interactivo en 3D para construir una casa en Estados Unidos paso a paso, como en la vida real: medidas en pies y pulgadas, código IRC, inspecciones del Building Department y reglas de seguridad de OSHA.

## Tipos de cimentación
En el paso de planos eliges:
- **Slab**: footings, stem wall de block y losa sobre el terreno (31 pasos).
- **Crawl space**: stem wall más alto con ventilas, barrera de vapor, viga central sobre pilares, joists y subfloor (33 pasos).
- **Basement**: excavación completa de 8 ft, muros de concreto colados en cimbra, waterproofing y drain tile, losa del sótano, viga de acero con lally columns, joists, subfloor y relleno al final (33 pasos).

## Usar un plano real
En el paso de Planos toca **Subir mi plano**:
1. Sube una foto, imagen o PDF del plano (o dibuja sobre la cuadrícula, donde cada cuadro es 1 ft).
2. **Escala**: toca dos puntos con una medida conocida y escribe cuántos pies mide.
3. **Contorno**: toca dos esquinas opuestas de la casa (el lado de abajo es el frente).
4. **Muros interiores**, **puertas** y **ventanas**: tócalos sobre el plano.
5. **Áreas**: elige el tipo (recámara, baño, cocina, sala, lavandería…) o un equipo (escalera del basement, panel eléctrico, water heater, furnace/A.C.), escribe el nombre como viene en el plano y toca dentro del cuarto. Las instalaciones se acomodan por cuarto: tina, inodoro y lavabo en cada baño, fregadero y gabinetes en la cocina, lámpara y rejilla en cada cuarto, loseta en baños y alfombra en recámaras.
Con **2 pisos**, el editor tiene pestañas **Planta baja** y **Planta alta**: el contorno y la escala son los mismos, y en la planta alta calcas sus muros, ventanas y áreas (los muros de abajo se ven tenues como guía). Si no calcas la planta alta, se copia la distribución de abajo.
6. **Usar este plano**: la obra se construye con esas medidas (de 16 a 80 ft de frente y de 16 a 60 ft de fondo, contorno rectangular).

## Techo
- **Trusses**: armaduras de fábrica.
- **Rafters**: techo armado a mano con ceiling joists, ridge board, rafters en pares y collar ties.
- **Estilo**: dos aguas (gable), cuatro aguas (hip) o dutch hip (holandés: hip con un gable chico arriba). También puedes **combinarlos**: cada extremo del techo lleva su propio estilo (por ejemplo gable al frente y hip atrás), como lo pida tu plano.
- Dos aguas (gable) o cuatro aguas (hip): En hip la cumbrera es más corta, hay trusses de cadera (step-down) o hip y jack rafters, el OSB y los shingles se cortan en diagonal, los caballetes tapan las 4 cadenas, y el alero con soffit da la vuelta completa.
- **Caída (pitch)**: 4/12, 5/12, 6/12, 8/12, 10/12 o 12/12. Desde 8/12 los trusses llevan talón alto (raised heel) para que el alero quede arriba de las ventanas. Si la casa es más honda que ancha, la cumbrera corre de frente a fondo.

Todas las casas llevan muros interiores (pasillo, recámaras y cocina), y con basement se arma la escalera con su hueco en el piso.

## Pisos
- **1 piso** o **2 pisos**. Con 2 pisos se agregan el sistema de piso de la planta alta (rim, joists a 16 in o.c. con el hueco de escalera y subfloor de 3/4 in), los muros exteriores e interiores de arriba, y la escalera entre pisos con pasamanos y barandal. OSB, house wrap, ventanas, siding y aislamiento cubren los dos pisos, y el techo queda arriba.
- Instalaciones por piso: el baño de arriba drena por el sistema de piso al stack (o baja por el muro exterior si no queda encima del de abajo), el PEX sube por los muros, los ductos de arriba van por el ático con un chase desde el furnace, y cada cuarto lleva su lámpara.
- El botón **Ocultar 2º piso** corta la casa a la altura del techo de la planta baja para ver adentro.

## Fases
1. **Preparación**: planos y permiso, limpieza del terreno, trazo con estacas e hilos
2. **Excavación**: zanjas y compactación
3. **Cimentación**: rebar, inspección de footings, footings, dowels, stem wall de block, anchor bolts, impermeabilización, plomería bajo la losa (drenaje, línea de agua y prueba, en slab y basement) antes de colar, slab
4. **Framing**: sill plate, muros, apuntalado, sheathing de OSB, inspección de framing
5. **Techo**: armaduras, sub-fascia y box eaves, forro, gotero, membrana, tejas, caballete
6. **Puertas y ventanas**: house wrap, cinta tapajuntas, ventanas, puertas, sellado
7. **Instalaciones MEP (rough-in)**: plomería (DWV con vent stack, PEX, water heater, tina), HVAC (furnace, condensadora, ductos y registros), eléctrico (medidor, panel de 200 A, cajas, Romex, luces) e inspección de rough-in. Se hace con la casa techada y antes del siding y drywall; en crawl space y basement la plomería, el furnace y los ductos van bajo el piso, y los registros quedan en el piso
8. **Exterior**: box eaves y soffit ventilado, siding con color a elegir
9. **Interiores**: aislamiento de muros y su inspección, drywall (techo, muros, cinta y mud), blown-in del ático, primer y pintura, puertas interiores, baseboard y casing, pisos (LVP, loseta y alfombra), gabinetes y countertops, trim-out MEP 
10. **Deck, porch y jardín**: porch de concreto y steps según el IRC (con barandal y pasamanos cuando se requieren), deck de madera tratada en la puerta trasera (footings, postes, ledger con flashing, joists, decking, barandal y escalones), landscaping (nivelación final, driveway, walkway, sod, arbustos y árboles) e inspección final para el Certificate of Occupancy

Cada paso explica cómo se hace en la vida real (herramientas, materiales y seguridad), y algunos tienen decisiones de encargado que afectan costo, días y calidad.

## Cómo usarlo
Abre `index.html` en el navegador. Usa three.js r128 desde cdnjs, así que no necesita instalar nada.

- Arrastra para girar la vista y usa la rueda o pellizca para acercar.
- El avance se guarda en el navegador (localStorage).
- Se puede instalar como app (PWA) con el botón "Instalar app", y funciona sin internet una vez instalada. La instalación funciona desde GitHub Pages (https).

## Calcar techo y elevaciones

En el editor del plano:
- **Techo**: sobre el contorno se dibujan las líneas del techo. Toca cada extremo para cambiarlo entre gable, hip y dutch hip, y elige la caída (pitch), como viene en el roof plan.
- **Elevación**: sube la hoja de elevación (imagen o la página del PDF), marca la escala con una cota y toca el piso terminado, el top plate y la cumbrera. La app saca la altura de los muros (8, 9 o 10 ft) y la caída del techo, y la obra se arma con esas medidas.
- También puedes elegir la altura de muros directamente en el paso de planos.

## Calcar la planta alta

Los botones **Planta baja** y **Planta alta** siempre están en el editor (si calcas la planta alta, la casa queda de 2 pisos). La planta alta puede estar:
- En el **mismo contorno** que la baja (por defecto).
- En **otra parte de la misma hoja**: toca «Está en otra parte de esta hoja» y marca su contorno.
- En **otra hoja o página del PDF**: «Subir hoja de la planta alta», marca su escala y su contorno.

En cada planta se ven tenues los muros de la otra, alineados, para que cuadren escaleras, baños y muros de carga.

## Escalera del plano

Con la herramienta **Escalera** del editor eliges la forma (recta, en L o en U), marcas el hueco y tocas donde empieza a subir. La obra arma esa escalera con zancos, huellas, descanso y pasamanos, y deja el hueco con barandal en el piso de arriba en ese mismo lugar.

## Materiales de fachada

En el paso **Revestimiento exterior** eliges el material: vinyl lap, fiber cement (Hardie lap), board & batten, cedar shakes, ladrillo (brick veneer), piedra (stone veneer) o stucco, cada uno con sus propios colores. Con siding, shakes o stucco puedes agregar un zócalo (wainscot) de piedra o ladrillo de 30 in en el primer piso. Los pasos, materiales, días y costo del paso cambian según lo que elijas.

## Herramientas de obra

- **Materiales y presupuesto:** lista de materiales calculada de tu casa (concreto, varilla, studs, OSB, shingles, siding, drywall…) con precios aproximados. Se descarga en CSV para Excel.
- **Calendario:** plan de obra tipo Gantt por fase, con los días de curado del concreto.
- **Modo examen:** 12 preguntas al azar, tipo examen de contratista, con resultado por fase.
- **Zona climática (IECC):** en el panel de planos eliges tu zona. Cambian la frost line, el aislamiento de muros y ático, y en zona de huracanes se piden hurricane ties.
- **Inspecciones:** cada inspección muestra lo que revisa el inspector. Si cometiste errores de obra desde la última, la reprueban y pagas reinspección.

## Garage e idioma

- **Garage attached** de 1 o 2 carros (13×22 o 22×22 ft) a la derecha de la casa: slab con orilla engrosada, muros, trusses, techo, puerta seccional, drywall 5/8 tipo X hacia la casa y driveway. Se elige en el paso 1 y suma su material y costo.
- **English / Español**: botón en la parte de abajo del panel. En inglés se traducen los pasos (título, descripción, cómo se hace, herramientas, materiales, seguridad y preguntas), la interfaz, los avisos y la lista de materiales. El reporte PDF y el editor de planos también salen en inglés.

## Proyectos en México
Arriba del panel eliges **Proyectos en USA** o **Proyectos en México**. Cada país guarda sus propias obras por separado, y al cambiar se guarda la que tenías abierta.

En México la casa se construye con el sistema mexicano, paso a paso:
- **Proyecto y licencia** con DRO (Director Responsable de Obra) y su lona de licencia.
- **Preliminares:** limpieza y despalme, trazo con puentes, hilos y cal, y excavación de cepas.
- **Cimentación:** plantilla de concreto pobre y zapata corrida con contratrabe, o cimiento de piedra braza con dala de desplante. Impermeabilización y relleno de tepetate compactado.
- **Muros de block o tabique** hilada por hilada, con castillos de armex, cerramientos y dala de cerramiento.
- **Losa maciza o de vigueta y bovedilla** con cimbra, puntales, armado, poliducto y colado. Pretil, pendientes, bajantes e impermeabilizante rojo o blanco.
- **Instalaciones:** drenaje de PVC con registros, cisterna, tinaco, calentador (o calentador solar), gas, mufa y medidor de CFE y centro de carga.
- **Acabados:** firme, aplanados de mortero y yeso, piso cerámico, azulejo, pintura, ventanas de aluminio, protecciones de herrería, puertas, cocina integral y baños.
- **Exterior:** barda perimetral con portón, cochera, banqueta y jardín, y aviso de terminación de obra. La barda puede ser de block aplanado, block aparente, tabique aparente, murete con reja o malla ciclónica (o sin barda), y el portón corredizo de lámina, corredizo de barrotes, de madera con herrería o abatible de 2 hojas.

Más opciones para México:
- **Nómina de la cuadrilla:** la raya semanal de maestro, oficiales y peones por cada semana de obra, los destajos de los especialistas y cuánto es mano de obra contra material.
- **Trámites:** alineamiento, uso de suelo, licencia, IMSS, agua, CFE, aviso de terminación y catastro, con tiempos, costos aproximados por estado y si ya están hechos.
- **Cuarto de azotea** con lavadero, tendedero y escalera marina.
- **Cochera techada** con losa sobre columnas y terraza con barandal encima (con puerta desde la planta alta en casas de 2 plantas).
- **Lluvia de temporal:** si falta el pretil con pendientes se encharca la azotea, y si falta el impermeabilizante salen goteras y manchas en el plafón.

El vecindario también es mexicano: casas pegadas a tu terreno con azotea, tinaco, herrería y fachadas de colores, algunas en obra negra con varillas, un edificio de departamentos, una tiendita de abarrotes, banquetas y postes con cables. Las casas que tapan la vista de tu obra se ocultan solas.

Las opciones del plano son en metros: estilo de fachada (sencilla, moderna, colonial o contemporánea, con marquesinas y, en casas de 2 plantas, balcón volado con puerta de cristal), forma de la casa (rectangular, en L, en T o en U, con anexos atrás que se construyen con su cimentación, muros, castillos, losa, pretil y acabados), niveles, altura, cimentación, muros, losa, impermeabilizante, color de fachada, calentador solar, barda y estado (los 32 estados, con su factor de precio y zona sísmica). Los costos y la lista de materiales salen en pesos, el DRO revisa la obra antes de cada colado, y el crédito se libera en ministraciones.

## Más herramientas
- **Costos por estado:** en el paso de planos eliges tu estado. Los precios de materiales y mano de obra se ajustan (por ejemplo California +32%, Texas −10%) y la zona climática se pone sola.
- **Electrodomésticos y lavandería:** estufa con campana, refrigerador, lavaplatos, y lavadora y secadora en el cuarto de lavado (o en el garage si no hay).
- **Draws del préstamo:** cómo el banco libera el dinero de un construction loan por etapas, con el monto de cada draw, lo que ya está pagado y el interés estimado.
- **Prueba de lluvia:** llueve sobre la obra y ves si el techo, las canaletas y la nivelación del terreno sacan el agua lejos de la casa (IRC R401.3).
- **Video time-lapse:** graba un video de la casa construyéndose pieza por pieza mientras la cámara gira, a velocidad normal, lenta o muy lenta, y lo descarga.
- **Techo de lámina (standing seam):** alternativa a los shingles, con paneles de 16 in del alero a la cumbrera, también en el garage. Cuesta más y dura 40 a 70 años.
- **Paneles solares y cerca:** opciones del paso de planos. Los paneles van en el techo del frente con los pasillos de bomberos de IRC R324, y la cerca de privacidad de 6 ft de cedro rodea el patio de atrás con su puerta.

