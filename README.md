# Marcos online para PS4 Modding

La app PS4 Modding muestra los marcos de esta carpeta en Máscaras → **Marcos online**.

## Cómo subir un marco
1. PNG de **512×512 px** o menos, **con zonas transparentes** (por ahí se ve la carátula). Máximo ~3 MB (mejor menos de 300 KB).
2. Subilo a la carpeta `marcos/`. El nombre del archivo solo puede tener letras, números, `-` y `_` (sin espacios ni puntos), por ejemplo `mi-marco.png`.
3. **Listo**: la app detecta sola los PNG nuevos de la carpeta y usa el nombre del archivo como título.

Si querés un título lindo y tu nombre como autor, agregá además una entrada en `marcos.json`:
`{"id":"mi-marco","nombre":"Mi marco","autor":"tu nombre","archivo":"marcos/mi-marco.png"}`

Máximo 80 marcos. Solo marcos propios o libres de derechos.

## Avatares
Subí PNG cuadrados (440×440 recomendado) a la carpeta `avatares/`. Mismas reglas de nombre. La app los muestra en Perfil → **Avatares online**; son fijos (no se editan).
