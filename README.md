# Servidor Apache con HTTPS y dominio DuckDNS en Linux

Este proyecto forma parte de mi formación en el Bootcamp de Ciberseguridad Full Stack de KeepCoding.  
Aquí configuro un servidor **Apache** con **HTTPS**, usando un dominio de **DuckDNS** y certificados SSL emitidos mediante **Let’s Encrypt**.  
El objetivo es simular un servidor web real con seguridad activa, accesible desde Internet.

---

## 🚀 Tecnologías utilizadas
- Ubuntu Linux  
- Apache2  
- Let’s Encrypt / Certbot  
- DuckDNS  
- VirtualHosts  
- HTTPS / SSL  
- PHP  

---

## 🧩 Arquitectura del despliegue

El sistema está compuesto por:

- **VM Linux (Ubuntu)** como servidor principal  
- **Apache2** como servidor web  
- **DuckDNS** para dominio dinámico  
- **Certbot** para generar certificados SSL  
- **VirtualHost HTTP** → redirección a HTTPS  
- **VirtualHost HTTPS** → sitio principal seguro  

---

## 📦 Configuración principal

### 1. Instalación de Apache y módulos
```bash
sudo apt update
sudo apt install apache2
sudo a2enmod ssl
sudo a2enmod headers
```

---

### 2. Configuración del dominio DuckDNS
- Crear subdominio en DuckDNS  
- Obtener token  
- Crear script de actualización de IP  
- Añadirlo a cron para mantener el dominio sincronizado  

---

### 3. VirtualHost HTTP (redirección a HTTPS)
```apache
<VirtualHost *:80>
    ServerName TU_DOMINIO.duckdns.org
    Redirect permanent / https://TU_DOMINIO.duckdns.org/
</VirtualHost>
```

---

### 4. Certificado SSL con Let’s Encrypt
```bash
sudo apt install certbot python3-certbot-apache
sudo certbot --apache -d TU_DOMINIO.duckdns.org
```

Esto genera:
- **fullchain.pem**  
- **privkey.pem**

---

### 5. VirtualHost HTTPS
```apache
<VirtualHost *:443>
    ServerName TU_DOMINIO.duckdns.org
    DocumentRoot /var/www/keepcoding

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/TU_DOMINIO.duckdns.org/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/TU_DOMINIO.duckdns.org/privkey.pem

    <Directory /var/www/keepcoding>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

---

## ▶️ Cómo desplegarlo

Reiniciar Apache:

```bash
sudo systemctl restart apache2
```

Acceder al sitio:

🔗 **https://TU_DOMINIO.duckdns.org**

Si se abre con candado verde, el servidor HTTPS está funcionando correctamente.

---

## 📘 Qué aprendí

- Configurar Apache con soporte para HTTPS  
- Generar certificados con Let’s Encrypt  
- Utilizar DuckDNS para dominios dinámicos  
- Crear VirtualHosts en Apache  
- Asegurar un sitio web con SSL  
- Montar un servidor Linux accesible desde Internet  

