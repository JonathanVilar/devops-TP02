# TP02 — Gestión de usuarios y permisos en Linux

Configuración de un usuario de sistema con permisos granulares para deploy automatizado.

## Escenario

Usuario `devops-deploy` que puede ejecutar scripts y escribir logs, pero **no puede modificar archivos de configuración** ni usar sudo. Patrón real usado en pipelines CI/CD.

## Modelo de permisos

| Recurso | Propietario | Grupo | Permisos | devops-deploy puede |
|---|---|---|---|---|
| `/opt/deploy-app/scripts` | devops-deploy | deploy-team | 750 | leer + ejecutar |
| `/opt/deploy-app/logs` | devops-deploy | deploy-team | 770 | leer + escribir |
| `/opt/deploy-app/config` | root | deploy-team | 750 | solo leer |

## Uso

Ejecutar en bash
# Crear usuario y estructura
sudo groupadd deploy-team
sudo useradd --create-home --shell /bin/bash --groups deploy-team devops-deploy

# Verificar permisos
bash scripts/verificar-permisos.sh
Resultado de la auditoría
[OK]  Usuario 'devops-deploy' existe
[OK]  Grupo 'deploy-team' existe
[OK]  /opt/deploy-app/scripts → 750
[OK]  /opt/deploy-app/logs    → 770
[OK]  /opt/deploy-app/config  → 750
[OK]  Puede LEER config
[OK]  No puede ESCRIBIR config (correcto)
[OK]  Puede ESCRIBIR logs
[OK]  Sin privilegios sudo
cat > ~/devops-TP02/README.md << 'EOF'
# TP02 — Gestión de usuarios y permisos en Linux

Configuración de un usuario de sistema con permisos granulares para deploy automatizado.

## Escenario

Usuario `devops-deploy` que puede ejecutar scripts y escribir logs, pero **no puede modificar archivos de configuración** ni usar sudo. Patrón real usado en pipelines CI/CD.

## Modelo de permisos

| Recurso | Propietario | Grupo | Permisos | devops-deploy puede |
|---|---|---|---|---|
| `/opt/deploy-app/scripts` | devops-deploy | deploy-team | 750 | leer + ejecutar |
| `/opt/deploy-app/logs` | devops-deploy | deploy-team | 770 | leer + escribir |
| `/opt/deploy-app/config` | root | deploy-team | 750 | solo leer |

## Uso

Ejecutar en bash
# Crear usuario y estructura
sudo groupadd deploy-team
sudo useradd --create-home --shell /bin/bash --groups deploy-team devops-deploy

# Verificar permisos
bash scripts/verificar-permisos.sh
Resultado de la auditoría
[OK]  Usuario 'devops-deploy' existe
[OK]  Grupo 'deploy-team' existe
[OK]  /opt/deploy-app/scripts → 750
[OK]  /opt/deploy-app/logs    → 770
[OK]  /opt/deploy-app/config  → 750
[OK]  Puede LEER config
[OK]  No puede ESCRIBIR config (correcto)
[OK]  Puede ESCRIBIR logs
[OK]  Sin privilegios sudo
user-lab@u-s-lab:~$ bash ~/devops-TP02/scripts/verificar-permisosV2.sh
============================================
  AUDITORÍA DE PERMISOS — mié 13 may 2026 00:22:55 UTC
============================================

--- Usuario y grupo ---
  [OK]  Usuario 'devops-deploy' existe
  [OK]  uid=1001(devops-deploy) gid=1002(devops-deploy) groups=1002(devops-deploy),1001(deploy-team)
  [OK]  Grupo 'deploy-team' existe

--- Permisos de directorios ---
  [OK]  /opt/deploy-app/scripts → 750 (esperado: 750)
  [OK]  /opt/deploy-app/logs → 770 (esperado: 770)
  [OK]  /opt/deploy-app/config → 750 (esperado: 750)

--- Pruebas funcionales ---
  [FAIL] No puede leer config
  [OK]  No puede ESCRIBIR config (correcto)
  [FAIL] No puede escribir logs

--- sudo ---
  [OK]  Sin privilegios sudo (Cuenta restringida correctamente)

============================================
Auditoría completada: /home/user-lab/devops-TP02/reporte-permisos.txt
============================================user-lab@u-s-lab:~$ bash ~/devops-TP02/scripts/verificar-permisosV2.sh
