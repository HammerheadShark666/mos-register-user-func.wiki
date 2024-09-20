### Azure Function - Registration (**mos-register-user-func**)

The **mos-register-user-func** is a http triggered Azure function.  

The function allows a user to register on to the system.

The function saves the users details to the user database/table and places the users details onto the Service Bus (**sbns-microservices-order-system**) queues **sbq-registered-user-customer** and **sbq-registered-user-customer-address**.  

&nbsp;  
 
![Register 2](https://github.com/user-attachments/assets/ef293340-43d0-46a4-8570-e640b4425823)

The Registration function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.

The workflow that carries out the CI/CD also executes unit tests and a Postman collection of tests on the deployed function.

### User Microservice Database Design

<img src="https://github.com/user-attachments/assets/0d5bb5c0-2e8f-4a68-8b4e-132208e24429" width="20%"/> 



### Code

The code for **mos-register-user-func** can be found at [code](https://github.com/HammerheadShark666/mos-register-user-func)