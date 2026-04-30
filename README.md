# Laravel WebSocket Server

Este proyecto es un servidor de WebSockets dedicado y centralizado, construido con Laravel, que actúa como un reemplazo autohospedado de Pusher. Permite la comunicación bidireccional en tiempo real entre servidores y clientes (Frontend/Mobile).

## 🚀 Tecnologías y Versiones

*   **Framework:** Laravel 8.54
*   **Lenguaje:** PHP ^7.3 | ^8.0
*   **WebSocket Engine:** [BeyondCode Laravel WebSockets 1.12](https://beyondco.de/docs/laravel-websockets)
*   **Protocolo:** Compatible con Pusher (Pusher Channels)
*   **Gestión de Activos:** Laravel Mix
*   **Base de Datos:** MySQL (para estadísticas y registros)

## 🛠️ Requisitos Previos

*   PHP 7.3 o superior.
*   Composer instalado.
*   Extensión `pcntl` de PHP (recomendado para entornos Linux).

## 📥 Instalación y Configuración

1.  **Clonar el repositorio y entrar al directorio:**
    ```bash
    git clone <url-del-repo>
    cd LARAVEL_WEBSOCKETS
    ```

2.  **Instalar dependencias:**
    ```bash
    composer install
    ```

3.  **Configurar el entorno:**
    Copia el archivo de ejemplo y genera la llave de la aplicación:
    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

4.  **Configurar las llaves de WebSocket en el `.env`:**
    Define tus propias credenciales para las aplicaciones:
    ```env
    PUSHER_APP_ID=my_app_id
    PUSHER_APP_KEY=my_app_key
    PUSHER_APP_SECRET=my_app_secret

    # Segunda App (Opcional)
    PUSHER_APP_ID2=pago_app_id
    PUSHER_APP_KEY2=pago_app_key
    PUSHER_APP_SECRET2=pago_app_secret
    ```

5.  **Ejecutar migraciones (para estadísticas):**
    ```bash
    php artisan migrate
    ```

## ⚡ Ejecución del Servidor

Para poner en marcha el servidor de WebSockets, ejecuta el siguiente comando:

```bash
php artisan websockets:serve
```

El servidor escuchará por defecto en el puerto `6001`.

---

## 🔌 Guía de Implementación (Clientes)

### 1. Desde otro proyecto Laravel (Emisor de eventos)

Configura el `.env` del proyecto cliente:

```env
BROADCAST_DRIVER=pusher
PUSHER_APP_ID=my_app_id
PUSHER_APP_KEY=my_app_key
PUSHER_APP_SECRET=my_app_secret
PUSHER_APP_CLUSTER=mt1

PUSHER_HOST=ip_de_este_servidor
PUSHER_PORT=6001
PUSHER_SCHEME=http
```

En `config/broadcasting.php` (cliente), asegúrate de que el host y puerto apunten a este servidor.

### 2. Desde React / Frontend (Receptor de eventos)

Instala las librerías:
```bash
npm install --save laravel-echo pusher-js
```

Configura la conexión:
```javascript
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

const echo = new Echo({
    broadcaster: 'pusher',
    key: 'my_app_key',
    wsHost: 'ip_de_este_servidor',
    wsPort: 6001,
    forceTLS: false,
    disableStats: true,
    enabledTransports: ['ws', 'wss'],
});

// Escuchar un canal
echo.channel('mi-canal')
    .listen('MiEvento', (e) => {
        console.log(e);
    });
```

---

## 📊 Panel de Control (Dashboard)

El servidor incluye un panel visual para monitorear conexiones y eventos en tiempo real.
*   **URL:** `http://tu-servidor/laravel-websockets`
*   **Funcionalidad:** Permite ver el tráfico en vivo y realizar pruebas de envío de mensajes.

## 📁 Estructura Multi-App

Este servidor está configurado para manejar múltiples aplicaciones de forma aislada:
1.  **App: realtime-apps** (Usa las llaves estándar).
2.  **App: pago** (Usa las llaves con sufijo `2`).

Esto permite que diferentes módulos o proyectos utilicen el mismo servidor sin interferencias.
