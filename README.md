# Secuenciador de Ritmos de Guitarra

Secuenciador web en un único archivo HTML (`index.html`) con síntesis en **Web Audio API** para practicar rasgueos, métrica y control de púa sin dependencias externas ni backend.

## Características

- **Métrica flexible:** compases binarios (`2/4`, `3/4`, `4/4`, `5/4`) y ternarios (`3/8`, `6/8`, `9/8`, `12/8`), con subdivisión en corcheas (`1/8`) o semicorcheas (`1/16`).
- **Acordes con formas E y A:** selección de raíz (`C`–`B`) y tipo (`Mayor` / `Menor`) calculados sobre afinación estándar de guitarra.
- **Intensidades por paso:** alterna entre apagado, rasgueo suave y acento haciendo clic en el círculo de cada paso.
- **Dirección de púa editable:** cálculo automático (`П` / `V`) según el grupo métrico, con posibilidad de sobrescribir manualmente cada paso (`auto → П → V`).
- **Síntesis orgánica en Web Audio API:** transitorio de ataque/ruido de púa, osciladores con ligera desafinación, filtro *lowpass* dinámico y compresor en el bus de salida.
- **Sincronización estable:** programación de audio por *lookahead* sobre `AudioContext.currentTime` y resaltado visual con `requestAnimationFrame` (sin `scrollIntoView` automático).

## Uso

1. Abre `index.html` en un navegador moderno (o visita la URL publicada en GitHub Pages).
2. Configura compás, subdivisión, BPM y acorde.
3. Haz clic en los pasos para armar el patrón y en `П`/`V` si quieres forzar una dirección concreta.
4. Pulsa **▶ PLAY** para desbloquear el audio y comenzar.

## Despliegue en GitHub Pages

1. Sube `index.html` a la raíz del repositorio.
2. Entra en **Settings → Pages**.
3. En **Build and deployment → Source**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`.

## Autoría

Creado por **Pablo Tascón Velasco**.
