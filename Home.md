### Azure Function - Registration (**register-user-func**)

The register-user-func is a http triggered Azure function.  

The function allows a user to register on to the system.

The function saves the users details to the user db/table and places the users details onto the Service Bus (**sbns-microservices-order-system**) queues
**sbq-registered-user-customer** and **sbq-registered-user-customer-address**.  

&nbsp;  
 
![Register 2](https://github.com/user-attachments/assets/ef293340-43d0-46a4-8570-e640b4425823)

### Code

The code for **register-user-func** can be found at [code](https://github.com/HammerheadShark666/mos-register-az-function)