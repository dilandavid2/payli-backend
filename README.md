# Payli API

Backend NestJS que publica las tasas oficiales de referencia utilizadas por
Payli. Las tasas de la Superintendencia Financiera de Colombia y del Banco
Central de Venezuela no sustituyen las tasas finales empleadas por cada
negocio.

## Desarrollo

```powershell
npm ci
npm run start:dev
```

`start:dev` conserva `NODE_USE_SYSTEM_CA=1` para usar el almacén de certificados
de Windows al consultar el BCV.

Endpoints:

- `GET /health`: disponibilidad del proceso, sin consultar fuentes externas.
- `GET /tasas/actuales`: tasas oficiales, vigencias y estado de caché.

## Configuración

- `PORT`: puerto asignado por el entorno; usa `3000` localmente.
- `NODE_ENV`: use `production` en despliegues.
- `CORS_ORIGINS`: lista opcional de orígenes web separados por comas. En
  producción, CORS queda deshabilitado si la variable está vacía. La app Android
  nativa no requiere CORS.

## Verificación

```powershell
npm run format:check
npm run lint
npm test -- --runInBand
npm run test:e2e -- --runInBand
npm run build
```

Los comandos `format` y `lint:fix` aplican correcciones; las variantes usadas en
CI no modifican archivos.

## Railway

El archivo `railway.json` configura Railpack, el build reproducible, el comando
de producción, reinicios ante fallos y el health check en `/health`. Railway
asigna `PORT`; el servicio ya escucha en `0.0.0.0` y puede publicarse mediante un
dominio HTTPS administrado.

Después del primer despliegue:

1. Configure estas variables del servicio:
   - `NODE_ENV=production`
   - `NODE_USE_SYSTEM_CA=1`
   - `NODE_EXTRA_CA_CERTS=/app/certs/sectigo-public-server-auth-ca-dv-r36.pem`

   El archivo contiene los intermedios Sectigo DV R36 y OV R36. El BCV usa
   OV R36 y omite ese intermedio en su cadena TLS. Se conserva el nombre del
   archivo para mantener la configuración de Railway.
2. Genere un dominio público y verifique
   `https://<servicio>.up.railway.app/health`.
3. Consulte dos veces `/tasas/actuales`; la segunda respuesta debe indicar
   `desdeCache: true`.
4. Compile Flutter con:

```powershell
flutter build apk --release --dart-define=API_BASE_URL=https://<servicio>.up.railway.app
```

## Historial persistente

Configure `DATABASE_URL` con una base PostgreSQL. Al iniciar, el servicio crea
la tabla `historial_tasas` y guarda diariamente las referencias oficiales
USD/COP, USD/VES y EUR/VES.

El histórico completo de la TRM colombiana puede importarse una vez desde un
equipo con acceso a Datos Abiertos. Configure temporalmente el mismo
`IMPORT_HISTORY_TOKEN` en Railway y en la terminal local:

```powershell
$env:API_BASE_URL='https://<servicio>.up.railway.app'
$env:IMPORT_HISTORY_TOKEN='<token temporal>'
npm run historial:importar-trm
```

El importador descarga la fuente oficial localmente y envía lotes al backend
por HTTPS. Elimine `IMPORT_HISTORY_TOKEN` de Railway al terminar para
deshabilitar la ruta de importación.

La ruta usada por Flutter es:

```text
GET /tasas/historial?par=USD_COP&periodo=1M
```

Los pares admitidos son `USD_COP`, `USD_VES` y `EUR_VES`; los periodos son
`7D`, `1M`, `3M`, `1A` y `MAX`.
