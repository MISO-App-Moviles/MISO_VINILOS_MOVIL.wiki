## GitFlow base

A continuaciónn se referencia el flujo de trabajo que se trabajara para el curso.

### Repositorios
---

|Nombre   | Ubicación | Proposito   |
|---|---|---|
| MISO BACK  | [Url código Backend]() | Encontramos el proyecto backend cuyo código se encuentra en ...  |
| MISO_VINILOS_MOVIL  | [Url código Frontend](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL) | Encontramos el proyecto movil cuyo código se encuentra en kotling  |

  
### Ramas
---
  


Nombre de la Rama | Propósito
-- | --
main | Contiene el código en producción. Es la versión más estable y probada.
release/version | Prepara el código para una nueva versión. Se realizan pruebas finales y correcciones aquí.
develop | Rama principal de desarrollo. Las características se integran aquí antes de las versiones.
feature/nombre-feature | Desarrollo de características específicas. Se crean para cada nueva funcionalidad o mejora.
hotfix/nombre-hotfix | Corrige errores críticos en producción. Se ramifican desde master y se fusionan de nuevo allí.



### Flujo
---
![04 Hotfix branches](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo18/assets/124003160/d773065e-ba8b-4cc6-a83e-eaa841893f39)


  
### Acuerdos
---
  
Acuerdos del equipo para uso de los repositorios y ramas. se incluyen acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).


Acción | Quién | Cuándo | Dónde
-- | -- | -- | --
Crear rama feature/nombre-feature | Scrum developer | Al iniciar una característica | Local (repositorio local)
Trabajar en la característica | Scrum developer | Durante el desarrollo | Local (repositorio local)
Fusionar feature/nombre-feature a develop | Script actions | Después de la revisión y aprobación | Plataforma de control de versiones
Crear rama release/version | Script actions | Antes de una nueva liberación | Plataforma de control de versiones
Realizar pruebas y correcciones en release | Scrum developer | Durante la fase de liberación | Plataforma de control de versiones
Fusionar release/version a master y develop | Script actions | Después de la aprobación y pruebas | Plataforma de control de versiones
Documentación y comunicación de GitFlow | Scrum master de Proyecto / Scrum develop | Antes de iniciar el proyecto | Documentación compartida



