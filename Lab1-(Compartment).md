# Compartment
A compartment is a logical container used to organized and isolate cloud resources. It is the primary way to achieve the segregation of services and resources in OCI.

***Note :-*** We can create only 6 nested compartments inside a compartment (excluding the root)

## How to create Comapartment
* Step 1- Login to the OCI Console
* Step 2 - Select burger menu
<img width="1909" height="826" alt="image" src="https://github.com/user-attachments/assets/63257b05-76b0-497a-a804-a2feb0f69c53" />

* Step 3- Select Identity & Security, and then under that, click Compartments. 
<img width="1909" height="843" alt="image" src="https://github.com/user-attachments/assets/d3440fab-d105-4ca6-a5a7-05f27ee24050" />

* Step 4- To create child app compartment go to root compartment inside that click on create compartment
<img width="1920" height="881" alt="image" src="https://github.com/user-attachments/assets/cbc428a9-1691-4b36-96f3-8bd0128e5117" />

* Step 5- To Create compartment, we have to provide the following details:
  * Name: Enter a unique name for the new compartment. This name must be unique within its parent compartment and can contain letters, numbers, periods, hyphens, and underscores.
  * Description: Enter a friendly description for the compartment.
  * Parent Compartment: Choose where this compartment will reside (often the root compartment for new applications).
  * Click Create Compartment to finalize the creation.
<img width="1898" height="890" alt="image" src="https://github.com/user-attachments/assets/567cf4e0-d999-4e9a-9dfd-82cdcc84aef1" />
<img width="1906" height="735" alt="image" src="https://github.com/user-attachments/assets/01d770db-4444-4e6d-a173-9ae3b448a9bd" />

* Step 6- When creating a service compartment, first navigate into the application compartment. From there, click Create Compartment. On the create compartment page, provide the name and description for the service(child)compartment, ensuring that the parent compartment is set to your application compartment.
<img width="1909" height="891" alt="image" src="https://github.com/user-attachments/assets/aed82169-4d1f-4d3b-ab4d-5d451462dbab" />

