# DPG apps para ESPRIT EDGE

## Descargar el DPG Lanzador

**[⬇ DPG.Lanzador_setup.exe](https://github.com/dpg-cam/dpg-apps/raw/main/descargas/DPG.Lanzador_setup.exe)**

1. Descárguelo y ábralo. No pide permisos de administrador.
2. Si Windows dice *«Windows protegió su PC»*, pulse **Más información → Ejecutar de todos modos**.
   Sale porque el instalador no lleva firma de un fabricante conocido.
3. Marque *«Avisar de actualizaciones al iniciar Windows»*.
4. En el lanzador pulse **LICENCIA** y mande a DPG el código de su equipo.
5. Con ESPRIT cerrado, instale las apps desde sus tarjetas.

El lanzador se actualiza solo, igual que las apps.

---

Catálogo de actualizaciones del lanzador:

- `catalogo.json` — apps publicadas, versión y huella SHA-256 de cada paquete.
- `catalogo.json.sig` — firma del catálogo. El lanzador no instala nada que no venga firmado por DPG.
- `paquetes/` — los paquetes de cada versión.

Las apps necesitan una licencia DPG por equipo para funcionar.
