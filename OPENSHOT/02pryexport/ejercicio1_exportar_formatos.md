# Ejercicio 1: Exportar un video a distintos formatos

**Módulo:** Grado Medio SMR  
**Herramienta:** OpenShot Video Editor  
**Carpeta de trabajo:** `OPENSHOT/02pryexport/`

---

## Objetivo

Importar un video de campanas en OpenShot y exportarlo en dos formatos diferentes:

1. **AVI con compresión MPEG2** — para comparar tamaño con el original sin compresión
2. **Formato web para YouTube** — optimizado para streaming en internet

El objetivo es observar cómo cambia el tamaño del archivo según el formato y la compresión.

---

## Paso A: Preparar las carpetas

1. Abre tu carpeta personal de documentos.
2. Crea una carpeta nueva llamada `OPENSHOT`.
3. Entra en esa carpeta y crea otra dentro llamada `02pryexport`.
4. Descarga del Aula Virtual el video `02campanas.AVI` y cópialo dentro de `02pryexport`.

> **Nota:** El archivo original pesa unos **39,4 MB**. Es un AVI sin compresión, de 21 segundos de duración, 640×480 píxeles a 30 fps.

Antes de abrir OpenShot, reproduce el video con VLC para comprobar que se descargó correctamente.

---

## Paso B: Importar el video en OpenShot

1. Abre OpenShot. Verás la ventana principal con:
   - La **línea de tiempo** vacía en la parte inferior
   - La **ventana de previsualización** a la derecha
   - El panel de **Archivos del proyecto** a la izquierda
2. Ve al menú **Archivo → Importar archivos**.
3. Busca `02campanas.AVI` dentro de `02pryexport`. Selecciónalo y haz clic en **Añadir**.
4. El video aparece en el panel de Archivos del proyecto con su nombre y duración (`00:00:22` aproximadamente).

---

## Paso C: Colocar el video en la línea de tiempo

1. Haz clic sobre el video en el panel de Archivos del proyecto.
2. Sin soltar el botón del ratón, arrástralo hacia abajo y suéltalo sobre **Pista 1** o **Pista 2** en la línea de tiempo.
3. Aparece un bloque de color representando el clip. El video ya está listo para exportar.

---

## Paso D: Exportar en formato AVI (MPEG2)

1. Ve a **Archivo → Exportar video** (o usa el icono de exportar en la barra de herramientas).
2. Rellena los campos:

| Campo | Valor |
|-------|-------|
| Nombre del archivo | `campanas_avimpeg2` |
| Exportar a carpeta | `02pryexport` |
| Perfil | Todos los formatos |
| Objetivo (Destino) | AVI (mpeg2) |
| Perfil de video | DV/DVD NTSC |
| Calidad | Media |

3. Haz clic en **Exportar video** y espera a que termine.
4. Ve a `02pryexport` y comprueba el tamaño del archivo resultante.

> **Resultado esperado:** El video exportado pesa unos **13,4 MB** (aproximadamente un tercio del original). La compresión MPEG2 reduce el tamaño sin pérdida visual importante.

5. Reproduce el video exportado con VLC y compáralo visualmente con el original.

---

## Paso E: Exportar en formato Web (YouTube)

1. Ve de nuevo a **Archivo → Exportar video**.
2. Rellena los campos:

| Campo | Valor |
|-------|-------|
| Nombre del archivo | `campanas_web` |
| Exportar a carpeta | `02pryexport` |
| Perfil | Perfil Web |
| Objetivo (Destino) | YouTube HD |
| Perfil de video | HD 720p a 25 fps |
| Calidad | Baja |

3. Haz clic en **Exportar video**.
4. Ve a `02pryexport` y comprueba el tamaño del archivo resultante.

> **Resultado esperado:** El archivo web será bastante más pequeño que el AVI MPEG2. El formato YouTube usa H.264 con alta compresión, pensado para streaming donde el ancho de banda es limitado.

5. Reproduce el video con VLC y comprueba que se ve correctamente.

---

## Entrega

Sube el archivo `campanas_web` a la entrega del **Aula Virtual**.

---

## Comparativa de formatos

| Archivo | Formato | Códec | Tamaño aprox. |
|---------|---------|-------|---------------|
| `02campanas.AVI` | AVI | Sin compresión | ~39,4 MB |
| `campanas_avimpeg2.avi` | AVI | MPEG2 | ~13,4 MB |
| `campanas_web.mp4` | MP4 | H.264 | Mucho menor |
