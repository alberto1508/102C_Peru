# 102_Peru

Proyecto organizado en dos repositorios conectados (Local ↔ Cloud). Cada uno de los 6 hermanos trabaja en su propia rama.

## Repositorios: Local ↔ Cloud

| Repositorio | Ubicación | Descripción |
|---|---|---|
| **102L_Peru** | `B:\102L_Peru` (tu computador) | Repositorio LOCAL |
| **102C_Peru** | `https://github.com/alberto1508/102C_Peru.git` | Repositorio CLOUD (GitHub) |

Los dos se conectan por el remoto **origin**:

- `git push`: sube los cambios de Local → Cloud
- `git pull` / `git fetch`: baja los cambios de Cloud → Local

### Cómo se forman los nombres

| Parte | Local | Cloud | Significado |
|---|---|---|---|
| `102` | 102 | 102 | Número de orden |
| `L` / `C` | **L** | **C** | Local / Cloud |
| `Peru` | Peru | Peru | Nombre |

Es el mismo proyecto en dos ubicaciones: solo cambia la letra **L** ↔ **C**.

## Ramas: un hermano por rama

Las ramas siguen el orden de nacimiento, de **mayor a menor**:

| N.º | Hermano | Rama | Prefijo | Archivos |
|---|---|---|---|---|
| 1 | **Nestor** (mayor) | `master` (rama principal) | `11` | 11a, 11b, 11c, 11d, 11e … |
| 2 | Julio | `julio` | `21` | 21a, 21b, 21c, 21d, 21e … |
| 3 | Nancy | `nancy` | `31` | 31a, 31b, 31c, 31d, 31e … |
| 4 | Marcos | `marcos` | `41` | 41a, 41b, 41c, 41d, 41e … |
| 5 | Paul | `paul` | `51` | 51a, 51b, 51c, 51d, 51e … |
| 6 | Henry (menor) | `henry` | `61` | 61a, 61b, 61c, 61d, 61e … |

### Nombres de archivo: `N1x`

- **N** = número del hermano (1 = Nestor … 6 = Henry)
- **1** = parte fija del prefijo
- **x** = letra consecutiva (a, b, c, …)

Ejemplos: `11a` es el primer archivo de Nestor, `21b` el segundo de Julio y `61c` el tercero de Henry.

## Integración: `git merge`

Las ramas `julio`, `nancy`, `marcos`, `paul` y `henry` se fusionan en **`master`** (Nestor), la rama principal donde se junta el trabajo de todos.

```powershell
git checkout master
git merge julio
git push
```

## Cómo se interconecta todo

1. **102L_Peru** (102 = número de orden · L = Local · Peru = nombre) es la copia en tu computador.
2. **102C_Peru** (102 = número de orden · C = Cloud · Peru = nombre) es la copia en GitHub. Las dos se conectan por el remoto **origin** con `git push` / `git pull`.
3. Dentro del repositorio cada hermano trabaja en su rama. **Nestor, el mayor, es `master`**: la rama principal donde se integra el trabajo de los demás.
4. Los archivos siguen el formato **N1x** (por ejemplo `11a`, `21b`, `61c`).

## Flujo de trabajo de cada hermano

```powershell
# 1. Firmar los commits con tu nombre (sin --global, solo vale para este repositorio)
git config user.name "tu-nombre"
git config user.email "tu-correo-de-github"

# 2. Ir a tu rama (la primera vez: git checkout -b julio)
git checkout julio

# 3. Crear tu archivo siguiendo la regla N1x, por ejemplo 21a, y guardarlo
git add .
git commit -m "21a: descripción"

# 4. Subir tu rama a la nube (la primera vez: git push -u origin julio)
git push
```

## Diagramas

- `A01_102L_Peru.drawio`: pasos para asociar 102L_Peru con 102C_Peru.
- `A02_Participante.drawio`: enfoque Local ↔ Cloud y las ramas de los 6 hermanos.

## Abrir Git Graph en VS Code

Con la extensión **Git Graph** instalada y la carpeta del repositorio abierta:

1. Presiona `Ctrl + Shift + P` para abrir la paleta de comandos.
2. Escribe **Git Graph: View Git Graph** y selecciona la opción.

Se abrirá el gráfico de commits y ramas del repositorio. Consultar el gráfico no modifica los archivos.
