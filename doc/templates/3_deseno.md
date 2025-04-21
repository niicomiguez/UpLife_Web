# Deseño

## Casos de uso

A aplicación **UpLife** conta con moitas funcionalidades, polo que o diagrama completo de casos de uso resultou moi extenso.  
A continuación, móstrase unha imaxe coa súa vista xeral:

![Vista xeral casos de uso UpLife](/doc/img/CasosUsoXeral.PNG)

Para facilitar a comprensión do diagrama, decidín dividilo por funcionalidades.  
Todas elas requiren un inicio de sesión previo.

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

   2. Personalización do grupo de comida  
      ![Casos de uso personalización grupo de comida](/doc/img/CasosUsoPremium2.PNG)

   3. Plantillas de adestramento  
      ![Casos de uso plantillas de adestramento](/doc/img/CasosUsoPremium3.PNG)

## Deseño de interface de usuarios

UpLife conta cun gran número de pantallas, polo que as agrupei en grupos do 1 ao 8, xunto coas pantallas de rexistro e inicio de sesión.  
Ao acceder á aplicación, amosarase inicialmente a pantalla de rexistro, desde a cal tamén se poderá acceder á de inicio de sesión.

Unha vez iniciada a sesión, o usuario accederá á pantalla 1.1. A partir de aí poderá navegar libremente a calquera outra pantalla grazas á incorporación dunha **barra de navegación**, dispoñible en todas as vistas.

Este sería un esquema xeral de todas as pantallas no **modo claro** da aplicación:

![Pantallas modo claro](/doc/img/PantallasVistaXeralClaro.PNG)

Este outro esquema corresponde ao **modo escuro**:

![Pantallas modo escuro](/doc/img/PantallasVistaXeralEscuro.PNG)

En caso de querer visualizar as pantallas de forma mais **específica**:

https://www.figma.com/design/Jv5P8X7VR9xLlbcUsJ5yii/finalProject_design?node-id=0-1&m=dev&t=QCN9ciOBpN5ifYQO-1

## Diagrama de Bases de Datos

Aclaracións sobre o diagrama da base de datos:
* Os campos cun símbolo dunha chave e en negriña son as chaves primarias.
* Os campos cun signo de interrogación ao final ("?") poden ser nulos ou non ter valor.
* Os campos cun símbolo dun copo de neve son únicos.

Este sería o resultado final:

![Esquema db UpLife](/doc/img/EsquemaBdUpLife.png)
