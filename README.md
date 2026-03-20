# Actividad Branching Git

## Integrantes
# Diego Castillo

## 1. ¿Qué es una rama en Git?

### 📌 ¿Qué es una branch?
Una rama (branch) en Git es una copia independiente del código donde puedes trabajar sin afectar la versión principal del proyecto.

### 🎯 ¿Para qué sirve?
Permite separar tareas sin mezclar todo el código, facilitando un desarrollo más ordenado.

### ⚠️ ¿Qué problema resuelve?
Evita romper el código principal mientras se desarrollan nuevas funcionalidades o se corrigen errores.

### 🚫 ¿Por qué no se trabaja siempre en main?
Porque la rama `main` debe mantenerse estable y sin errores, lista para producción.

---

## 💡 Ejemplo

Estás desarrollando una página web en Git.  
Tienes la rama `main` funcionando correctamente, pero necesitas agregar un login.

En lugar de trabajar directamente en `main`:

- Creas una rama llamada `login`
- Desarrollas el login ahí
- Si hay errores, no afectan el proyecto principal
- Cuando todo funciona bien, unes la rama a `main`

---

## ✅ Conclusión

Las ramas son fundamentales porque permiten trabajar de forma ordenada y segura, evitando errores en el código principal y facilitando el desarrollo en equipo.
- Alumno 2
##Dante Escalona - Tema 3
## Tema investigado
La rama `main` en Git y buenas prácticas de trabajo colaborativo

## Definición
`main` es la rama principal de un proyecto en Git que contiene el código oficial, estable y listo para producción. Representa la versión final del software y sirve como referencia para todo el equipo de desarrollo.

## Respuestas
1. **¿Qué es main?**  
   Es la rama principal del proyecto. Representa el código oficial y listo para usar. Es como la versión final de un proyecto.

2. **¿Por qué no hacer cambios directos en main?**  
   Si se hacen cambios directos:
   - Puedes romper el proyecto sin avisar
   - Nadie revisa tu código
   - Es difícil corregir errores
   
   Para una mejor práctica:
   - Trabajas en una rama nueva (`feature/…`)
   - Abres un Pull Request
   - Los cambios se aprueban antes de unirse
   
   > **Regla de oro:** `main` no se edita, se alimenta de otras ramas.

3. **¿Por qué debe mantenerse estable?**  
   Mantener la rama `main` estable es crítico por:
   - **Despliegue continuo:** En muchos proyectos, cualquier cambio en `main` se despliega automáticamente. Si `main` tiene errores, la aplicación en línea se rompe para los usuarios.
   - **Base para otros desarrolladores:** Los compañeros crean sus ramas basándose en `main`. Si `main` está rota, todos trabajan sobre una base defectuosa.
   - **Confianza:** Una rama `main` estable garantiza que siempre hay una versión funcional del software, vital para pruebas de emergencia.

## Ejemplo
```bash
# ❌ Incorrecto: Cambios directos en main
git checkout main
# ... editar archivos ...
git commit -m "cambio directo"
git push origin main

# ✅ Correcto: Flujo con ramas y Pull Request
git checkout -b feature/nueva-funcionalidad
# ... trabajar en la funcionalidad ...
git add .
git commit -m "feat: agregar nueva funcionalidad"
git push origin feature/nueva-funcionalidad
# Luego: abrir Pull Request en GitHub/GitLab → revisión → merge a main
- Alumno 4
- Alumno 5
- Alumno 6
- Alumno 7
- Alumno 8

## Objetivo
Practicar branching, fork, pull request y merge.
