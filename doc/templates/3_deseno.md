# Deseño

## Casos de uso
A aplicación UpLife ten moitas funcionalidades polo que o diagrama de casos de uso completo quedou moi extenso.
Esta sería unha imaxe da súa vista xeral.
![Vista xeral casos de uso UpLife](/doc/img/CasosUsoXeral.PNG)

Para simplificar a comprensión do diagrama decidín dividilo en funcionalidades.
Todas as funcionalidades requiren un inicio de sesión previo.

1. **Funcionalidades gratuitas**
    1. Rexistro de alimentos
        ![Casos de uso rexistro de alimentos](/doc/img/CasosUso1.PNG)

    2. Rexistro de alimentos e xestión de exercicios
        ![Casos de uso rexistro de alimentos e xestión de exercicios](/doc/img/CasosUso2.PNG)

    3. Cálculo de IMC, cambio de modo e xestión dos datos de usuario
        ![Casos de uso IMC, cambio de modo e xestión dos datos de usuario](/doc/img/CasosUso3.PNG)

2. **Funcionalidades premium**
    1. Rexistro de auga
        ![Casos de uso rexistro de auga](/doc/img/CasosUsoPremium1.PNG)

    2. Personalización grupo de comida
        ![Casos de uso personalización grupo de comida](/doc/img/CasosUsoPremium2.PNG)

    3. Plantillas de adestramento
        ![Casos de uso plantillas de adestramento](/doc/img/CasosUsoPremium3.PNG)
## Deseño de interface de usuarios
UpLife ten un gran número de pantallas polo que as separei en grupos do 1 ao 8 e as pantallas de rexistro e inicio de sesión.
Cando se accede a aplicación mostraráse a pantalla de rexistro , ca que se poderá acceder a de inicio de sesión.
Unha vez iniciada sesión o usuario accederá a pantalla 1.1, despois poderá ir a calquera pantalla, pois grazas a adición dunha navbar, poderase navegar entre todas as pantallas desde calquera vista.

Este sería un esquema xeral de todas as pantallas no **modo claro** da aplicación.
![Pantallas modo claro](/doc/img/PantallasVistaXeralClaro.PNG)

Este outro esquema correspondería ao **modo escuro** da aplicación.
![Pantallas modo escuro](/doc/img/PantallasVistaXeralEscuro.PNG)

## Diagrama de Bases de Datos
Aclaracións sobre o diagrama da base de datos:
* Os campos cun signo de interrogación ao final ("?") poden ser nulos ou non ter valor.
* Os campos cun símbolo dun copo de neve son únicos.
Este sería o resultado final.
![Esquema db UpLife](/doc/img/EsquemaBdUpLife.png)

