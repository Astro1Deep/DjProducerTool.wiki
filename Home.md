# DJProducerTools – Wiki

Bienvenido. Manual completo en ambos idiomas:

- [Manual Extendido (ES)](Manual-Extendido-ES.md)
- [Extended Manual (EN)](Extended-Manual-EN.md)

Instalación rápida (terminal):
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

Notas rápidas:
- Estado y planes en `_DJProducerTools/{reports,plans,logs,config,quarantine,venv}` bajo tu BASE_PATH.
- Seguridad por defecto: `SAFE_MODE=1`, `DJ_SAFE_LOCK=1`, `DRYRUN_FORCE=0`.
- TF/ONNX/TFLite y DMX/OSC son opcionales; siempre dry-run/confirmaciones antes de mover/enviar.
