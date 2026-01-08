# Karate PetStore Tests

Este proyecto utiliza Karate Framework para realizar pruebas automatizadas sobre la API
https://petstore.swagger.io/.

## 1. Prerequisitos
- Java JDK 17.0.12 (en el PATH)
- Apache Maven 3.9.1 (en el PATH)
- Visual Studio code 

## 2. Comandos de instalacion
Desde la carpeta del proyecto `karate-petstore`:
- `mvn clean install` (descarga dependencias del POM)

## 3. Instrucciones para ejecutar los test
1) Abrir una terminal en la carpeta `karate-petstore`.
2) Ejecutar: `mvn test`.
3) Revisar reportes en `karate-petstore/target/karate-reports`. 
4) Revisar el html llamado TestPet

## 4. Informacion adicional
- Feature principal: `src/test/resources/TestPet.feature`.
- Datos de entrada: `src/test/resources/data.json`.
- Escenarios cubiertos: crear mascota, buscar por ID, actualizar nombre y estatus a "sold", y buscar por estatus.

## 5. Ajustes aplicados para que compile y se replique en el reto tecnico
- El proyecto Maven esta dentro de la carpeta `karate-petstore`; los comandos deben ejecutarse desde ahi para que se encuentre el `pom.xml`.
- Se usa JUnit 5 con Karate (`karate-junit5`) en el `pom.xml`, por eso el runner es `src/test/java/com/petstore/TestRunner.java`.
- El feature se ejecuta desde el classpath (`classpath:TestPet.feature`), por eso los archivos estan en `src/test/resources/`.
- La data externa se carga con `read('data.json')`, asi que el archivo debe mantenerse en `src/test/resources/`.
- Si se requiere evitar colisiones en PetStore, actualizar los IDs en `src/test/resources/data.json` y en los escenarios que usan IDs fijos.

## 6. Extensiones recomendadas en Visual Studio Code
- Karate
- Java Extension Pack
- Maven for Java
- Cucumber (Gherkin) Full Support
