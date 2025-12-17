# Proyecto BigData - ETL con Pentaho Data Integration

## Descripción del Proyecto

Este proyecto implementa un proceso ETL (Extract, Transform, Load) automatizado usando Pentaho Data Integration (PDI) que:

1. **Extrae** datos de una base de datos PostgreSQL (esquema `dsa.estud_pry`)
2. **Transforma** los datos aplicando filtros de fecha configurables
3. **Carga** los resultados en un archivo Excel (XLS)
4. **Transfiere** el archivo generado a un servidor FTP remoto

## Estructura del Proyecto

```
bigdata prueba tecnica/
├── fuentes/              # Archivos fuente de datos
│   └── estud_pry.xlsx   # Datos originales de estudiantes
├── jobs/                 # Jobs de Pentaho (.kjb)
│   └── subir por ftp.kjb
├── transformaciones/     # Transformaciones de Pentaho (.ktr)
│   └── guardar xls.ktr
├── sql/                  # Scripts SQL de consulta
│   ├── sql.txt          # Consulta básica con filtros de fecha
│   └── sql v2.txt       # Consulta avanzada con múltiples modos
├── temp/                 # Directorio temporal para archivos generados
└── README.md            # Este archivo
```

## Componentes del Sistema

### 1. Transformación: `guardar xls.ktr`

**Propósito:** Extrae datos de PostgreSQL y los guarda en formato Excel.

**Pasos:**

- **Table Input:** Ejecuta una consulta SQL parametrizada contra la base de datos
- **Microsoft Excel Output:** Genera archivo `datos.xls` en el directorio `temp/`

**Configuración de Base de Datos:**

- **Conexión:** `bigdata_pj3`
- **Servidor:** localhost
- **Puerto:** 5432
- **Base de datos:** bigdata_pj3
- **Usuario:** postgres
- **Esquema:** dsa
- **Tabla:** estud_pry

**Campos Extraídos:**

- `id_proyecto` (Integer)
- `cod_est` (Integer)
- `apellidos` (String)
- `nombre` (String)
- `fecha_grado` (Date)

### 2. Job Principal: `subir por ftp.kjb`

**Propósito:** Orquesta el proceso completo de ETL y transferencia FTP.

**Flujo de Trabajo:**

1. **Start:** Punto de inicio del job
2. **Transformation:** Ejecuta `guardar xls.ktr`
3. **Put a file with FTP:** Sube archivos del directorio `temp/` a FTP
4. **Success:** Marca finalización exitosa

**Configuración FTP:**

- **Servidor:** ftpupload.net
- **Puerto:** 21
- **Usuario:** if0_40692002
- **Directorio remoto:** /htdocs/
- **Directorio local:** D:\bigdata prueba tecnica\temp

### 3. Consultas SQL

#### Consulta Básica (`sql.txt`)

Permite filtrar datos por:

- **FECHA_EXACTA:** Búsqueda por fecha específica
- **LABORAL_ANTERIOR:** Último día laboral anterior (excluye fines de semana)
- **DIA_ANTERIOR:** Día anterior sin restricciones

#### Consulta Avanzada (`sql v2.txt`)

Modos de búsqueda adicionales:

**Semanas:**

- `SEMANA_ACTUAL` - Semana en curso (Lunes-Domingo)
- `SEMANA_ANTERIOR` - Semana pasada
- `N_SEMANAS_ATRAS` - N semanas atrás específicas
- `ULTIMAS_N_SEMANAS` - Últimas N semanas incluyendo actual

**Meses:**

- `MES_ACTUAL`, `MES_ANTERIOR`
- `N_MESES_ATRAS`, `ULTIMOS_N_MESES`

**Trimestres:**

- `TRIMESTRE_ACTUAL`, `N_TRIMESTRES_ATRAS`

**Años:**

- `ANIO_ACTUAL`, `ANIO_ANTERIOR`, `ANIO_ESPECIFICO`
- `N_ANIOS_ATRAS`, `ULTIMOS_N_ANIOS`

**Días:**

- `HOY`, `AYER`
- `ULTIMOS_N_DIAS`, `ULTIMOS_N_DIAS_LABORALES`

**Rangos:**

- `RANGO_FECHAS` - Entre dos fechas
- `YTD` (Year To Date), `MTD` (Month To Date), `QTD` (Quarter To Date)

## Requisitos Previos

### Software Necesario

1. **Pentaho Data Integration (PDI) / Kettle**

   - Versión recomendada: 9.x o superior
   - Descarga: https://sourceforge.net/projects/pentaho/

2. **Java JDK**

   - Versión: 8 u 11 (compatible con Pentaho)
   - Descarga: https://www.oracle.com/java/technologies/downloads/

3. **PostgreSQL**

   - Versión: 10 o superior
   - Driver JDBC incluido en Pentaho

4. **Acceso a Internet**
   - Para conexión FTP

### Variables de Entorno

Asegúrate de configurar:

**Windows:**

```cmd
JAVA_HOME=C:\Program Files\Java\jdk-11
PENTAHO_HOME=C:\pentaho\data-integration
```

**Linux:**

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PENTAHO_HOME=/opt/pentaho/data-integration
```

## Ejecución del Job por Línea de Comandos

### Windows

#### Ejecución Manual

```cmd
cd "D:\bigdata prueba tecnica"

"C:\pentaho\data-integration\Kitchen.bat" ^
  /file:"D:\bigdata prueba tecnica\jobs\subir por ftp .kjb" ^
  /level:Basic ^
  /logfile:"D:\bigdata prueba tecnica\logs\job_execution.log"
```

**Parámetros disponibles:**

- `/file` - Ruta completa al archivo .kjb
- `/level` - Nivel de log (Nothing, Error, Minimal, Basic, Detailed, Debug, Rowlevel)
- `/logfile` - Archivo donde guardar el log de ejecución
- `/param:NOMBRE=valor` - Para pasar parámetros personalizados

#### Automatización con Programador de Tareas (Task Scheduler)

**Método 1: Interfaz Gráfica**

1. Abrir **Programador de tareas** (Presionar Win+R, escribir `taskschd.msc`)

2. Clic derecho en "Biblioteca del Programador de tareas" → **Crear tarea básica...**

3. **Nombre:** `Pentaho_ETL_Diario`
   **Descripción:** `Ejecución diaria del job de ETL a las 6:00 AM`

4. **Desencadenador:** Diariamente → Hora: **06:00:00** → Repetir cada: **1 días**

5. **Acción:** Iniciar un programa

   - **Programa:** `C:\pentaho\data-integration\Kitchen.bat`
   - **Argumentos:**
     ```
     /file:"D:\bigdata prueba tecnica\jobs\subir por ftp .kjb" /level:Basic /logfile:"D:\bigdata prueba tecnica\logs\job_%date:~-4,4%%date:~-7,2%%date:~-10,2%.log"
     ```
   - **Iniciar en:** `D:\bigdata prueba tecnica`

6. Marcar **"Ejecutar con los privilegios más altos"** (si es necesario)

7. En la pestaña **Condiciones**, desmarcar "Iniciar solo si el equipo está conectado a la alimentación de CA" (para laptops)

**Método 2: PowerShell**

Crear script `crear_tarea_programada.ps1`:

```powershell
# Configuración de la tarea
$TaskName = "Pentaho_ETL_Diario"
$TaskDescription = "Ejecución diaria del job de ETL a las 6:00 AM"
$KitchenPath = "C:\pentaho\data-integration\Kitchen.bat"
$JobPath = "D:\bigdata prueba tecnica\jobs\subir por ftp .kjb"
$WorkingDir = "D:\bigdata prueba tecnica"
$LogPath = "D:\bigdata prueba tecnica\logs\job_$(Get-Date -Format 'yyyyMMdd').log"

# Argumentos
$Arguments = "/file:`"$JobPath`" /level:Basic /logfile:`"$LogPath`""

# Crear acción
$Action = New-ScheduledTaskAction -Execute $KitchenPath `
    -Argument $Arguments `
    -WorkingDirectory $WorkingDir

# Crear trigger (diario a las 6:00 AM)
$Trigger = New-ScheduledTaskTrigger -Daily -At 6:00AM

# Configuración principal
$Principal = New-ScheduledTaskPrincipal -UserId "$env:USERDOMAIN\$env:USERNAME" `
    -LogonType ServiceAccount -RunLevel Highest

# Configuración adicional
$Settings = New-ScheduledTaskSettingsSet `
    -AllowStartIfOnBatteries `
    -DontStopIfGoingOnBatteries `
    -StartWhenAvailable `
    -RunOnlyIfNetworkAvailable

# Registrar la tarea
Register-ScheduledTask -TaskName $TaskName `
    -Description $TaskDescription `
    -Action $Action `
    -Trigger $Trigger `
    -Principal $Principal `
    -Settings $Settings

Write-Host "Tarea programada '$TaskName' creada exitosamente" -ForegroundColor Green
```

Ejecutar como Administrador:

```powershell
powershell -ExecutionPolicy Bypass -File "crear_tarea_programada.ps1"
```

**Método 3: Línea de Comandos (schtasks)**

```cmd
schtasks /create /tn "Pentaho_ETL_Diario" ^
  /tr "\"C:\pentaho\data-integration\Kitchen.bat\" /file:\"D:\bigdata prueba tecnica\jobs\subir por ftp .kjb\" /level:Basic" ^
  /sc daily /st 06:00 /ru SYSTEM /rl HIGHEST
```

**Verificar tareas programadas:**

```cmd
schtasks /query /tn "Pentaho_ETL_Diario" /v /fo LIST
```

**Eliminar tarea:**

```cmd
schtasks /delete /tn "Pentaho_ETL_Diario" /f
```

### Linux

#### Ejecución Manual

```bash
cd "/home/usuario/bigdata_prueba_tecnica"

/opt/pentaho/data-integration/kitchen.sh \
  -file="/home/usuario/bigdata_prueba_tecnica/jobs/subir por ftp .kjb" \
  -level=Basic \
  -logfile="/home/usuario/bigdata_prueba_tecnica/logs/job_execution.log"
```

#### Automatización con Cron

**Método 1: Editar crontab directamente**

```bash
# Editar crontab del usuario actual
crontab -e
```

Agregar la siguiente línea:

```bash
# Ejecutar job de Pentaho todos los días a las 6:00 AM
0 6 * * * /opt/pentaho/data-integration/kitchen.sh -file="/home/usuario/bigdata_prueba_tecnica/jobs/subir por ftp .kjb" -level=Basic -logfile="/home/usuario/bigdata_prueba_tecnica/logs/job_$(date +\%Y\%m\%d).log" 2>&1
```

**Formato de cron:**

```
┌───────────── minuto (0 - 59)
│ ┌───────────── hora (0 - 23)
│ │ ┌───────────── día del mes (1 - 31)
│ │ │ ┌───────────── mes (1 - 12)
│ │ │ │ ┌───────────── día de la semana (0 - 6) (Domingo=0)
│ │ │ │ │
│ │ │ │ │
* * * * * comando a ejecutar
```

**Ejemplos adicionales:**

```bash
# Ejecutar de lunes a viernes a las 6:00 AM
0 6 * * 1-5 /ruta/kitchen.sh -file="/ruta/job.kjb"

# Ejecutar cada hora
0 * * * * /ruta/kitchen.sh -file="/ruta/job.kjb"

# Ejecutar cada 30 minutos
*/30 * * * * /ruta/kitchen.sh -file="/ruta/job.kjb"

# Ejecutar el primer día de cada mes a las 6:00 AM
0 6 1 * * /ruta/kitchen.sh -file="/ruta/job.kjb"
```

**Método 2: Crear script shell dedicado**

Crear archivo `ejecutar_pentaho_etl.sh`:

```bash
#!/bin/bash

# Configuración
PENTAHO_HOME="/opt/pentaho/data-integration"
PROJECT_DIR="/home/usuario/bigdata_prueba_tecnica"
JOB_FILE="$PROJECT_DIR/jobs/subir por ftp .kjb"
LOG_DIR="$PROJECT_DIR/logs"
LOG_FILE="$LOG_DIR/job_$(date +%Y%m%d_%H%M%S).log"

# Crear directorio de logs si no existe
mkdir -p "$LOG_DIR"

# Variables de entorno
export JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
export PATH="$JAVA_HOME/bin:$PATH"

# Logging
echo "=======================================" >> "$LOG_FILE"
echo "Inicio de ejecución: $(date)" >> "$LOG_FILE"
echo "=======================================" >> "$LOG_FILE"

# Ejecutar job
cd "$PROJECT_DIR"
"$PENTAHO_HOME/kitchen.sh" \
  -file="$JOB_FILE" \
  -level=Basic \
  -logfile="$LOG_FILE" 2>&1

# Capturar código de salida
EXIT_CODE=$?

# Logging de resultado
echo "=======================================" >> "$LOG_FILE"
echo "Fin de ejecución: $(date)" >> "$LOG_FILE"
echo "Código de salida: $EXIT_CODE" >> "$LOG_FILE"
echo "=======================================" >> "$LOG_FILE"

# Limpieza de logs antiguos (opcional - mantener últimos 30 días)
find "$LOG_DIR" -name "job_*.log" -type f -mtime +30 -delete

exit $EXIT_CODE
```

Dar permisos de ejecución:

```bash
chmod +x ejecutar_pentaho_etl.sh
```

Agregar a crontab:

```bash
crontab -e

# Agregar línea:
0 6 * * * /home/usuario/bigdata_prueba_tecnica/ejecutar_pentaho_etl.sh
```

**Método 3: Systemd Timer (alternativa moderna a cron)**

Crear archivo de servicio `/etc/systemd/system/pentaho-etl.service`:

```ini
[Unit]
Description=Pentaho ETL Job Service
After=network.target postgresql.service

[Service]
Type=oneshot
User=usuario
Group=usuario
WorkingDirectory=/home/usuario/bigdata_prueba_tecnica
Environment="JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64"
ExecStart=/opt/pentaho/data-integration/kitchen.sh -file="/home/usuario/bigdata_prueba_tecnica/jobs/subir por ftp .kjb" -level=Basic -logfile="/home/usuario/bigdata_prueba_tecnica/logs/job_%Y%m%d.log"
StandardOutput=journal
StandardError=journal
```

Crear archivo de timer `/etc/systemd/system/pentaho-etl.timer`:

```ini
[Unit]
Description=Ejecutar Pentaho ETL Job diariamente
Requires=pentaho-etl.service

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

Activar y habilitar el timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable pentaho-etl.timer
sudo systemctl start pentaho-etl.timer

# Verificar estado
sudo systemctl status pentaho-etl.timer
sudo systemctl list-timers pentaho-etl.timer
```

**Verificar trabajos cron configurados:**

```bash
# Ver crontab del usuario actual
crontab -l

# Ver logs de cron
sudo tail -f /var/log/syslog | grep CRON  # Debian/Ubuntu
sudo tail -f /var/log/cron                # RHEL/CentOS

# Verificar sintaxis de cron
crontab -l | crontab -
```

## Monitoreo y Troubleshooting

### Logs

Los logs se generan en:

- **Windows:** `D:\bigdata prueba tecnica\logs\`
- **Linux:** `/home/usuario/bigdata_prueba_tecnica/logs/`

### Verificar Ejecución

**Windows:**

```cmd
# Ver historial de tareas
Get-ScheduledTask -TaskName "Pentaho_ETL_Diario" | Get-ScheduledTaskInfo

# Ver logs de la tarea
Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" |
  Where-Object {$_.Message -like "*Pentaho_ETL_Diario*"} |
  Select-Object TimeCreated, Message -First 10
```

**Linux:**

```bash
# Ver ejecuciones recientes del cron
grep "pentaho\|kitchen" /var/log/syslog | tail -20

# Verificar última ejecución con systemd
sudo journalctl -u pentaho-etl.service -n 50
```

### Problemas Comunes

1. **Error de conexión a PostgreSQL:**

   - Verificar que el servicio PostgreSQL esté activo
   - Revisar credenciales en `guardar xls.ktr`
   - Verificar firewall y pg_hba.conf

2. **Error de permisos en directorio temp:**

   ```bash
   # Linux
   chmod 755 /home/usuario/bigdata_prueba_tecnica/temp

   # Windows
   icacls "D:\bigdata prueba tecnica\temp" /grant Users:(OI)(CI)F
   ```

3. **Error de conexión FTP:**

   - Verificar conectividad: `ping ftpupload.net`
   - Probar conexión FTP manual
   - Revisar firewall

4. **Java no encontrado:**

   ```bash
   # Linux
   which java
   echo $JAVA_HOME

   # Windows
   where java
   echo %JAVA_HOME%
   ```

5. **Pentaho no ejecuta:**
   - Verificar permisos de ejecución en scripts .sh (Linux)
   - Revisar variables de entorno
   - Comprobar versión de Java compatible

## Mantenimiento

### Limpieza de Logs

**Windows (PowerShell):**

```powershell
# Eliminar logs mayores a 30 días
Get-ChildItem "D:\bigdata prueba tecnica\logs\*.log" |
  Where-Object {$_.LastWriteTime -lt (Get-Date).AddDays(-30)} |
  Remove-Item
```

**Linux:**

```bash
# Eliminar logs mayores a 30 días
find /home/usuario/bigdata_prueba_tecnica/logs -name "*.log" -mtime +30 -delete
```

### Backup

Incluir en backup:

- `/jobs/` - Definiciones de jobs
- `/transformaciones/` - Definiciones de transformaciones
- `/sql/` - Scripts SQL
- `/fuentes/` - Datos fuente (opcional)
- `README.md` - Documentación

NO incluir en backup:

- `/temp/` - Archivos temporales
- `/logs/` - Logs (o mantener solo últimos 30 días)

## Seguridad

⚠️ **IMPORTANTE:** Este proyecto contiene credenciales encriptadas en los archivos .kjb y .ktr.

**Recomendaciones:**

1. Cambiar contraseñas después de clonar el proyecto
2. Usar variables de entorno para credenciales sensibles
3. Configurar repositorio Pentaho para gestión centralizada
4. Implementar VPN o conexión segura para FTP
5. Restringir permisos de archivos:
   ```bash
   chmod 600 transformaciones/*.ktr jobs/*.kjb
   ```

Cualquier constribucion es bienvenida
