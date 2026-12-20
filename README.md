# Laboratorio Desarrollo de Soluciones Cloud
Docente: Ing. Abdon Saldaña Tinedo.

API académica de creación y consulta de productos; no es un sistema de ventas de producción.
Consulte las guías semanales y el Anexo técnico para instalación, nube real y diagnóstico.

## Inicio local en Windows PowerShell
Abra PowerShell dentro de esta carpeta. Requisitos: Docker Desktop con Linux y Compose,
Python 3.12 disponible como `python`, Git. Para local se usan exclusivamente credenciales ficticias.

```powershell
docker version
docker compose version
python -m unittest discover -s tests -v
docker compose up -d floci
docker compose run --build --rm tools scripts/deploy_local.py
$o = Get-Content local-output.json | ConvertFrom-Json
Invoke-RestMethod "$($o.url_host)/health"
docker compose run --rm tools scripts/smoke.py $o.url_container
```

El primer arranque Lambda descarga su runtime y puede tardar. Si la primera llamada falla por
tiempo de espera, revise logs, espere a que termine la descarga y repita el comando.
`local-output.json` contiene dos URLs: host para PowerShell y container para tools/Jenkins.

## Rutas
GET /health: 200. POST /productos: JSON con sku (mayúsculas, números o guion), nombre y stock entero.
GET /productos/{sku}: 200 o 404. Duplicado: 409. Entrada inválida: 400.
El reto /info y disponibilidad se implementa por el alumno; no existe aún en la base.

## Docker web y medición
```powershell
docker compose --profile web up --build -d web
python scripts/smoke.py http://localhost:8088
python scripts/load.py $o.url_host 30 4
docker compose stop
```

El adaptador web comparte reglas con Lambda pero no es AWS Lambda. La carga solo admite
localhost, 127.0.0.1 o floci. /health no verifica almacenamiento: para ello use smoke.py.
El almacenamiento persistente está en el volumen de Floci. No ejecute `down -v` si necesita los datos.

## GitHub Actions
Cree un repositorio vacío, suba esta carpeta como raíz e incluya `.github/workflows/ci.yml`.
Abra Actions. El workflow ejecuta pruebas, crea un ZIP y despliega en un Floci efímero del runner.
No publica en AWS. Para un repositorio privado use autenticación de GitHub; no guarde tokens en fuentes.

## Jenkins
```powershell
docker compose -f compose.yaml -f compose.jenkins.yaml up --build -d floci jenkins
docker compose -f compose.yaml -f compose.jenkins.yaml exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Abra localhost:8090, instale plugins sugeridos y cree una tarea Pipeline desde SCM con Jenkinsfile.
Jenkins usa Python instalado en su imagen y se conecta a Floci por red; no monta el socket Docker.
La contraseña inicial es privada y no debe aparecer en capturas entregadas.

## AWS real
Siga el Anexo técnico: AWS CLI y SAM, identidad autorizada, `sam build`, `sam deploy --guided`.
La API requiere firma IAM. El modo real utiliza `template.yaml` y no usa `deploy_local.py`.
Los recursos pueden generar cargos; consulte consumo y elimine la pila cuando termine la práctica.

## Archivos
app.py: handler y validación. tests/: pruebas sin nube. scripts/deploy_local.py: recursos Floci.
scripts/smoke.py: seis pruebas HTTP, con opción IAM. template.yaml: despliegue AWS SAM.
scripts/load.py: medición local. scripts/costos.py: aritmética con tarifas FICTICIAS.
iam/: ejemplos. retos/: tareas pendientes. Las soluciones están solo en el paquete docente.

El digest de Floci fija la imagen comprobada. Las etiquetas Python/Jenkins pueden actualizarse;
registre `docker image inspect` y las versiones utilizadas antes de cada cohorte.
