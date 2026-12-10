# DroidCraft

Agenda de tareas de clase para Android. Permite apuntar los trabajos y entregas de cada asignatura,
marcarlos como hechos y recibir un aviso con la fecha de entrega.

Uno de los proyectos que he realizado durante el Grado Superior de Desarrollo de Aplicaciones Multiplataforma (DAM)
en SAFA Reyes, Sevilla. Proyecto realizado en grupo por **Francisco Javier Rodríguez Bravo**, Borja y Jesús.

## Funcionalidades

- **Tareas**: lista de tareas con su asignatura y fecha de entrega, barra de progreso con las tareas hechas,
  marcar como hecha y borrar con confirmación.
- **Nueva tarea**: título, asignatura, fecha elegida en un calendario y recordatorio opcional.
- **Asignaturas**: PMDM, Acceso a datos, Interfaces y Procesos y servicios, cada una con su icono y su color.
- **Ajustes**: activar o desactivar los avisos (pide el permiso de notificaciones), ordenar por fecha o por asignatura
  y borrar todas las tareas.
- Los datos se guardan en el propio móvil, así que no se pierden al cerrar la app.

## Tecnologías

- Kotlin · Android SDK (minSdk 24, targetSdk 34)
- Vistas XML con Material Components
- Fragments con navegación inferior (`BottomNavigationView`)
- `RecyclerView` con adaptadores propios
- `SharedPreferences` con JSON para guardar tareas y ajustes
- Notificaciones locales
- Gradle 8.7 con Kotlin DSL

## Estructura

```
app/src/main/java/com/droidcraft/app/
├── MainActivity.kt        Actividad principal y navegación
├── ui/                    Fragments: Tareas, Nueva tarea, Asignaturas y Ajustes
├── adapter/               Adaptadores de los RecyclerView
├── data/Repositorio.kt    Guardado y lectura de tareas y ajustes
├── model/                 Tarea, Asignatura y Ajustes
└── util/Utilidades.kt     Formato de fechas, permisos y avisos
```

## Cómo ejecutarlo

1. Clonar el repositorio y abrir la carpeta en Android Studio.
2. Esperar a que Gradle sincronice el proyecto.
3. Ejecutar la configuración `app` en un emulador o en un móvil con Android 7.0 o superior.

Desde la terminal también se puede generar el APK con `./gradlew assembleDebug` (`gradlew.bat assembleDebug` en Windows).
