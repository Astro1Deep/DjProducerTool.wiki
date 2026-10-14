# 🎛️ DJProducerTools – Wiki Oficial

Bienvenido a la documentación y wiki técnica oficial de **DJProducerTools (DJPT)**.

---

## 📚 Documentación Técnica Completa

- 📘 **[Manual Extendido en Español (Manual-Extendido-ES)](Manual-Extendido-ES)**: Guía detallada de cada una de las opciones del menú, flujos automatizados (A1–A28), laboratorio Deep/ML, submenús de duplicados (D), visuales/DMX (V) y opciones de integración.
- 📗 **[Extended Manual in English (Extended-Manual-EN)](Extended-Manual-EN)**: Full English reference manual covering all menu entries, automated chains, local Machine Learning workflows, and integration diagnostics.

---

## 🎧 Novedad: Motor Acústico Resiliente ShazamIO (Opción 9)

El sistema integra un motor de huella acústica con ShazamIO desacoplado y blindado contra fallos de red o archivos corruptos, diseñado para operar sobre tres sistemas:
1. **Akai MPC Sample** (`/Volumes/MPCSMPL`): Identificación acústica de vinilos y samples huérfanos.
2. **Serato DJ Pro** (`/Volumes/SanDisk SSD/00_SERATO_MUSICA`): Resolución de pistas sin ID3, directos y archivos `Track 01`.
3. **Producción & Ableton** (`/Volumes/samsung PSSDT7`): Trazabilidad de stems y sample clearance.

### Arquitectura de Resiliencia en 5 Capas
- **Capa 1 (Filtro Heurístico)**: Ignora one-shots percusivos diminutos (<150 KB o <3.2s).
- **Capa 2 (Caché SQLite)**: `~/.DJProducerTools/shazam_cache.db` con hash instantáneo. Respuestas en 0.001 ms ante consultas repetidas.
- **Capa 3 (Control Asíncrono)**: `asyncio.Semaphore(3)` y timeout estricto de 8.0s por pista.
- **Capa 4 (Sanitizador FFmpeg)**: Extrae un fragmento limpio PCM 16-bit 44.1 kHz si el contenedor está roto.
- **Capa 5 (Fallback Offline)**: Extrae artista, título limpio y mix/versión de la ruta local sin lanzar errores no controlados.

---

## 🚀 Instalación Rápida

```bash
curl -fsSL https://raw.githubusercontent.com/Astro1Deep/DjProducerTool/main/install_djpt.sh -o install_djpt.sh
chmod +x install_djpt.sh
./install_djpt.sh
```

O clonando el repositorio directamente:
```bash
git clone https://github.com/Astro1Deep/DjProducerTool.git
cd DjProducerTool
chmod +x scripts/*.sh

# Lanzador en Español
./scripts/DJProducerTools_MultiScript_ES.sh

# Lanzador en Inglés
./scripts/DJProducerTools_MultiScript_EN.sh
```

---

## 🛡️ Seguridad y Buenas Prácticas

- **Modo Seguro Activo**: `SAFE_MODE=1` y `DJ_SAFE_LOCK=1` están habilitados por defecto. Ningún archivo se mueve o elimina sin confirmación explícita.
- **Cuarentena Reversible**: Los duplicados confirmados se mueven a `_DJProducerTools/quarantine/`, permitiendo restaurar cualquier archivo en cualquier momento.
- **Pruebas en Seco**: Usa `--dry-run` para simular operaciones pesadas antes de ejecutarlas.
