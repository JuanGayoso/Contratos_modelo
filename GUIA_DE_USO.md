# Guía de uso

## 1. Elegir el modelo

| Si va a contratar… | Use |
|---|---|
| El proyecto de arquitectura | `01-diseno-arquitectonico` |
| La ejecución de obra (mano de obra, materiales, supervisión, gestión, equipos) | `02-construccion` |
| El diseño de una ingeniería | `03-diseno-ingenieria-especialistas` |
| Un estudio preliminar o una subespecialidad | `04-estudios-y-subespecialidades` |

Use un contrato por cada contratado.

## 2. Cómo está armado cada contrato

| Pieza | Archivo | ¿Se edita? |
|---|---|---|
| Convenio: partes, objeto, documentos, documento base y firmas | `…_CONVENIO_Y_DATOS.docx` | Se completa |
| Datos del Contrato: todo lo propio del proyecto | `…_CONVENIO_Y_DATOS.docx` | Se completa |
| Condiciones Generales y anexos o módulos | `…_BASE.pdf` (referencia); `…_BASE.docx` para consulta | **No** |
| Alcance y, en su caso, oferta y programa | Los preparan las Partes | Sí |

## 3. Pasos

1. Descargue el ZIP del modelo (`…_PLANTILLA.zip`). Trae la base y el Convenio y Datos de la misma versión, con sus huellas.
2. Compruebe la huella de la base (ver el [README](README.md#integridad-huella-sha-256)). Debe coincidir con la escrita en el Convenio.
3. Redacte el Alcance. Es el documento que más influye en el resultado.
4. En los Datos, elija:
   - una opción de precio;
   - una vía de controversias;
   - las opciones secundarias (X) que correspondan;
   - los anexos o módulos que rigen;
   - la ficha de la especialidad, en especialistas y estudios.
5. Complete todos los espacios del Word. El control de cambios ya viene activado: lo escrito quedará marcado; use la vista «Sin marcas» para leerlo limpio o generar el PDF de firma. Lo que no se use se llena con «No aplica».
6. Si usa condiciones de satisfacción, fije los indicadores con la guía que trae el modelo **Completo** y anótelos en la matriz de los Datos.
7. Haga revisar por un abogado el Convenio, los Datos, los anexos elegidos y las condiciones Z.
8. Firmen las Partes. Adjunten o entreguen la base en PDF y conserven la misma copia.

## 4. Cómo cambiar algo sin tocar la base

- Todo cambio, supresión o agregado se escribe en los Datos como **condición Z**, indicando qué modifica.
- Cuando una ficha dice que se ajusta al proyecto (tachar o agregar), ese ajuste se escribe en los Datos o en el Alcance, no sobre el PDF.
- Para «otra especialidad», desarrolle en los Datos y en el Alcance lo que la ficha en blanco pide.
- Los Datos prevalecen sobre las condiciones generales y las fichas, según el orden que fija cada Convenio. Una condición Z no deja sin efecto normas imperativas.
- Si edita la base, la huella deja de coincidir: ya no es el modelo publicado y debe revisarse completa.

## 5. Qué revisar en cada contrato y qué no

| Con la huella verificada | Siempre |
|---|---|
| No hace falta volver a comparar el texto de la base con la versión publicada | Datos del Contrato, Alcance, opciones y anexos elegidos, condiciones Z, facultades de los firmantes, vigencia de las normas y tratamiento tributario |

La base necesita una primera revisión legal por quien vaya a usarla; la huella permite no repetir la comparación del texto en cada nuevo contrato.

## 6. Particularidades

- **Arquitectura:** precio A, C o E; anexos de BIM, integridad, propiedad intelectual, colaboración con fondo común y condiciones de satisfacción.
- **Construcción:** además de las opciones, se activan módulos del Contratista (MSC) y del Contratante (MSCt) en el tablero de los Datos.
- **Especialistas:** una ficha por especialidad. Si no marca nivel de propiedad intelectual, rige la licencia limitada al proyecto.
- **Estudios y subespecialidades:** precio A, B (unitarios) o E; marque el anexo de trabajo de campo si hay muestras o ensayos, y el de bienes y arte si hay compras.

## 7. Nuevas versiones

Una versión publicada no se sobrescribe. Todo cambio del texto base sale con un número de versión nuevo, un archivo nuevo y una huella nueva. Los contratos ya firmados siguen rigiéndose por la versión que citan.
