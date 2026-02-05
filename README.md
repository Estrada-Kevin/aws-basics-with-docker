## PROYECTO AWS BÁSICO DEVOPS
Despliegue de aplicación dockerizada en AWS EC2

## DESCRIPCIÓN
Este proyecto demuestra el despliegue de una aplicación dockerizada en una instancia EC2 de AWS, utilizando Docker y Docker Compose sobre Ubuntu Server
El objetivo es mostrar conocimientos prácticos de infraestructura en AWS, Linux, networking básico, Docker y reverse proxy con Nginx

## ARQUITECTURA (DESCRIPCIÓN SIMPLE)
La arquitectura del proyecto es la siguiente:
- Una instancia EC2 en AWS (Ubuntu Server 22.04 LTS)
- Docker y Docker Compose instalados en el sistema
- Dos contenedores ejecutándose: Nginx (expuesto públicamente por el puerto 80), Whoami (servicio interno de prueba)
- Nginx actúa como reverse proxy y redirige las request hacia el servicio interno
- Solo el puerto 80 está expuesto públicamente mediante Security Groups
- El servicio interno no es accesible directamente desde internet

## REQUISITOS
Para reproducir este proyecto desde cero se requiere:
- Cuenta de AWS activa
- Usuario IAM con permisos para EC2
- Instancia EC2 Ubuntu Server 22.04 LTS (Free Tier)
- Usar un tipo de instancia Free Tier (t3.micro)
- Configurar un Security Group con: Puerto 22 (SSH) permitido solo desde la IP del administrador, Puerto 80 (HTTP) permitido desde cualquier origen
- Asociar un key pair para acceso por SSH
- Lanzar la instancia

## CONEXIÓN POR SSH
Desde la máquina local: 
ssh -i aws-basic-devops-key.pem ubuntu@IP_PUBLICA_EC2
El usuario por defecto en Ubuntu es "ubuntu"

## PREPARACIÓN DEL SISTEMA
Una vez conectado a la instancia: 
- Actualizar el sistema operativo
- Instalar Docker desde el repositorio oficial
- Instalar Docker Compose 
- Configurar permisos para usar Docker sin sudo

## APLICACIÓN (DOCKER COMPOSE)
Se utiliza Docker Compose para definir y ejecutar múltiples contenedores
Servicios definidos:
- Nginx: Servidor web que actúa como punto de entrada público (puerto 80)
- Whoami: servicio interno de prueba utilizado para validar el reverse proxy

## REVERSE PROXY CON NGINX
Nginx se configura como reverse proxy para redirigir tráfico hacia el servicio interno
Rutas:
- / responde directamente desde Nginx
- /whoami/ redirige la request al contenedor whoami a través de la red interna de Docker
De esta forma, solo Nginx es accesible públicamente y los servicios internos permanecen aislados

## RESULTADO ESPERADO
Luego del despliegue:
- Accediendo a http://IP_PUBLICA_EC2/ se obtiene una respuesta desde Nginx.
- Accediendo a http://IP_PUBLICA_EC2/whoami/ se obtiene la respuesta del servicio interno whoami
- Los contenedores se encuentran corriendo correctamente mediante Docker Compose

## SEGURIDAD
- No se utilizan credenciales hardcodeadas
- El acceso SSH está restringido por IP
- Solo se expone el puerto 80 públicamente
- Los servicios internos no están expuestos directamente a Internet
- No se suben keys privadas al repositorio

## NOTAS FINALES
Este proyecto tiene como objetivo demostrar fundamentos de AWS, Docker y Linux, priorizando claridad, simplicidad y buenas prácticas por sobre complejidad innecesaria.