# Proyecto Linez — mapa de escuelas y estaciones de línea

Este proyecto tiene dos archivos para publicar y uno de referencia:

- **`Codigo.gs`** → pegar en un proyecto de Google Apps Script (el backend).
- **`index.html`** → el sitio web (mapa público + edición). Se puede alojar en GitHub Pages,
  igual que el proyecto base que compartiste.
- **`Registros_escuelas_linez.xlsx`** (el que ya tenías) → subilo/pegalo como pestañas del
  Google Sheet indicado más abajo, respetando los nombres de hoja y columnas tal cual están.

## 1. Preparar el Google Sheet

Usá (o creá) el Google Sheet con ID:

```
1bYLFaB9Z53qRb85MqlCqgjSRZ0O3vMjnIwfsF4rOQeM
```

Debe tener estas 5 pestañas, con estos nombres **exactos** (son los que ya trae tu Excel):

| Hoja | Contenido |
|---|---|
| `Registro_basico` | Los puntos que se ven en el mapa (escuelas y estaciones). Columnas A→K ya definidas en tu Excel (`ID_REGISTRO, CREADO_EN, ACTUALIZADO_EN, CATEGORIA, NOMBRE_REFERENCIA, DIRECCION, LAT, LONG, FOTO_URL, OBSERVACIONES, USUARIO`). El script agrega una columna **L (`BAJA`)** para las bajas lógicas — dejala vacía en los registros existentes. |
| `Registros_avanzados` | La "ficha ampliada" (una fila por `ID_REGISTRO`), con las 27 columnas que ya tenías (fotos antiguas/actuales, planos, provincia/departamento/localidad, tipo y estado del edificio, fuentes, informante, etc.). |
| `Referencias` | Las listas desplegables: `LOCALIDAD, DEPARTAMENTO, PROVINCIA` (para los combos dependientes), `EMPLAZAMIENTO (actual)`, `TIPO DE EDIFICIO`, `ESTADO DEL EDIFICIO`, `USO ACTUAL`, `CATEGORÍA USO`, `CATEGORIA` (Escuela Linez / Estación ferroviaria). |
| `Usuario` | Usuarios y contraseñas: `Fecha, Nombre, Apellido, Teléfono de contacto, usuario, Clave, Solicitud, Mail, Tipo_acceso_otorgado`. En **`Tipo_acceso_otorgado`** poné `ADMIN` o `GENERAL` para habilitar a cada persona (si está vacío, el usuario no puede entrar aunque tenga clave). |
| `Id` | Configuración: fila 1 `Carpeta_drive` / `1vUHY7z0X3XTJjWEeIQ_O7xILGg5BQOac`, fila 2 `Google_Sheet` / el ID de este mismo Sheet. El backend lee de acá la carpeta donde van las fotos. |

Tus 45 registros de `Registro_basico` (todos `Escuela Linez`) y las 2313 filas de
`Referencias` (localidades de todo el país) van a aparecer automáticamente en el mapa apenas
publiques el backend — no hace falta cargarlos de nuevo a mano.

## 2. Publicar el backend (Apps Script)

1. Abrí el Google Sheet → **Extensiones → Apps Script**.
2. Borrá el contenido de `Código.gs` (o el archivo que aparezca) y pegá el contenido de
   **`Codigo.gs`** de esta entrega.
3. Guardá y andá a **Implementar → Nueva implementación**.
4. Tipo: **Aplicación web**.
   - Ejecutar como: **Yo (tu cuenta)**.
   - Quién tiene acceso: **Cualquier usuario**.
5. Autorizá los permisos (Sheets + Drive) y copiá la **URL del Web App** que te da (termina en `/exec`).

Cada vez que modifiques el código, tenés que crear una **nueva versión** de la implementación
para que los cambios se vean reflejados en la URL publicada.

## 3. Conectar el frontend

Abrí `index.html` y reemplazá esta línea (cerca del principio del `<script>` final):

```js
const WEB_APP_URL = "PEGAR_AQUI_LA_URL_DEL_WEB_APP_DE_APPS_SCRIPT";
```

por la URL que copiaste en el paso anterior. Después subí `index.html` a GitHub Pages (o
cualquier hosting estático), tal como está armado el repo `Github` del proyecto base.

## 4. Cómo funciona el sitio

### Parte pública (sin login)
- Mapa con todas las escuelas (verde) y estaciones (terracota), con filtro por categoría.
- Descripción del proyecto Linez.
- Click en un punto → **ficha** de solo lectura, con botones para **Imprimir/PDF**,
  **descargar Excel** y **descargar CSV** (igual que en la base).

### Parte de edición (con usuario y contraseña)
- **Login** con usuario/clave (hoja `Usuario`). El campo `Tipo_acceso_otorgado` decide si el
  usuario entra como **GENERAL** o **ADMIN**.
- **GENERAL**:
  - Pestaña "Cargar registro": alta de una escuela o estación (categoría, nombre, ubicación
    marcada en el mapa, foto representativa, observaciones) — mismo sistema de carga que la
    base pública.
  - Pestaña "Mapa": ve únicamente **sus propias cargas**, y puede editar los datos básicos de
    cada una (nombre, dirección, ubicación, foto, observaciones).
- **ADMIN**:
  - Ve y carga igual que GENERAL, pero en la pestaña "Mapa" ve **todos** los registros de
    todos los usuarios.
  - Desde la ficha de cualquier registro puede abrir el **"Registro avanzado"**: la ficha
    histórica completa (nombre original/actual, CUE/CUI, fecha de construcción, provincia →
    departamento → localidad con combos dependientes cargados desde `Referencias`,
    emplazamiento, tipo y estado del edificio, uso actual, fuentes, informante, y las 4 fotos
    /planos antiguos y actuales).
  - Pestaña "Listado (ADMIN)": tabla con todos los registros y exportación general a Excel/CSV.
  - Puede dar de baja (lógicamente) un registro desde su ficha.
- Cualquier persona puede pedir un usuario desde el login ("Solicitar acceso"); la solicitud
  queda en la hoja `Usuario` con la clave y el tipo de acceso vacíos, para que un administrador
  los complete a mano.

## 5. Notas

- Las fotos se guardan en la carpeta de Drive `1vUHY7z0X3XTJjWEeIQ_O7xILGg5BQOac`, con el mismo
  formato de URL (`https://lh3.googleusercontent.com/d/<id>`) que ya usan tus datos existentes.
- El texto de presentación del proyecto (en la parte pública) es un punto de partida — lo
  podés reescribir directamente en el `<section>` inicial de `index.html`.
- Si preferís que el listado avanzado no sea exclusivo de ADMIN, o que GENERAL también pueda
  editarlo, avisame y ajusto el chequeo de roles en `Codigo.gs`.
