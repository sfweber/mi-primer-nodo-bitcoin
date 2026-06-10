# Bitcoin & Blockchain — Guías

Guías y artículos sobre **Bitcoin, nodos y blockchain**, por Federico Weber. Material educativo, libre y reutilizable.

📖 **Sitio en vivo:** https://sfweber.github.io/bitcoin-blockchain/

## Contenido

- **Bitcoin**
  - [Mi primer nodo de Bitcoin (pruned)](docs/bitcoin/mi-primer-nodo.md) — instalar un nodo pruned en Windows desde cero.

---

- **Autor:** Federico Weber
- Varias guías se **publicaron originalmente** (sin firma) en [Club de Nodos — SEED Latam](https://seednodes.gitbook.io/club-de-nodos/).
- **Licencia:** [CC-BY-4.0](LICENSE) — podés reusarlo citando la fuente.

## Desarrollo local

```bash
pip install -r requirements.txt
mkdocs serve          # previsualizar en http://127.0.0.1:8000
mkdocs build --strict # validar (lo mismo que corre el CI)
```

Para agregar un artículo nuevo: poné el `.md` bajo `docs/<tema>/`, sumá su entrada en `nav:` (en `mkdocs.yml`) y un link en `docs/index.md`. El push dispara el deploy a GitHub Pages.
