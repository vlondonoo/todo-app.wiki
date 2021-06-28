# Plugin execution

**Run dockerfile**
Go to VariaMosComponentManagement installed project folder and run the command to build the docker image
 `sudo docker run -d -p 8081:8081 --name variamos-cm danielgara/variamoscomponentmanagement`

# Variamos execution
Go to VariaMos installed project folder then 
- Install the packages with `npm install` command
- Run the project as `npm run server`

# Open web site
- the variaMosComponentManagment should be runnig in the port 8081 or the one you define in the docker image
- The variamos project should be running in the port 8080 or in the one is appering in the console when the project is being executed

![image](https://user-images.githubusercontent.com/31322102/123575830-db0c9300-d797-11eb-8aa1-7cfb87f27588.png)

# Import the Project-to-do-list.json
the Project-to-do-list.json includes the diagrams about the varibilty and how they are going to fragmented by components models 

![image](https://user-images.githubusercontent.com/31322102/123577292-2d9a7f00-d799-11eb-83fd-198dd0f5f202.png)

# Fragment code by components in variaMos

At this point, go to variaMos url and divide the code in components in the tab components model

![image](https://user-images.githubusercontent.com/31322102/123577423-69cddf80-d799-11eb-9c4a-be126d767466.png)

# Fragment the code base using fragOp approach
These are the files that we included in this project, and the folder represent each of the component into the model of variaMos struture, each component includes the following files whic represent the changes base on the system variabilities, which for this system are add and save images, and orderByTitle.

![image](https://user-images.githubusercontent.com/31322102/123577775-15772f80-d79a-11eb-82ab-e3769a4afff3.png)

![image](https://user-images.githubusercontent.com/31322102/123578218-f3ca7800-d79a-11eb-91aa-e199626b3ef3.png)

![image](https://user-images.githubusercontent.com/31322102/123578264-0e045600-d79b-11eb-870f-6fe6ed22d92b.png)

![image](https://user-images.githubusercontent.com/31322102/123578313-270d0700-d79b-11eb-8aac-19c5e5c17834.png)

![image](https://user-images.githubusercontent.com/31322102/123578348-4146e500-d79b-11eb-80b6-c8f050279578.png)

# Compress files
They need to be compresed in order to execute the derivation to get the project base on the variabily selected in the Feature model

# Upload the components
- Go to components model tab
- go to derivation tab
- select Upload component pool, there shoul be uploaded the compressed folder
- Verificate code, going to show file code select one of the components, there should appear the fragmentes code 

![image](https://user-images.githubusercontent.com/31322102/123579030-abac5500-d79c-11eb-8a84-a4a7a1679fe7.png)

# Selected model
 Go to feature model tab and select the components needed for the product
![image](https://user-images.githubusercontent.com/31322102/123579292-3e4cf400-d79d-11eb-8dbf-4137032b7868.png)

There are some components that are mandatory because represent the base for the products

# Execute derivation, clean comments and get the product

these options are available in the derivation tab, they allow to get the product with components selected

![image](https://user-images.githubusercontent.com/31322102/123579560-bfa48680-d79d-11eb-80c4-26dc3876e8bf.png)



