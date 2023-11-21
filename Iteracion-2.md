### Historias de usuario

|Id|Nombre|Resumen|Puntos de historia|
|---|---|---|-----|
| [HU02](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/issues?q=is%3Aissue+is%3Aopen+label%3AHU02) |Consultar la información detallada de un álbum|Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él|5|
| [HU04](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/issues?q=is%3Aissue+is%3Aopen+label%3AHU04) |Consultar la información detallada de un artista|Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él|5|
| [HU06](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/issues?q=is%3Aissue+is%3Aopen+label%3AHU06) |Consultar la información detallada de coleccionista|Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales|5| 

---
### Burdownchart

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:x:/g/personal/f_orozcob_uniandes_edu_co/ESD68AXyZ3ZDioUv7NUtdM4BZ9CjqhCeyqsPFrsyEEw5wQ?e=o4v1fU), podrá visualizar el burndown chart del proyecto, el cual refleja el cumplimiento de los objetivos establecidos. Ello dado lo siguiente:
- En el primer incremento, nos propusimos abordar 6 puntos de historia que equivalen a dos historias de usuario. No obstante, hemos logrado completar 9 puntos de historia, representado en el cierre de 3 historias de usuario relacionadas con las funcionalidades de listar.
- Durante el segundo incremento, nos planteamos alcanzar los 13 puntos de historia, pero hemos logrado concluir con 15 puntos de historia. Este logro marca la finalización de las historias de usuario asociadas tanto al listar como a los detalles.

![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/54864717/64b52f01-19bd-4dfd-b6bc-f4117bc0937f)

---
### Diseño arquitectonico
- [Arquitectura](ite-2-arquitectura)

---
### Estrategia de pruebas
- [Estrategía de pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/af_martinezc1_uniandes_edu_co/EV3dXzPonmxMngYT9F41XXsBzRMEIpbEr1pb9Muwogn3tg?e=gJhfSs)
- [Resultado pruebas y perfilamiento](https://uniandes-my.sharepoint.com/:b:/g/personal/af_martinezc1_uniandes_edu_co/ERKdGAqKKchCknbyTtyIA6IBF1JhDfyNcexp3FJVKgkG5Q?e=O8YQdM)

---
## Técnicas para buen manejo de recursos
### Micro-optimizaciones (Lint de Android)

El analizador Lint de Android Studio detectó varios errores, los cuales fueron abordados mediante la implementación de mejoras sugeridas, eliminando archivos no utilizados y reduciendo el Path de la imagen de los tracks. Cabe mencionar que, por el momento, hemos optado por omitir la revisión de los errores asociados con el RecyclerView, considerando que su corrección podría tener implicaciones en el correcto funcionamiento del aplicativo.

  ![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/19363a8f-fe9a-4ebe-a795-24dd6427bf7b)

Al final se solucionaron todos las mejoras que recomendó el analizador como se puede apreciar en la imagen
![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/f99129e1-a126-41b8-bcad-f0eeb11182a9)

*Nota:* Para mayor claridad sobre el error que hemos omitido, este está vinculado a la actualización de datos en los adapters de los RecyclerViews.
![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/3b40cb3a-7b96-4573-9882-dfb270dc704c)

### Hilos/co-rutinas
En relación con las corutinas, se han implementado en todas las solicitudes hacia la API con el objetivo de prevenir problemas de ANRs, como se puede ver en las imágenes de ejemplo.

| *java/com/example/myapplication/model/serviceAdapter/AlbumServiceAdapter.kt* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/a4bdcbfc-54c5-4fa5-9610-36b5772d056e)| 

| *java/com/example/myapplication/model/repository/AlbumRepository.kt* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/86d6d51a-9aaa-463f-9ac6-30c6d59b03d9)| 

| *java/com/example/myapplication/view/AlbumFragment.kt* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/57a4d1ea-4dad-4876-adf6-9174576e0aed)| 

### Reducción de memoria 
Se implementó una mejora en el almacenamiento en caché mediante el uso de Glide en todas las llamadas e importaciones de imágenes.
![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/08b0136b-f9bf-454f-9ac0-d2cf040ecc1e)

  
## Perfilamiento de las historias de usuario
### Perfilamiento sin optimizar

| *Pico más alto memoria* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/a0ba58b8-7963-4c30-a669-6997c95a2a7f)| 

| *Pico más alto CPU* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/10090752-c7a8-4edc-a414-81ec2e29ed93)| 

| *Pico más alto energía* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/9788dc37-8429-488f-ae0c-596af95be4d5)| 

### Perfilamiento con micro optimizaciones

| *Pico más alto memoria* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/73151854-d7dd-4e8d-abf0-fe82590d9ecb)| 

| *Pico más alto CPU* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/08965628-78f2-4c30-8ea8-dbe77aa3d139)| 

| *Pico más alto energía* |
|:--:| 
|![image](https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/124009412/463128ea-1b53-4f25-88d2-abe5ef9e2599)|
  
### Conclusiones
Tras la implementación de corutinas y la introducción del cache de Glide, observamos mejoras notables en los tres aspectos evaluados. En primer lugar, tanto los picos máximos de CPU como de memoria se sitúan por debajo de los niveles registrados en las pruebas previas a la optimización. Además, destacamos que el pico máximo de consumo de energía no se atribuye a la red, a diferencia de la versión no optimizada. Estos resultados indican de manera efectiva que las modificaciones realizadas han tenido un impacto positivo en el rendimiento del sistema.


---
### Apk instalación
- [Vinilos.apk](https://uniandes-my.sharepoint.com/:u:/g/personal/af_martinezc1_uniandes_edu_co/Eap4UrhoROFOlzV1WQIzeKsBbA0qMMzesKmNVKQSCguM_w?e=5oC3qg)

---
### Seguimiento y control
> - [Bitacora 06/11/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/f_orozcob_uniandes_edu_co/EXGzssarfNZEovYaPFjXHTwBgwBTom4GVRhke9qtIiHunA?e=OJGjGA)
> - [Bitacora 13/11/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/f_orozcob_uniandes_edu_co/EVDKd2mzGyhFh_Y4K0OW0rIB5dDYRKKgCVhpv2FJ1ZMBXg?e=Rwmzhk)


---
### Retrospectiva
- Estrella de mar
<img width="1063" alt="image" src="https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/54864717/62148eef-d570-4776-9763-d1abb4c1226b">

- Compromisos y acciones de mejora
<img width="1059" alt="image" src="https://github.com/MISO-App-Moviles/MISO_VINILOS_MOVIL/assets/54864717/2f6bd9b0-c806-408c-b672-8a2e78d0a56f">



