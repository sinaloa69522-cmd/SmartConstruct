# SmartConstruct

Simulador interactivo en 3D para construir una casa en Estados Unidos paso a paso, como en la vida real: medidas en pies y pulgadas, código IRC, inspecciones del Building Department y reglas de seguridad de OSHA.

## Tipos de cimentación
En el paso de planos eliges:
- **Slab**: footings, stem wall de block y losa sobre el terreno (31 pasos).
- **Crawl space**: stem wall más alto con ventilas, barrera de vapor, viga central sobre pilares, joists y subfloor (33 pasos).
- **Basement**: excavación completa de 8 ft, muros de concreto colados en cimbra, waterproofing y drain tile, losa del sótano, viga de acero con lally columns, joists, subfloor y relleno al final (33 pasos).

## Techo
- **Trusses**: armaduras de fábrica.
- **Rafters**: techo armado a mano con ceiling joists, ridge board, rafters en pares y collar ties.

Todas las casas llevan muros interiores (pasillo, recámaras y cocina), y con basement se arma la escalera con su hueco en el piso.

## Fases
1. **Preparación**: planos y permiso, limpieza del terreno, trazo con estacas e hilos
2. **Excavación**: zanjas y compactación
3. **Cimentación**: rebar, inspección de footings, footings, dowels, stem wall de block, anchor bolts, impermeabilización, slab
4. **Framing**: sill plate, muros, apuntalado, sheathing de OSB, inspección de framing
5. **Techo**: armaduras, forro, fascia y gotero, membrana, tejas, caballete
6. **Puertas y ventanas**: house wrap, cinta tapajuntas, ventanas, puertas, sellado
7. **Acabado**: siding con color a elegir, inspección final

Cada paso explica cómo se hace en la vida real (herramientas, materiales y seguridad), y algunos tienen decisiones de encargado que afectan costo, días y calidad.

## Cómo usarlo
Abre `index.html` en el navegador. Usa three.js r128 desde cdnjs, así que no necesita instalar nada.

- Arrastra para girar la vista y usa la rueda o pellizca para acercar.
- El avance se guarda en el navegador (localStorage).
- Se puede instalar como app (PWA) con el botón "Instalar app", y funciona sin internet una vez instalada. La instalación funciona desde GitHub Pages (https).
