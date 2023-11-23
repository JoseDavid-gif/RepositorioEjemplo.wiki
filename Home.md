Programación Funcional y Reactiva 
Trabajo de consulta

NOMBRE: JOSE DAVID CARAGUAY ARMIJOS

Higher Order Functions 

Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.

Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese 
método establece lo siguiente:

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/20e1376e-61bc-475c-8e00-41f210ab4155)




En donde:


x corresponde a: 

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/5100905b-a167-4ff5-8235-5edd46e64d0e)



Un ejemplo de aproximación es el siguiente:

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/8dc97459-5e0f-449e-b273-873e11b7f88f)



Utilizando los conceptos expuestos anteriormente debe: 
1. Crear una función con nombre (integracion) que use el método de Simpson para 
calcular el valor aproximado de cualquier función . Se recomienda analizar lo 
siguiente:
1. El tipo de dato que devolverá la función integración 


La función integración devolvera un tipo de dato double 

3. ¿Cuáles son los parámetros que recibe la función? 

los parámetros que recibe la función son f, a y b. F se refiere a la función, a se refiere al limite inferior y b se refiere al limite superior  

**FUNCION INTEGRACIÓN**

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/19ad6e9c-f262-4276-a7e2-a7137802e293)


2. Aproxima el valor de las siguientes integrales definidas usando la función 
integracion creada en el paso 1.

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/c6ec2dd6-1ec3-4e06-86f7-b8d579daa694)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/e53e81be-4a5a-408a-a3ba-ea3eb603a092)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/53a9d799-6ef3-4fac-9216-9d1a41fa81f9)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/15a5ce55-3cb5-4dc6-9112-4ad081855553)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/9ba7d96b-fe7f-4fea-adac-4e6fe280741e)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/90f78796-4d0e-41ed-acb0-96a2789a5c04)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/63f413c4-5a2f-44ab-9e21-3a7e19d6f8e7)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/8d4cb615-7c4f-4b9f-a0d8-590c49421e8f)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/0394c6a0-ac13-475c-bc24-26007072b645)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/f02f36a8-390b-4a0e-9e53-31c8b08e7527)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/53ff1a0d-bc4c-48e8-bca6-0b8b733ace4d)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/dbff2408-be02-47bf-802b-c58aabf4ef6b)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/24aaaf85-9555-4a92-ac6f-b172215fe3f4)

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/da4b569f-100b-4c20-981b-f122da5e27ea)


3. Calcula el error que se presenta en cada aproximación. 

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/14087352-7ba8-4173-8531-e443df90486a)
	 

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/13821841-5ea9-4cc8-851b-2c60748f4233)

El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido

![image](https://github.com/JoseDavid-gif/RepositorioEjemplo/assets/116086797/909d4d2e-de30-4952-8dbc-04fa84505299)

