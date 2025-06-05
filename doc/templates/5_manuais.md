# Implantación

Este documento describe os pasos necesarios para instalar e executar localmente o proxecto **UpLife**, incluíndo os requisitos, a configuración de contedores, o frontend e consideracións para o desenvolvemento.

## Manual técnico de instalación do proxecto

## 1. Requisitos previos

Antes de instalar o proxecto, é necesario contar cos seguintes programas instalados no equipo:

- [Docker](https://www.docker.com/) e **Docker Compose**  
  Para a execución dos contedores do backend.

- [Node.js](https://nodejs.org/)  
  Requirido para executar o frontend desenvolto en Vue.js.

- [Python 3.9+](https://www.python.org/)  
  Utilizado no backend Django.

- [Visual Studio Code](https://code.visualstudio.com/) *(opcional)*  
  Editor recomendado para o desenvolvemento e depuración do código.

- [Git](https://git-scm.com/)  
  Para clonar o repositorio e xestionar o control de versións.

## 2. Clonar o repositorio de git

Desde a terminal do equipo executamos `git clone https://gitlab.iessanclemente.net/dawo/a22nicolasmr.git`.
Posteriormente imos a carpeta `cd UpLife_prototipo_final`.

## 3. Levantar os contedores Docker

Dentro de UpLife_prototipo_final, executar `cd UpLife_api ` para despois facer `docker compose up --build` para construir e levantar os contedores.

## 4. Instalar e iniciar Vue

Dentro da carpeta UpLife_api facer `cd ..` para despois executar `cd UpLife_Vue`.
Unha vez dentro da carpeta `npm install` e para desplegalo `npm run dev`.

Cando teñamos Vue instalado podemos facer simplemente `npm run dev:full` para desplegar os contedores Docker e Vue ao mesmo tempo.

## Melloras futuras

Posibles melloras a incorporar no futuro:

- Adición de intelixencia artificial que faga recomendacións de dietas e rutinas de exercicios en función do usuario.
- Incorporación de **estatísticas avanzadas** e informes do progreso por semana,mes e ano.
- Opción de **modo escuro** e personalización da interface gráfica.
- Implementación de **notificacións push en tempo real**.
- Recomendacións personalizadas para o usuario.
- Sincronización con smartwatch.
- Soporte multilingüe.
- Aplicación móbil.
