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
6. **Usar este plano**: la obra se construye con esas medidas (de 16 a 80 ft de frente y de 16 a 60 ft de fondo, contorno rectangular).

## Techo
- **Trusses**: armaduras de fábrica.
- **Rafters**: techo armado a mano con ceiling joists, ridge board, rafters en pares y collar ties.

Todas las casas llevan muros interiores (pasillo, recámaras y cocina), y con basement se arma la escalera con su hueco en el piso.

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
