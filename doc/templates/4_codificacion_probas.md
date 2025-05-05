# URL da páxina web

# Prototipos realizados

## Prototipo 1
### Data: 05/05/2025
### Descrición:

Web adaptada para ordenadores de todo tipo de pantallas, cunha interface intuitiva e funcionalidade completa. Permite ás persoas usuarias realizar varias accións clave:

- Engadir e programar tarefas.
- Engadir exercicios.
- Calcular os requirimentos de auga e enerxéticos segundo os datos introducidos polo usuario.
- Subir unha imaxe de perfil personalizada.
- Rexistro de novas contas.
- Inicio de sesión coas contas creadas.
- Xestión dos datos persoais da persoa logueada.

## Prototipo 2
### Data: 
### Descrición:

## Prototipo Final
### Data: 
### Descrición:

# Retos e Innovación

## Reto número 1
### Motivación
Quixen aprender a **crear e manexar APIs** personalizadas porque era un tema que non traballamos nas clases e consideraba fundamental para mellorar as miñas capacidades como desenvolvedor web. 
O obxectivo era entender como expor datos desde o backend para consumilos correctamente desde o frontend, algo esencial en proxectos reais.

### Descrición
O reto principal foi deseñar e construír unha **API REST** personalizada usando Django e Django REST Framework, que permitise xestionar exercicios da app (crear, consultar, actualizar e eliminar). 
Isto obrigoume a aprender conceptos novos como enrutado de API, serialización e permisos, e a integralo correctamente no frontend para que os datos se amosasen e actualizasen en tempo real. 

## Reto número 2
### Motivación
Propuxenme aprender a usar o **sistema de routing en Vue** porque nas prácticas habituais traballamos só con compoñentes básicos sen profundizar no enrutado. 
Parecíame imprescindible para construír aplicacións máis complexas e organizadas, nas que cada vista teña a súa propia ruta.

### Descrición
O reto foi integrar **Vue Router** para dividir a app en distintas vistas accesibles mediante rutas, como a páxina de exercicios, o historial ou a pantalla principal. Isto supuxo entender a configuración das rutas, o paso de parámetros e a navegación entre compoñentes mantendo o estado da aplicación. 

## Reto número 3
### Motivación
Quería aprender a xestionar o estado global da aplicación de maneira eficiente, xa que até o de agora só usara comunicación directa entre compoñentes.
Por iso propuxenme empregar **Pinia**, que é a libraría oficial recomendada para xestionar o estado en proxectos Vue actuais.

### Descrición
O reto foi integrar Pinia para almacenar e compartir datos clave, como a información do usuario logueado ou o estado de sesión, entre diferentes compoñentes da app sen ter que pasar props continuamente. 

## Reto número 4
### Motivación
Na clase só traballamos co servidor de desenvolvemento estándar de Django, que non permite traballar con funcionalidades asincrónicas como os WebSockets. 
Para levar a cabo a parte en tempo real da miña aplicación, quería aprender a configurar e usar un servidor ASGI real. 
Por iso decidín empregar **Uvicorn**, algo totalmente novo.

### Descrición
Este reto consistiu en levantar a miña aplicación usando **Uvicorn** como servidor ASGI, permitindo así xestionar peticións HTTP tradicionais e conexións WebSocket nun mesmo servidor. 
Isto non só fixo posible implementar funcións en tempo real, senón que tamén me permitiu afondar no funcionamento de servidores asincrónicos e na súa configuración práctica.
