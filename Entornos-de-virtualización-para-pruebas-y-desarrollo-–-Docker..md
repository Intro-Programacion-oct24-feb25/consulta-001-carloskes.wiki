###  Entornos de virtualización para pruebas y desarrollo

La virtualización es una tecnología que permite crear servicios de TI útiles, con recursos que están tradicionalmente vinculados al hardware. Gracias a que distribuyes las funciones de una máquina física entre varios usuarios o entornos, posibilitas el uso de toda la capacidad de la máquina.

¿Cómo funciona la virtualización?
El software denominado hipervisor separa los recursos físicos de los entornos virtuales que los necesitan. Los hipervisores pueden controlar un sistema operativo (como una computadora portátil) o instalarse directamente en el hardware (como un servidor), que es la forma en que la mayoría de las empresas implementan la virtualización. Dividen los recursos físicos para que los entornos virtuales puedan usarlos.

# Docker:

¿Qué es Docker?
###  ![Docker_w_Linuksie](https://github.com/user-attachments/assets/a0ba8f39-eaca-4538-a9e8-495c5772341e)
Docker es un servicio de virtualización, que se puede desplegar en local o en la nube, que permite gestionar contenedores virtuales. Los contenedores son similares a máquinas virtuales, pero que comparten algunas capas comunes para aliviar el trabajo de host o del servidor que debe ejecutar todas ellas.

Cuando utilizas máquinas virtuales, sueles utilizar sistemas formados por varios componentes de software. En cambio, la virtualización de contenedores con Docker favorece los conjuntos de microservicios mal acoplados. Estos son adecuados para soluciones distribuidas en la nube que ofrecen un alto grado de modularidad y alta disponibilidad. Sin embargo, este tipo de sistemas se vuelven muy complejos rápidamente.

## ¿Cómo funciona Docker?
La tecnología Docker utiliza el kernel de Linux y sus funciones, como los grupos de control y los espacios de nombre, para dividir los procesos y ejecutarlos de manera independiente. El propósito de los contenedores es ejecutar varios procesos y aplicaciones por separado para que se pueda aprovechar mejor la infraestructura y, al mismo tiempo, conservar la seguridad que se obtendría con los sistemas individuales.

## ¿Qué son los contenedores?
El estándar de la industria hoy en día es usar máquinas virtuales (VM) para ejecutar aplicaciones de software. Las máquinas virtuales ejecutan aplicaciones dentro de un sistema operativo invitado, que se ejecuta en hardware virtual alimentado por el sistema operativo host del servidor.

### ¿Qué ventajas tiene usar Docker?
Docker simplifica enormemente arrancar aplicaciones pre-configuradas, gracias a que la comunidad ha dejado miles de servicios bien empaquetados en imágenes que fácilmente pueden ser arrancados en un PC normal, como una base de datos MySQL o una aplicación Java con Spring Boot. Con pocos conocimientos un usuario avanzado podrá empaquetar sus propias aplicaciones que podrá distribuir al resto de usuarios.


Bibliografía:

Red Hat. (20/01/2023). ¿Qué es Docker? Red Hat. https://www.redhat.com/es/topics/containers/what-is-docker#límites-de-docker

IONOS. (13/09/2023). ¿Qué es Docker? IONOS. https://www.ionos.com/es-us/digitalguide/servidores/know-how/que-es-docker/

Red Hat. (25/01/2023). ¿Qué es la virtualización? Red Hat. https://www.redhat.com/es/topics/virtualization/what-is-virtualization

Arteco Consulting. (n.d.). Tutorial Docker. Arteco Consulting. https://www.arteco-consulting.com/articulos/tutorial-docker/