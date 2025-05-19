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
### Data: 20/05/2025 
### Descrición:

Aplicación web responsiva, adaptada a todo tipo de dispositivos, cunha interface mellorada tanto a nivel visual como funcional. 
Con respecto ao primeiro prototipo, incorporáronse diversas funcionalidades novas que amplían a experiencia do usuario e melloran a súa interacción coa plataforma. 
Entre as melloras máis destacadas atópanse:

- Posibilidade de cambiar o contrasinal mediante un sistema de validación por correo electrónico.
- Inclusión dos termos e condicións da plataforma, que o usuario debe aceptar no proceso de rexistro.
- Rexistro e conteo de rachas en tarefas completadas, exercicio físico, alimentación e consumo de auga, promovendo a continuidade dos hábitos.
- Sistema de medallas que se desbloquean ao cumprir determinados obxectivos, incentivando o compromiso do usuario.
- Posibilidade de engadir plantillas de exercicios personalizadas e editar os exercicios incluídos en cada unha delas.
- Creación e edición de grupos de comidas, facilitando unha organización máis detallada da dieta.
- Xeración de gráficos personalizados que reflicten a cantidade diaria de macronutrintes inxeridos.
- Visualización de gráficos de progreso para o consumo diario de auga e calorías.


## Prototipo Final
### Data: 
### Descrición:

# Retos e Innovación

## Reto número 1

### Motivación

Este reto naceu co propósito de **aprender a crear e manexar APIs personalizadas**, un ámbito que non se abordou nas clases e que se considera esencial para reforzar as capacidades como desenvolvedor web. 
O obxectivo principal foi comprender como expor datos desde o backend para que poidan ser consumidos de forma correcta polo frontend, algo clave en proxectos reais.

### Descrición

O desafío consistiu no deseño e construción dunha **API REST personalizada** empregando Django e Django REST Framework, que permitise a xestión dos exercicios da aplicación (crear, consultar, actualizar e eliminar). 
Isto requiriu a adquisición de novos coñecementos en áreas como enrutado de API, serialización e permisos, así como a integración adecuada no frontend para que os datos se amosasen e actualizasen en tempo real.

---

## Reto número 2

### Motivación

Este reto tivo como obxectivo **aprender a utilizar o sistema de routing en Vue**, dado que nas prácticas realizadas ata o momento só se traballara con compoñentes básicos sen profundizar no enrutado. 
Considerouse imprescindible para construír aplicacións máis complexas e organizadas, nas que cada vista dispoña da súa propia ruta.

### Descrición

O reto consistiu na integración de **Vue Router** para dividir a aplicación en distintas vistas accesibles mediante rutas, como a páxina de exercicios, o historial ou a pantalla principal. 
Isto implicou comprender a configuración das rutas, o paso de parámetros e a navegación entre compoñentes, mantendo sempre o estado global da aplicación.

---

## Reto número 3

### Motivación

O obxectivo deste reto foi **aprender a xestionar o estado global da aplicación de maneira eficiente**, xa que ata o momento só se empregara comunicación directa entre compoñentes. 
Para iso, escolleuse implementar **Pinia**, a libraría oficial recomendada para a xestión do estado en proxectos Vue actuais.

### Descrición

O desafío consistiu en integrar Pinia para almacenar e compartir datos clave, como a información do usuario autenticado ou o estado da sesión, entre diferentes compoñentes da aplicación, evitando así o uso excesivo de props e facilitando unha xestión centralizada do estado.

---

## Reto número 4

### Motivación

Na formación recibida, só se traballou co servidor de desenvolvemento estándar de Django, o cal non admite funcionalidades asincrónicas como os WebSockets. 
Para implementar a parte en tempo real da aplicación, resultou necesario **aprender a configurar e utilizar un servidor ASGI real**, motivo polo que se optou por empregar **Uvicorn**.

### Descrición

Este reto consistiu en levantar a aplicación utilizando **Uvicorn** como servidor ASGI, permitindo así xestionar tanto peticións HTTP tradicionais como conexións WebSocket nun mesmo servidor. 
Grazas a esta implementación foi posible integrar funcións en tempo real e profundizar no funcionamento de servidores asincrónicos e na súa configuración práctica.

---

## Reto número 5

### Motivación

UpLife non dispoñía dun **sistema de recuperación de contrasinais**, polo que, se un usuario esquecía o seu, non tiña forma de acceder de novo á súa conta.  
Este reto tiña como obxectivo implementar unha solución segura e eficaz para permitir a recuperación de acceso.

### Descrición

Para iso, foi necesario investigar como **enviar correos electrónicos** aos usuarios incluíndo un **código aleatorio**, que permitise **restablecer o contrasinal** de forma segura e personalizada.

---

## Reto número 6

### Motivación

Para mellorar a comprensión e visualización do **progreso dos usuarios**, considerouse fundamental incorporar **gráficos personalizados** que mostrasen a información de forma clara e atractiva.

### Descrición

Este reto implicou aprender o funcionamento dos **gráficos SVG** e integralos na aplicación para representar datos como o consumo de auga, calorías e a evolución dos hábitos do usuario de maneira visual.

---

## Reto número 7

### Motivación

Para facer a experiencia máis motivadora e entretida, UpLife incorpora un **sistema de medallas** que premia o esforzo e a constancia dos usuarios.

### Descrición

O reto consistiu en implementar unha funcionalidade que **comproba automaticamente** se un usuario cumpre cos requisitos de cada medalla e, no seu caso, **asignarlla dinámicamente** á súa conta.
