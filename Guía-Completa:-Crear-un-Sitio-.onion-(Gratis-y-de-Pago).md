# Guía Completa: Crear un Sitio .onion (Gratis y de Pago)

## Método 1: Hospedaje de Pago (VPS + Tor + Anonimato)

1. Comprar VPS anónimo:
   - Njalla (https://njal.la) - Acepta Monero
   - Orange Website (https://www.orangewebsite.com)
   - LibertyVPS (https://libertyvps.net) - Acepta Bitcoin

2. Conectarse al VPS:
   ssh root@tu_ip_del_vps

3. Instalar dependencias:
   sudo apt update && sudo apt upgrade -y
   sudo apt install apache2 php tor -y

4. Subir sitio web:
   sudo mkdir /var/www/mionion
   scp -r tu_carpeta/* root@tu_ip_del_vps:/var/www/mionion/

5. Configurar Apache:
   sudo nano /etc/apache2/sites-available/mionion.conf
   [Pegar configuración VirtualHost]
   sudo a2ensite mionion.conf
   sudo systemctl restart apache2

6. Configurar Tor:
   sudo nano /etc/tor/torrc
   [Añadir HiddenServiceDir y HiddenServicePort]
   sudo systemctl restart tor

7. Obtener dirección .onion:
   sudo cat /var/lib/tor/mionion/hostname

## Método 2: Hospedaje Gratis (PC Local)

1. Instalar Tor:
   - Linux: sudo apt install tor
   - Windows/Mac: Descargar Tor Browser

2. Servidor web local:
   - Opción Apache: sudo apt install apache2 php
   - Opción Python: python3 -m http.server 80

3. Configurar Tor:
   sudo nano /etc/tor/torrc
   [Añadir HiddenServiceDir y HiddenServicePort]
   sudo systemctl restart tor

4. Obtener .onion:
   sudo cat /var/lib/tor/mionion_local/hostname

## Opción B: Servicios Gratuitos
- OnionShare (https://onionshare.org)
- Freedom Hosting

## Consejos de Seguridad:
1. Desactivar logs
2. Usar contraseñas fuertes
3. Pagar con Monero/Bitcoin mezclado
4. Siempre usar Tor Browser para acceder

Para máxima privacidad: usar TAILS OS (https://tails.boum.org)