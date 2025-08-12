# Introduccion a GIT

Se creo la primera cuenta en Github

## Configuración de usuario
Correo: luiscastrillondiaz@outlook.com <br>
Clave: **************

### Borrar el registro de la pantalla
```
clear
```

### Inicializar el repositorio
```
git init
```
### Configurar el correo y usuario
```
git config --global user.name "Usuario de github u otra vaina"
git config --global user.email "micorrreo de git o el localhost"
git config --global --add safe.directory ruta_de_carpeta_de_trabajo_segura
git config --global user.email "luiscastrillondiaz@outlook.com"
git config --global user.name "siuldevplus"
```

### Agregar un solo archivo al intermedio
```
git add nombre_archivo
```

### Agregar varios archivos que no se han agregado
```
git add .
```

### Hacer un comit (confirmar los cambios)
```
git commit -am "Comentario del commit, debe ser claro"
```

### Ver el log de los commits
```
git log
```

### Crear una rama, no puede tener espacios
```
git branch unaramita
``` 

### Cambiar de rama
```
git checkout nombre_rama
```
### Conectar repositorio local con uno remoto en github
Crear una rama Main principal
Enlaza el repositorio remoto
Agregar el repositorio remoto a la rama Main

```
1. git branch -M main
2. git remote add origin https://github.com/siuldevplus/talentotechcurso.git
3. git push -u origin main
```
### Cargar los archivos a una rama especifica 
```
git push origin nombre_rama
```

