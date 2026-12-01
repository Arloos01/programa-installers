# 📦 Programa Installers — Repositorio de Distribución y Actualizaciones

Repositorio remoto de alojamiento, manifiesto de versiones y distribución de binarios e instaladores por red para la suite portable **Store NEPS** (`Programa.exe`).

---

## 🎯 Propósito del Repositorio

Este proyecto desacopla los instaladores pesados del código fuente principal de la aplicación, permitiendo que el cliente (`NetworkInstaller.cs` y `AppUpdateManager.cs`) opere de forma ligera y descargue recursos únicamente cuando el técnico los solicita:

* **Control de Versiones (`version.json`):** Manifiesto consultado al iniciar la aplicación para verificar si existe una compilación más reciente de `Programa.exe`, mostrar notificaciones en pantalla y descargar la actualización automáticamente.
* **Alojamiento de Instaladores (GitHub Releases):** Distribución directa de paquetes de software corporativo, utilidades de soporte y suites de Office (2016 / 365) mediante enlaces de descarga directa.
* **Configuración Remota (`config/keys.json`):** Parámetros y claves de referencia consumidos dinámicamente por el lanzador portable.

---

## 📁 Estructura del Repositorio

```text
programa-installers/
├── README.md                   # Documentación del repositorio de distribución
├── version.json                # Manifiesto de versión actual, changelog y URL del binario
└── config/
    └── keys.json               # Configuración y claves de referencia remota
```

🔄 Flujo de Publicación de Nuevas Versiones
Para publicar una actualización de Store NEPS o añadir un nuevo instalador:

Subir Binarios: Crea un nuevo Release en la pestaña Releases de este repositorio y adjunta el ejecutable compilado (Programa.exe) o los paquetes comprimidos correspondientes.

Actualizar Manifiesto: Edita version.json con el nuevo número de versión, notas de cambios y la URL directa del asset publicado en el Release.

Despliegue Automático: Al abrirse en cualquier equipo, el cliente portable detectará el cambio en version.json y ofrecerá la descarga e instalación automática.
