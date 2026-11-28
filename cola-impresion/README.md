# Proyecto 4 — Cola de impresión

**Estructura:** Colas (FIFO) · Sube documentos a una cola y los imprime en orden de llegada.

| Archivo / carpeta | Contenido |
|---|---|
| `DOCUMENTACION.pdf` | Documentación de las 5 fases |
| `CODIGO.md` | Explicación del código por funcionalidad (también en el botón **Ver código** de la web) |
| `enunciado.pdf` | Enunciado original del proyecto |
| [`../utilidades/evidencias/cola-impresion/`](../utilidades/evidencias/cola-impresion/) | Diagrama UML y capturas de las pruebas |
| `backend/` | API en FastAPI (Python) |
| `frontend/` | Cliente en React + Vite |
| `version-web/` | Versión estática de demostración (la que se publica en GitHub Pages) |

## Cómo ejecutar

**Web:** abra `version-web/index.html` en el navegador o entre a [la página publicada](https://mariozaldivar.github.io/Ordinario-estructuras-de-datos/cola-impresion/version-web/index.html).

**Versión completa** (requiere [uv](https://docs.astral.sh/uv/) y Node.js):

```shell
# Terminal 1
cd backend && uv sync
uv run uvicorn --app-dir src backend.main:app --port 8000

# Terminal 2
cd frontend && npm install && npm run dev
```

Abra `http://localhost:5173`. Para usar otra dirección de la API, copie `frontend/.env.example` como `.env` y cambie `VITE_API_URL`.
