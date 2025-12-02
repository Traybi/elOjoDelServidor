
# 1. Introducción

Voy a relizar este ejercicio únicamente siguiendo los pasos pero sin verificaciones ya que no cuento con el material necesario para la completa realización del ejercicio.  Por que para ello necesitamos..

# 2. Requisitos Previos

Una Raspberry Pi con Raspberry Pi OS instalado.
Acceso a Internet para descargar los paquetes necesarios.
Conocimientos básicos de uso de la terminal en Linux.

# 3. Instalación de Prometheus en la Raspberry Pi Servidora

**Lo primero será poner a punto nuestro sistema:**

sudo apt update && sudo apt upgrade -y


**Después descargar e instalar Prometheus:**

wget https://github.com/prometheus/prometheus/releases/download/v2.40.0/prometheus-2.40.0.linux-armv7.tar.gz
tar xvf prometheus-2.40.0.linux-armv7.tar.gz
sudo mv prometheus-2.40.0.linux-armv7/prometheus /usr/local/bin/
sudo mv prometheus-2.40.0.linux-armv7/promtool /usr/local/bin/


**Ahora configuraremos Prometheus:**

sudo nano /etc/prometheus/prometheus.yml

**Añadir las siguientes líneas al archivo de configuración:**

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'rpi-nodes'
    static_configs:
      - targets:
        - 'localhost:9100'
        - '192.168.10.11:9100'
        - '192.168.10.12:9100'

**Iniciar Prometheus:**

sudo systemctl start prometheus
sudo systemctl enable prometheus
# 4. Instalación de Grafana en la Raspberry Pi Servidora

**Añadimos ahora el repositorio de Grafana:**

sudo apt install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"

**Instalar Grafana:**

sudo apt update
sudo apt install grafana

**Iniciar Grafana:**

sudo systemctl start grafana-server
sudo systemctl enable grafana-server

**Acceder a Grafana:**

Abre un navegador y navega a http://<IP_de_tu_Raspberry_Pi>:3000. El usuario y contraseña por defecto son admin y admin.

# 5. Instalación de Node Exporter en las Raspberry Pi Clientes

**Volvemos a actualizar el sistema:**

sudo apt update && sudo apt upgrade -y

**Descargamos e instalamos Node Exporter:**

wget https://github.com/prometheus/node_exporter/releases/download/v1.3.1/node_exporter-1.3.1.linux-armv7.tar.gz
tar xvf node_exporter-1.3.1.linux-armv7.tar.gz
sudo mv node_exporter-1.3.1.linux-armv7/node_exporter /usr/local/bin/

**Para crear un usuario para Node Exporter:**

sudo useradd --no-create-home --shell /bin/false node_exporter

**Crear un archivo de servicio systemd para Node Exporter:**

sudo nano /etc/systemd/system/node_exporter.service

**Añadir el siguiente contenido al archivo:**

[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter
Restart=on-failure

[Install]
WantedBy=multi-user.target
Iniciar Node Exporter:

sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter

# 6. Configuración de Métricas Personalizadas (Temperatura de la CPU)

**Ahora creamos un script para obtener la temperatura de la CPU:**

sudo nano /usr/local/bin/rpi_temp.sh

**Añadir el siguiente contenido al archivo:**

#!/bin/bash
temp=$(cat /sys/class/thermal/thermal_zone0/temp)
temp_c=$(awk "BEGIN {print $temp/1000}")
echo "rpi_cpu_temp_celsius $temp_c" > /var/lib/node_exporter/textfile_collector/rpi_temp.prom

**Hacer el script ejecutable:**

sudo chmod +x /usr/local/bin/rpi_temp.sh

**Programar la ejecución del script:**

echo "* * * * * root /usr/local/bin/rpi_temp.sh" | sudo tee /etc/cron.d/rpi_temp

# 7. Verificación y Acceso a las Métricas

**Verificar que Node Exporter está exponiendo las métricas:**

Accede a http://<IP_de_tu_Raspberry_Pi_cliente>:9100/metrics desde un navegador. Se debería de ver una lista de métricas, incluyendo rpi_cpu_temp_celsius.

**Ahora configuramos Prometheus para recolectar las métricas de las Raspberry Pi Clientes:**

Añade las IPs de las Raspberry Pi clientes al archivo de configuración de Prometheus (/etc/prometheus/prometheus.yml) en la sección scrape_configs:

scrape_configs:
  - job_name: 'rpi-nodes'
    static_configs:
      - targets:
        - 'localhost:9100'
        - '192.168.10.11:9100'
        - '192.168.10.12:9100'

**Acceder a Grafana y añadir Prometheus como fuente de datos:**

En Grafana, ve a "Configuration" > "Data Sources" > "Add data source". Selecciona "Prometheus" y configura la URL como http://localhost:9090. Haz clic en "Save & Test" para verificar la conexión.

**Ahora cremos un dashboard en Grafana para visualizar la temperatura del CPU:**

**Crea un nuevo dashboard y añade un panel con la siguiente consulta:**

rpi_cpu_temp_celsius

**Configura el panel según tus preferencias para visualizar la temperatura de la CPU.**

# 8. Conclusión

Hemos conseguido configurar una ayuda que nos dirá metricas sobre nuestro PC.