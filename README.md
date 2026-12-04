# Marcos online para PS4 Modding

Esta carpeta es la plantilla del repositorio público **ps4-modding-marcos** (rama `main`).
La app descarga `marcos.json` desde `https://raw.githubusercontent.com/Alhambrabm/ps4-modding-marcos/main/`.

## Cómo subir un marco
1. PNG de **512×512 px** o menos, **con zonas transparentes** (por ahí se ve la carátula). Máximo ~300 KB.
2. Ponelo en `marcos/` con un nombre en minúsculas, sin espacios (`mi-marco.png`).
3. Agregá una entrada en `marcos.json`:
   `{"id":"mi-marco","nombre":"Mi marco","autor":"tu nombre","archivo":"marcos/mi-marco.png"}`
4. Abrí un Pull Request. Cuando se aprueba, aparece en la app.

Máximo 80 marcos en el catálogo. Sólo marcos propios o libres de derechos.
