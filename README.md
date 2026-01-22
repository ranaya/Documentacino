# 📘 TUTORIAL COMPLETO DE SYSTEMCTL

## Guía definitiva para administrar servicios en Linux con systemd

**Fecha:** Enero 2026  
**Sistemas:** Ubuntu, Debian, RHEL, CentOS, AlmaLinux, Fedora

---

## 📋 ÍNDICE

1. [Introducción a systemctl](#introducción)
2. [Comandos Básicos](#comandos-básicos)
3. [Gestión de Servicios](#gestión-de-servicios)
4. [Estados de Servicios](#estados-de-servicios)
5. [Configuración de Servicios](#configuración-de-servicios)
6. [Logs y Diagnóstico](#logs-y-diagnóstico)
7. [Targets (Niveles de Ejecución)](#targets)
8. [Timers (Tareas Programadas)](#timers)
9. [Comandos Avanzados](#comandos-avanzados)
10. [Ejemplos Prácticos](#ejemplos-prácticos)
11. [Solución de Problemas](#solución-de-problemas)
12. [Referencia Rápida](#referencia-rápida)

---

## 🎯 INTRODUCCIÓN

### ¿Qué es systemctl?

`systemctl` es la herramienta principal para controlar **systemd**, el sistema de inicio y gestor de servicios de la mayoría de distribuciones Linux modernas.

### ¿Qué hace systemctl?

- Inicia, detiene y reinicia servicios
- Habilita/deshabilita servicios al arranque
- Consulta el estado de servicios
- Gestiona targets (niveles de ejecución)
- Administra timers (tareas programadas)

### Sintaxis básica
```bash
systemctl [COMANDO] [UNIDAD]
```

---

## 🔧 COMANDOS BÁSICOS

### 1. Ver el estado de un servicio
```bash
# Sintaxis
systemctl status [servicio]

# Ejemplos
systemctl status ssh
systemctl status apache2
systemctl status mysql
systemctl status docker
```

**Salida típica:**
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled)
     Active: active (running) since Mon 2026-01-20 10:30:15 PST
       Docs: man:sshd(8)
   Main PID: 1234 (sshd)
      Tasks: 1 (limit: 4915)
     Memory: 2.5M
```

**Interpretación:**
- `Loaded`: El servicio está cargado
- `enabled`: Se inicia automáticamente al arrancar
- `Active: active (running)`: Está ejecutándose
- `Main PID`: ID del proceso principal

---

### 2. Iniciar un servicio
```bash
# Sintaxis
sudo systemctl start [servicio]

# Ejemplos
sudo systemctl start ssh
sudo systemctl start apache2
sudo systemctl start mysql
```

**Nota:** `start` solo inicia el servicio **ahora**, no lo habilita para el arranque.

---

### 3. Detener un servicio
```bash
# Sintaxis
sudo systemctl stop [servicio]

# Ejemplos
sudo systemctl stop apache2
sudo systemctl stop mysql
sudo systemctl stop docker
```

---

### 4. Reiniciar un servicio
```bash
# Sintaxis
sudo systemctl restart [servicio]

# Ejemplos
sudo systemctl restart ssh
sudo systemctl restart nginx
sudo systemctl restart samba

# Útil después de cambiar configuración
sudo vim /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

### 5. Recargar configuración sin reiniciar
```bash
# Sintaxis (no todos los servicios lo soportan)
sudo systemctl reload [servicio]

# Ejemplos
sudo systemctl reload nginx
sudo systemctl reload apache2

# Si no sabes si soporta reload, usa:
sudo systemctl reload-or-restart nginx
```

**Diferencia entre reload y restart:**
- `reload`: Recarga configuración sin interrumpir conexiones activas
- `restart`: Detiene completamente el servicio y lo vuelve a iniciar

---

## ⚙️ GESTIÓN DE SERVICIOS

### 1. Habilitar servicio al arranque
```bash
# Sintaxis
sudo systemctl enable [servicio]

# Ejemplos
sudo systemctl enable ssh
sudo systemctl enable docker
sudo systemctl enable mysql
```

**Efecto:** El servicio se iniciará automáticamente cuando el sistema arranque.

---

### 2. Deshabilitar servicio al arranque
```bash
# Sintaxis
sudo systemctl disable [servicio]

# Ejemplos
sudo systemctl disable apache2
sudo systemctl disable vsftpd
sudo systemctl disable bluetooth
```

**Efecto:** El servicio NO se iniciará automáticamente al arrancar.

---

### 3. Habilitar e iniciar en un solo comando
```bash
# Sintaxis
sudo systemctl enable --now [servicio]

# Ejemplos
sudo systemctl enable --now ssh
sudo systemctl enable --now fail2ban
sudo systemctl enable --now docker
```

**Equivalente a:**
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

### 4. Deshabilitar y detener en un solo comando
```bash
# Sintaxis
sudo systemctl disable --now [servicio]

# Ejemplos
sudo systemctl disable --now vsftpd
sudo systemctl disable --now bluetooth
```

---

### 5. Enmascarar un servicio (mask)
```bash
# Sintaxis
sudo systemctl mask [servicio]

# Ejemplos
sudo systemctl mask vsftpd
sudo systemctl mask apache2
```

**¿Qué hace mask?**
- Impide que el servicio pueda ser iniciado, incluso manualmente
- Crea un enlace simbólico a `/dev/null`
- Más fuerte que `disable`

**Para desenmascarar:**
```bash
sudo systemctl unmask vsftpd
```

---

## 📊 ESTADOS DE SERVICIOS

### Ver si un servicio está activo
```bash
# Retorna "active" o "inactive"
systemctl is-active ssh

# Código de salida: 0 si está activo, 3 si no
echo $?
```

### Ver si un servicio está habilitado
```bash
# Retorna "enabled" o "disabled"
systemctl is-enabled ssh

# Código de salida: 0 si está habilitado
echo $?
```

### Ver si un servicio falló
```bash
systemctl is-failed ssh
```

### Listar todos los servicios
```bash
# Todos los servicios activos
systemctl list-units --type=service

# Todos los servicios (activos e inactivos)
systemctl list-units --type=service --all

# Solo servicios corriendo
systemctl list-units --type=service --state=running

# Solo servicios fallidos
systemctl list-units --type=service --state=failed

# Solo servicios habilitados
systemctl list-unit-files --type=service | grep enabled

# Solo servicios deshabilitados
systemctl list-unit-files --type=service | grep disabled
```

---

## 🔍 CONFIGURACIÓN DE SERVICIOS

### Ver configuración de un servicio
```bash
# Ver todas las propiedades
systemctl show ssh

# Ver propiedad específica
systemctl show ssh -p MainPID
systemctl show ssh -p ActiveState
systemctl show ssh -p FragmentPath

# Ver archivo de configuración
systemctl cat ssh
```

### Editar configuración de servicio
```bash
# Crea un override en /etc/systemd/system/
sudo systemctl edit ssh

# Edita el archivo principal directamente
sudo systemctl edit --full ssh
```

**Ejemplo de override:**
```ini
[Service]
Restart=always
RestartSec=5s
```

### Recargar configuración de systemd
```bash
# Después de editar archivos .service
sudo systemctl daemon-reload
```

### Ver dependencias de un servicio
```bash
# Servicios de los que depende
systemctl list-dependencies ssh

# Servicios que dependen de él
systemctl list-dependencies --reverse ssh

# Formato árbol
systemctl list-dependencies ssh --all
```

---

## 📝 LOGS Y DIAGNÓSTICO

### Ver logs de un servicio
```bash
# Últimas líneas
sudo journalctl -u ssh

# Últimas 50 líneas
sudo journalctl -u ssh -n 50

# Seguir logs en tiempo real (como tail -f)
sudo journalctl -u ssh -f

# Logs desde hoy
sudo journalctl -u ssh --since today

# Logs desde hace 1 hora
sudo journalctl -u ssh --since "1 hour ago"

# Logs entre dos fechas
sudo journalctl -u ssh --since "2026-01-20" --until "2026-01-22"

# Solo errores
sudo journalctl -u ssh -p err

# Sin paginación (todo en pantalla)
sudo journalctl -u ssh --no-pager
```

### Ver por qué falló un servicio
```bash
# Estado del servicio
systemctl status ssh

# Últimos logs de error
sudo journalctl -u ssh -p err -n 50

# Ver proceso que falló
systemctl show ssh -p MainPID
```

---

## 🎯 TARGETS (Niveles de Ejecución)

### ¿Qué son los targets?

Los targets son equivalentes a los antiguos "runlevels". Agrupan servicios.

**Targets comunes:**
- `poweroff.target` - Apagar sistema
- `rescue.target` - Modo rescate (single user)
- `multi-user.target` - Modo multiusuario sin GUI
- `graphical.target` - Modo gráfico completo
- `reboot.target` - Reiniciar sistema

### Ver target actual
```bash
systemctl get-default
```

### Cambiar target por defecto
```bash
# Cambiar a modo texto (sin GUI)
sudo systemctl set-default multi-user.target

# Cambiar a modo gráfico
sudo systemctl set-default graphical.target
```

### Cambiar a un target temporalmente
```bash
# Cambiar a modo rescate
sudo systemctl isolate rescue.target

# Volver a multiusuario
sudo systemctl isolate multi-user.target
```

### Listar targets disponibles
```bash
systemctl list-units --type=target
```

---

## ⏰ TIMERS (Tareas Programadas)

### ¿Qué son los timers?

Los timers son el reemplazo moderno de cron en systemd.

### Listar timers activos
```bash
systemctl list-timers

# Con más detalle
systemctl list-timers --all
```

### Ver configuración de un timer
```bash
systemctl cat apt-daily.timer
systemctl status apt-daily.timer
```

### Habilitar/deshabilitar timer
```bash
# Habilitar
sudo systemctl enable apt-daily.timer

# Deshabilitar
sudo systemctl disable apt-daily.timer
```

---

## 🚀 COMANDOS AVANZADOS

### Reiniciar sistema
```bash
sudo systemctl reboot

# Equivalente a:
sudo reboot
```

### Apagar sistema
```bash
sudo systemctl poweroff

# Equivalente a:
sudo shutdown -h now
```

### Suspender sistema
```bash
sudo systemctl suspend
```

### Hibernar sistema
```bash
sudo systemctl hibernate
```

### Modo rescate (emergencia)
```bash
sudo systemctl rescue
sudo systemctl emergency
```

### Ver recursos consumidos por servicios
```bash
# Monitor en tiempo real
systemd-cgtop

# Recursos de un servicio específico
systemctl show ssh -p CPUUsageNSec
systemctl show ssh -p MemoryCurrent
```

### Limitar recursos de un servicio
```bash
# Editar servicio
sudo systemctl edit nginx

# Agregar:
[Service]
CPUQuota=50%
MemoryLimit=512M
```

---

## 💡 EJEMPLOS PRÁCTICOS

### Ejemplo 1: Instalar y configurar SSH
```bash
# Instalar
sudo apt install openssh-server

# Habilitar e iniciar
sudo systemctl enable --now ssh

# Verificar estado
systemctl status ssh

# Ver puerto escuchando
sudo ss -tlnp | grep :22

# Ver logs
sudo journalctl -u ssh -n 20
```

### Ejemplo 2: Configurar servicio web
```bash
# Instalar Apache
sudo apt install apache2

# Habilitar al arranque
sudo systemctl enable apache2

# Iniciar servicio
sudo systemctl start apache2

# Verificar
systemctl is-active apache2
systemctl is-enabled apache2

# Recargar después de cambiar config
sudo vim /etc/apache2/apache2.conf
sudo systemctl reload apache2

# Ver errores si falla
sudo journalctl -u apache2 -p err
```

### Ejemplo 3: Deshabilitar servicio innecesario
```bash
# Ver si está corriendo
systemctl status bluetooth

# Detener
sudo systemctl stop bluetooth

# Deshabilitar
sudo systemctl disable bluetooth

# Enmascarar para mayor seguridad
sudo systemctl mask bluetooth

# Verificar
systemctl is-enabled bluetooth
# Salida: masked
```

### Ejemplo 4: Crear servicio personalizado
```bash
# Crear archivo de servicio
sudo vim /etc/systemd/system/mi-app.service
```

**Contenido:**
```ini
[Unit]
Description=Mi Aplicación
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/mi-app
ExecStart=/usr/bin/python3 /opt/mi-app/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Activar:**
```bash
# Recargar systemd
sudo systemctl daemon-reload

# Habilitar e iniciar
sudo systemctl enable --now mi-app

# Ver estado
systemctl status mi-app

# Ver logs
sudo journalctl -u mi-app -f
```

### Ejemplo 5: Reiniciar servicios dependientes
```bash
# Ver qué servicios dependen de docker
systemctl list-dependencies --reverse docker

# Reiniciar docker y sus dependientes
sudo systemctl restart docker

# Verificar que todo arrancó
systemctl list-dependencies docker --state=active
```

---

## 🔧 SOLUCIÓN DE PROBLEMAS

### Servicio no inicia
```bash
# 1. Ver estado y error
systemctl status servicio

# 2. Ver logs detallados
sudo journalctl -u servicio -n 100 --no-pager

# 3. Ver solo errores
sudo journalctl -u servicio -p err

# 4. Verificar sintaxis del archivo
sudo systemd-analyze verify /etc/systemd/system/servicio.service

# 5. Recargar configuración
sudo systemctl daemon-reload

# 6. Intentar iniciar
sudo systemctl start servicio
```

### Servicio falla al arrancar
```bash
# Ver código de salida
systemctl show servicio -p Result

# Ver por qué falló
systemctl show servicio -p ExecMainStatus

# Ver tiempo de arranque
systemd-analyze blame | grep servicio
```

### Servicios lentos al arrancar
```bash
# Ver tiempo de arranque de cada servicio
systemd-analyze blame

# Ver cadena crítica
systemd-analyze critical-chain

# Ver gráfica (genera SVG)
systemd-analyze plot > boot.svg
```

### Servicio en estado "failed"
```bash
# Ver error
systemctl status servicio

# Resetear estado de fallo
sudo systemctl reset-failed servicio

# Intentar iniciar de nuevo
sudo systemctl start servicio
```

---

## 📚 REFERENCIA RÁPIDA

### Comandos más usados
```bash
# Estado
systemctl status [servicio]

# Iniciar
sudo systemctl start [servicio]

# Detener
sudo systemctl stop [servicio]

# Reiniciar
sudo systemctl restart [servicio]

# Recargar config
sudo systemctl reload [servicio]

# Habilitar al arranque
sudo systemctl enable [servicio]

# Deshabilitar
sudo systemctl disable [servicio]

# Habilitar e iniciar
sudo systemctl enable --now [servicio]

# Ver logs
sudo journalctl -u [servicio] -f

# Listar servicios activos
systemctl list-units --type=service --state=running

# Ver si está activo
systemctl is-active [servicio]

# Ver si está habilitado
systemctl is-enabled [servicio]
```

### Atajos de teclado en systemctl status

- `q` - Salir
- `Space` - Siguiente página
- `b` - Página anterior
- `/` - Buscar
- `n` - Siguiente resultado de búsqueda

### Variables útiles
```bash
# Ver todas las variables de systemd
systemctl show-environment

# Establecer variable
sudo systemctl set-environment VARIABLE=valor

# Quitar variable
sudo systemctl unset-environment VARIABLE
```

---

## 🎓 MEJORES PRÁCTICAS

### 1. Siempre verificar antes de cambiar
```bash
# Ver estado actual
systemctl status servicio

# Ver si está habilitado
systemctl is-enabled servicio

# Ver logs recientes
sudo journalctl -u servicio -n 20
```

### 2. Usar --now para operaciones atómicas
```bash
# Mejor
sudo systemctl enable --now servicio

# Que hacer dos comandos
sudo systemctl enable servicio
sudo systemctl start servicio
```

### 3. Recargar cuando sea posible
```bash
# Si el servicio lo soporta, mejor reload que restart
sudo systemctl reload nginx

# Para estar seguro
sudo systemctl reload-or-restart nginx
```

### 4. Monitorear después de cambios
```bash
# Después de reiniciar, verificar
sudo systemctl restart apache2
systemctl status apache2
sudo journalctl -u apache2 -n 20
```

### 5. Usar mask para seguridad
```bash
# Para servicios que NUNCA deben iniciarse
sudo systemctl mask telnet
sudo systemctl mask rsh
```

---

## 📖 RECURSOS ADICIONALES

### Documentación
```bash
# Manual de systemctl
man systemctl

# Manual de systemd
man systemd

# Manual de unit files
man systemd.unit

# Manual de service files
man systemd.service

# Manual de journalctl
man journalctl
```

### Archivos importantes
```
/etc/systemd/system/          # Servicios personalizados
/lib/systemd/system/          # Servicios del sistema
/run/systemd/system/          # Servicios en tiempo de ejecución
/etc/systemd/system.conf      # Configuración de systemd
```

### Logs importantes
```
/var/log/syslog               # Log general del sistema
/var/log/auth.log             # Autenticación
journalctl                    # Log de systemd
```

---

## ✅ CHECKLIST DE ADMINISTRACIÓN

### Tareas diarias

- [ ] Verificar servicios críticos: `systemctl status ssh mysql apache2`
- [ ] Revisar servicios fallidos: `systemctl --failed`
- [ ] Verificar logs de error: `sudo journalctl -p err --since today`

### Tareas semanales

- [ ] Revisar servicios habilitados: `systemctl list-unit-files | grep enabled`
- [ ] Limpiar logs antiguos: `sudo journalctl --vacuum-time=30d`
- [ ] Verificar timers: `systemctl list-timers`

### Después de actualizar

- [ ] Recargar daemon: `sudo systemctl daemon-reload`
- [ ] Reiniciar servicios afectados
- [ ] Verificar logs de errores

---

## 🎯 EJERCICIOS PRÁCTICOS

### Ejercicio 1: Gestión básica
```bash
# 1. Ver estado de SSH
systemctl status ssh

# 2. Detener SSH
sudo systemctl stop ssh

# 3. Verificar que está detenido
systemctl is-active ssh

# 4. Iniciar SSH
sudo systemctl start ssh

# 5. Verificar que está corriendo
systemctl is-active ssh
```

### Ejercicio 2: Configuración de arranque
```bash
# 1. Deshabilitar servicio
sudo systemctl disable bluetooth

# 2. Verificar
systemctl is-enabled bluetooth

# 3. Habilitar de nuevo
sudo systemctl enable bluetooth

# 4. Verificar
systemctl is-enabled bluetooth
```

### Ejercicio 3: Diagnóstico
```bash
# 1. Ver servicios fallidos
systemctl --failed

# 2. Ver logs de un servicio
sudo journalctl -u apache2 -n 50

# 3. Ver solo errores
sudo journalctl -u apache2 -p err

# 4. Resetear estado de fallo
sudo systemctl reset-failed
```

---

## 🏁 CONCLUSIÓN

`systemctl` es una herramienta poderosa y esencial para administrar sistemas Linux modernos. Con esta guía tienes todo lo necesario para:

- ✅ Gestionar servicios eficientemente
- ✅ Diagnosticar problemas
- ✅ Optimizar el arranque del sistema
- ✅ Crear servicios personalizados
- ✅ Mantener el sistema seguro y estable

**Recuerda:**
- Siempre verifica el estado antes y después de cambios
- Lee los logs cuando algo falla
- Usa `--now` para operaciones atómicas
- Documenta cambios importantes

---

**© 2026 - Tutorial de systemctl**  
**Versión: 1.0**



