# DJProducerTools – Wiki

Bienvenido. Aquí tienes acceso directo a la guía completa y recursos útiles:

- 📘 [Manual Extendido (ES)](Manual-Extendido-ES.md)
- 📗 [Extended Manual (EN)](Extended-Manual-EN.md)
- 📄 README en GitHub: [ES](https://github.com/Astro1Deep/DjProducerTool/blob/main/README_ES.md) · [EN](https://github.com/Astro1Deep/DjProducerTool/blob/main/README.md)
- 💾 Descarga scripts: [`DJProducerTools_MultiScript_ES.sh`](https://raw.githubusercontent.com/Astro1Deep/DjProducerTool/main/scripts/DJProducerTools_MultiScript_ES.sh) · [`DJProducerTools_MultiScript_EN.sh`](https://raw.githubusercontent.com/Astro1Deep/DjProducerTool/main/scripts/DJProducerTools_MultiScript_EN.sh)

## Instalación rápida (terminal)
```bash
cat <<'EOS' > install_djpt.sh
#!/usr/bin/env bash
set -e
for f in DJProducerTools_MultiScript_ES.sh DJProducerTools_MultiScript_EN.sh; do
  url="https://raw.githubusercontent.com/Astro1Deep/DjProducerTool/main/$f"
  curl -fsSL "$url" -o "$f"
  chmod +x "$f"
done
echo "Listo. Ejecuta ./DJProducerTools_MultiScript_ES.sh o ./DJProducerTools_MultiScript_EN.sh"
EOS
chmod +x install_djpt.sh
./install_djpt.sh
```

## Notas rápidas de uso/seguridad
- Estado y planes en `_DJProducerTools/{reports,plans,logs,config,quarantine,venv}` bajo tu BASE_PATH (usa `HOME_OVERRIDE=/ruta` para aislar).
- Seguridad por defecto: `SAFE_MODE=1`, `DJ_SAFE_LOCK=1`, `DRYRUN_FORCE=0`; el menú ofrece restaurarlos si están en 0.
- TF/ONNX/TFLite y DMX/OSC son opcionales; prueba en dry-run antes de mover/enviar.
- Consolida y deduplica con planes TSV: revisa `plans/dupes_plan.tsv` y `plans/consolidation_plan.tsv` antes de aplicar (opción 11).
- Para copias grandes usa D10 (batches rsync con chequeo de espacio y logs); ajusta tamaño de lote según tu espacio libre.
- Pruebas rápidas: `bash scripts/VERIFY_AND_TEST.sh --fast` (sintaxis/estructura).
