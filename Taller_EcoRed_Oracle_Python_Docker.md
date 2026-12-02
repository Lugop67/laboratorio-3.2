# Taller. Integración de una aplicación web con Oracle Autonomous Database, Python y Docker: Anderson Lugo

# clonación del repositorio

<img width="944" height="634" alt="clonacion del repositorio" src="https://github.com/user-attachments/assets/5772aaf2-ee03-49c2-9403-d34ee9ebd6ec" />



## Crear la base de datos en Oracle Cloud
<img width="353" height="399" alt="identificaionarchivos" src="https://github.com/user-attachments/assets/496036bb-3faf-4213-b713-8564eacb40fd" />




### Cadena TLS
<img width="770" height="244" alt="cadena tls" src="https://github.com/user-attachments/assets/32235ff2-9369-4851-863a-7b2d4f074ad7" />






### Dependencias python
<img width="875" height="609" alt="dependencias python" src="https://github.com/user-attachments/assets/ee26a80f-1e10-4f54-bc77-d1461eff0a15" />


### pagina abierta

<img width="1853" height="900" alt="pagina " src="https://github.com/user-attachments/assets/d8e40ae0-59f5-4df9-9539-4a551f27331e" />




### creacion de cuenta

<img width="1193" height="907" alt="crea cuenta" src="https://github.com/user-attachments/assets/9d2a428e-988e-4eae-b5d4-a3eb3802e7f2" />



### a bases de datos 
<img width="924" height="758" alt="bgota" src="https://github.com/user-attachments/assets/a3199a4c-309b-4a4d-95dd-7372ec9be57c" />


### Verificacion

<img width="700" height="372" alt="verificacion" src="https://github.com/user-attachments/assets/90ffe86f-1dae-46a2-9697-24640176b37f" />


### creación docker

<img width="833" height="305" alt="docker" src="https://github.com/user-attachments/assets/36f7a9cc-6593-4885-ae67-6d42fabacd41" />




## dockerfile

<img width="383" height="61" alt="dockerfile" src="https://github.com/user-attachments/assets/49bf2b6b-8f39-478c-b6c3-32b30b668595" />




```powershell
docker build -t ecored-oracle:v1 .
docker images
```

En **Images** comprueba que aparezca `ecored-oracle:v1`.

### Paso 5.3. Ejecutar el contenedor

```powershell
docker run -d --name ecored-container -p 127.0.0.1:8080:5000 --env-file .env ecored-oracle:v1
```

`-p` conecta el puerto 8080 local con el 5000 del contenedor. `--env-file` proporciona las variables de conexión sin incorporarlas a la imagen. En Docker Desktop selecciona **Containers** y comprueba el estado del contenedor.

### Paso 5.4. Probar la aplicación

Abre http://localhost:8080. Ingresa con el acceso simulado, comprueba los registros existentes y registra otra empresa y otro material. Verifica los nuevos datos en Oracle con las consultas del paso 4.5.

### Paso 5.5. Comprobar la persistencia de los datos

```powershell
docker stop ecored-container
docker start ecored-container
```

Vuelve a abrir http://localhost:8080 y comprueba que los registros continúan disponibles.

## Reto y entregable

Graba un video de máximo cinco minutos mostrando las tablas, la prueba desde VS Code, el Dockerfile, la imagen y el contenedor en Docker Desktop, y el registro de una nueva empresa y un material con su verificación en Oracle. Explica por qué los registros permanecen al reiniciar el contenedor y cómo se relacionan las tablas. No muestres credenciales.

## Referencias

- [Crear una instancia Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html)
- [Configurar acceso TLS](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/support-tls-mtls-authentication.html)
- [Conectar Python sin wallet](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/connecting-python-tls.html)
- [Crear usuarios de base de datos](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/manage-users-create.html)
- [Habilitar Database Actions para usuarios de base de datos](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
