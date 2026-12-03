# Guía de entrega · ISC · Prácticas 9, 10 y 11

Solo los incisos de ISC y los elementos comunes aplicables. Farmacia es el proyecto propio y agua CDMX el asignado. Se conservan los números del documento. No se incluye la práctica 12.

## Preparación y entrega

1. Desde main actualizado creen la rama indicada en el PDF, practica9-12, si aún no existe. El nombre de la rama abarca el bloque del curso. La carpeta de esta entrega se llama practica9-11.
2. Descompriman en la raíz del repositorio. Conserven las prácticas anteriores. Integren el contenido de README-ISC.md al inicio del README.md del equipo, sin borrar sus aportaciones. Incluyan compose911.yaml, .github/workflows/isc911.yml y la carpeta practica9-11 completa. Esta guía es para el equipo. No suban el ZIP.
3. Abran Docker Desktop en modo Linux. Desde PowerShell en la raíz ejecuten lo siguiente. Solo usen el servicio desechable incluido porque reconstruir.sql y el DDL universitario borran sus bases de prueba.

~~~powershell
docker compose -f compose911.yaml up --build --abort-on-container-exit --exit-code-from runner
$LASTEXITCODE
~~~

4. Comprueben FIN y código 0. Revisen rendimiento.md y los CSV actualizados. Si falla, corrijan el primer error antes de presentar los resultados. Conserven los archivos generados. Los CSV iniciales son referencias locales. Los tiempos y planes requieren PostgreSQL.
5. Cada integrante revisa, explica y firma su archivo, realiza su propio commit y participa en la revisión. Abran los PR solicitados, comprueben Actions y añadan enlaces reales de revisión y ejecución al README antes de integrar a main. No confundan el archivo del flujo con la evidencia de ejecución.

## Mapa de entrega dentro de practica9-11

|Punto|Archivos|Qué se demuestra|
|---|---|---|
|1.1|calculo.md, base/grupo.txt, consultas/T1–T5.sql, base/T1–T5.csv y evidencias/T1–T5.csv y PNG|Cinco expresiones seguras, equivalencia SQL y comparación por identificadores.|
|1.2|calculo.md|T1 en dominios, variables libres y ligadas, comparación de claridad.|
|1.3|calculo.md y T5|División de la pregunta 13 anterior. Conserven la evidencia histórica y expliquen el cambio de datos.|
|3.1|consultas.md, indice.json, consultas/01.sql a 27.sql y sus CSV en evidencias|01–02 DISTINCT y orden, 03–05 filtros, 06–07 agregados, 08–10 agrupación, 11–14 reuniones, 15–16 conjuntos, 17–19 subconsultas WHERE, 20–21 FROM, 22–24 correlacionadas, 25–27 CTE y ventanas.|
|3.2|universidad/, cuestionario-21-40.sql y .md, evidencias/U21.csv a U40.csv|Veinte preguntas universitarias con resultados.|
|3.3|rendimiento.md, reconstruir.sql, migraciones/003-indice.sql y evidencias/antes.json, despues.json, sin-uso.json, insercion.json y bytes.txt|150 000 filas de prueba, índice, planes, aceleración, espacio, filtro alternativo e inserción de 10 000 filas. Esperen la ejecución antes de entregar.|
|3.4|agua/, almacen.md, consultas/A1.sql a A3.sql y CSV respectivos|Consumo acumulado, clasificación de alcaldías y promedio por desarrollo. Comparar con el tablero sin filtros.|
|Individual|integrantes/, consultas/28.sql a 36.sql y sus CSV|David 28–30, Valeria 31–33, Angela 34–36. La primera de cada terna es correlacionada.|
|Soporte común|datos/limpio/, migraciones/000 a 002, base/carga.sql, Dockerfile, ejecutar.py y archivos de raíz|Reconstrucción de los datos del equipo, validación y automatización. Las reglas existentes vienen de práctica 4.|

## Cinco capturas del punto 1.1

Abran [RelaX](https://dbis-uibk.github.io/relax/), entren al editor de grupos, peguen todo base/grupo.txt, ejecuten la vista previa y seleccionen Farmacontrol. En TRC peguen una fórmula a la vez y ejecuten. Seleccionen el resultado final. Con Win + Mayús + S incluyan grupo, expresión, encabezado, total y primeras filas. Guarden en practica9-11/evidencias respetando mayúsculas. Si el resultado está vacío muestren el encabezado y cero filas sin error. Para los resultados largos conserven el CSV completo. Las imágenes ya tienen enlace en calculo.md.

### T1.png · ¿Qué artículos cuestan 180 pesos o más?

~~~text
{ p.id | producto(p) and p.precioventa >= 180 }
~~~

Resultado esperado · 264 productos.

### T2.png · ¿Qué productos tienen un lote con nueve unidades?

~~~text
{ p.id | producto(p) and exists l (lote(l) and l.producto_id = p.id and l.disponibles = 9) }
~~~

Resultado esperado · 4 productos con ID 7, 29, 347 y 471.

### T3.png · ¿Qué fabricantes no tienen productos?

~~~text
{ f.id | fabricante(f) and not exists p (producto(p) and p.fabricante_id = f.id) }
~~~

Resultado esperado · 0 fabricantes.

### T4.png · ¿Qué ventas se pagaron con tarjeta?

~~~text
{ v.id | venta(v) and v.metodopago = 'TARJETA' }
~~~

Resultado esperado · 385 ventas.

### T5.png · ¿Qué compras con detalle incluyen todos los productos con receta?

~~~text
{ d.compra_id | detalle_compra(d) and not exists m (medicamento(m) and m.requierereceta = true and not exists x (detalle_compra(x) and x.compra_id = d.compra_id and x.producto_id = m.producto_id)) }
~~~

Resultado esperado · 0 compras. El grupo conserva la única compra con el medicamento obligatorio 4, como se explica en calculo.md.

Los demás puntos del alcance se documentan con archivos, resultados y enlaces. Como respaldo opcional pueden guardar una captura de los dos planes en rendimiento.md y otra del flujo verde en Actions. No sustituyen los archivos ni los enlaces.
