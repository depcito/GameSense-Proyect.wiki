```mermaid
flowchart TB
    Nav(["<b>Navegador Web</b><br/>Cliente / Administrador"])

    subgraph Servidor["Servidor Web / Proyecto GameSense (Laravel 12)"]
        direction TB

        Rutas(["<b>Enrutador</b><br/>routes/web.php<br/>routes/admin.php<br/>routes/api.php"])
        MW["<b>Middleware</b><br/>auth · admin · SetLocale"]

        subgraph MVC["Capas Modelo-Vista-Controlador"]
            direction TB
            Ctrl["<b>Controlador</b><br/>app/Http/Controllers"]
            Modelo["<b>Modelo Eloquent</b><br/>app/Models"]
            Vista["<b>Vista Blade</b><br/>resources/views"]
        end
    end

    BD[("<b>Base de Datos</b><br/>MySQL")]
    GCS[("<b>Google Cloud Storage</b><br/>Imágenes")]

    Nav -->|"1. Envía petición HTTP"| Rutas
    Rutas -->|"2. Asigna ruta y llama al método"| MW
    MW -->|"2.1 Permite el acceso"| Ctrl
    Ctrl -->|"3. Solicita / actualiza datos"| Modelo
    Modelo <-->|"4. Lee / escribe"| BD
    Modelo -->|"5. Retorna objetos "| Ctrl
    Ctrl -->|"6. Inyecta datos a la plantilla"| Vista
    Vista -->|"7. Compila y devuelve HTML"| Nav
    Ctrl -.->|"Guarda / consulta imágenes<br/>(interfaz ImageStorage)"| GCS

    classDef cliente fill:#1e293b,stroke:#94a3b8,color:#f8fafc
    classDef capa fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc
    classDef infra fill:#14532d,stroke:#4ade80,color:#f8fafc
    classDef seg fill:#78350f,stroke:#fbbf24,color:#f8fafc

    class Nav cliente
    class Rutas,Ctrl,Modelo,Vista capa
    class BD,GCS infra
    class MW seg
```