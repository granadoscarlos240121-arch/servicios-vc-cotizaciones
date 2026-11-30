# SERVICIOS VC — Sistema de cotizaciones

Aplicación web progresiva (PWA) para crear cotizaciones y registrar la recepción de equipos desde teléfono o computadora.

## Funciones de esta primera versión
- Datos del cliente y del negocio.
- Recepción del equipo: tipo, marca, modelo, potencia HP y número de serie.
- Motivo de ingreso al taller y diagnóstico técnico.
- Varios conceptos por cotización, cada uno con descripción, marca, modelo, HP, cantidad y precio.
- Cálculo de subtotal, IVA configurable (16% o 0%), anticipo y saldo.
- Folios automáticos VC-0001, VC-0002...
- Historial para abrir y eliminar cotizaciones guardadas.
- Documento imprimible que puede guardarse como PDF desde el navegador.
- Instalación como PWA y caché básica para uso posterior sin conexión.

## Publicación con GitHub Pages
1. Abre **Settings** del repositorio.
2. En el menú lateral entra a **Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama **main** y la carpeta **/(root)**.
5. Pulsa **Save** y espera a que GitHub publique el sitio.
6. La dirección será `https://granadoscarlos240121-arch.github.io/servicios-vc-cotizaciones/`.

## Importante sobre los datos
Las cotizaciones y los datos del negocio se guardan localmente en el navegador del dispositivo. Esta versión no sincroniza entre dispositivos ni tiene respaldo automático en la nube. No borres los datos del sitio ni cambies de navegador sin antes guardar los PDFs. Para una versión futura conviene añadir exportación y respaldo.

## Actualizaciones
El código fuente se encuentra en este repositorio. Los cambios que se suban a la rama `main` se publicarán mediante GitHub Pages cuando el despliegue termine.
