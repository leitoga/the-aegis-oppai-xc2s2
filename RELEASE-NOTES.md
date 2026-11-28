# The Aegis’s Oppai · XC2S2 Edition — v0.1.23

For the port's v0.3.0.

- **A shader prefill stopped by the watchdog no longer fails the setup.** v0.3.0's first start runs a headless prefill
  that its own watchdog can stop during the black first screen. When that is the only failure, the other steps are
  done and the shader cache has its SPIR-V, the step is logged as a warning and the instance is finished.
- **Party voice subtitles** (Game tab): on/off, amount (all, balanced, few) and language (English by default, Japanese,
  Simplified or Traditional Chinese), written to `nxrt.ini [xc2]`. **Import pack…** copies community subtitle packs
  (`.json`, or a `.zip` with them) into `pkg/voice_subtitles`.
- **In-game hotkeys** listed in the Game tab: F3 / ZL+L3 navigation, F4 / ZL+R3 search, F5 subtitles, Shift+F5 amount,
  Ctrl+F5 log.
- Mod records start on 16-byte boundaries, like the archive's own; installed mods are prepared again at the next start.

---

**Español:** pensado para la v0.3.0 del port. Si la traducción de shaders se corta en el primer arranque pero la caché
quedó hecha, ya no cuenta como error. En la pestaña Juego hay subtítulos para las voces del grupo (prender, cantidad e
idioma, inglés por defecto), un botón para importar paquetes de subtítulos y la lista de atajos (F3, F4, F5).
