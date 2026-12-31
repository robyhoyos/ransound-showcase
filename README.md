# Ransound · Tu música, sin anuncios y sin internet

Reproductor para las canciones que ya tienes, con letra sincronizada. Funciona como PWA y como aplicación Android.

[Abrir Ransound](https://ransound.onrender.com) (requiere aprobación de la cuenta)

## Qué hace
- Busca y lee la música de una carpeta o del celular
- **Genera la letra con inteligencia artificial en el propio aparato** (español o inglés)
- Letra sincronizada, editable y compatible con `.lrc`, `.srt` y la incluida en el MP3
- Ecualizador de 5 bandas con ajustes predefinidos
- Favoritas, recientes, listas de reproducción y selección múltiple
- Gestos: tocar para pausar y deslizar para cambiar de canción
- Panel del administrador para aprobar personas y liberar celulares

## Arquitectura

```mermaid
flowchart LR
  subgraph Celular
    UI[Interfaz en JavaScript] --> DB[(IndexedDB<br/>audios y letras)]
    UI --> EQ[Web Audio<br/>ecualizador]
    UI --> W[Web Worker<br/>Whisper]
    AND[Android: Capacitor<br/>+ plugin en Java] --> UI
  end
  UI -- inicio de sesión --> F[Función de Supabase]
  F --> A[(Cuentas aprobadas)]
  F -- entrega la app --> UI
  R[Render<br/>pantalla de entrada] --> UI
```

## Decisiones técnicas
- **La música no sale del celular:** audios y letras se guardan en el dispositivo.
- **IA sin costo y privada:** Whisper corre en un Web Worker para no congelar la pantalla.
- **Acceso controlado desde el servidor:** la app solo se entrega a cuentas aprobadas y, salvo el administrador, en un único celular.
- **Sin framework:** menos piezas que mantener.
- **APK automático:** GitHub Actions compila la aplicación Android.

## Tecnologías
JavaScript · PWA · Service Worker · IndexedDB · Web Audio · Whisper · Capacitor · Java · Supabase · GitHub Actions · Render

El código fuente es privado; puedo mostrarlo en una entrevista.
