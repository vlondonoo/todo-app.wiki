# Plugin execution

**Run dockerfile**

1. From the terminal run the next command
 `sudo docker run -d -p 8081:8081 --name variamos-cm danielgara/variamoscomponentmanagement`.

2. The variaMosComponentManagment should be running in port 8081 or the one you define in the docker image, it can be tested by Openning the application in [port 8081](http://localhost:8081/test). There it should appear the **Ok** word which means the container is up and running.

![image](https://user-images.githubusercontent.com/31322102/125556912-5ef650f9-3bcd-4321-a1b2-247c439d4c6a.png)

# Variamos execution
* Go to VariaMos installed project folder then 
  1. Install the packages with `npm install` command
  2. Run the project as `npm run server`.

* Another way to check and run the variamos project is by visiting variaMos site [here](variamos.tk)

# Open website for variaMos installed local
- The variamos project should be running in the port 8080 or in the one is appearing in the terminal when the project is being executed

![image](https://user-images.githubusercontent.com/31322102/123575830-db0c9300-d797-11eb-8aa1-7cfb87f27588.png)


# Custom configuration
1. Go to VariaMos _config_ option
2. In the space definition  for _Custom Config_ , paste the next information:

<pre>
{
  "component": {
	"backendURL": "http://localhost:8081/",
	"backendPoolFolder": "component_pool",
	"backendDerivationFolder": "component_derived"
  }
}
</pre>

3. _Save_ the configuration then a pop-up appear saying _Config set successfully_

![recorded2](https://user-images.githubusercontent.com/31322102/124213946-102a2580-dab7-11eb-8d1d-721321808cfb.gif)



# Import the Project-to-do-list.json
the Project-to-do-list.json includes the diagrams about the variability and how they are going to fragmented by components models 
1. Select _Projects_ section
2. Click in _Choose File_ button
3. Select the _to-do-list.json_ file already downloaded

![recordedupload](https://user-images.githubusercontent.com/31322102/124216156-289c3f00-dabb-11eb-96c1-1a6f5f7a9d79.gif)

 # Check backend connection

1. Go to _ComponentModel_ section
2. Go to **Derivation** option
3. Select the option _Test Component Management Backend_
4 It should appear a pop up saying _backend connection is ok_ that means that backendURL is pointing to the VariaMosComponentManagement application.

![checkBackend](https://user-images.githubusercontent.com/31322102/124389711-fdc60c80-dcad-11eb-997d-f6eb9c07b375.gif)

# Save the model
1. Go to the _FeatureModel_ section
2. Select or unselect the components that are needed for the new product, there are some components that are mandatory because represent the base for the products which are BasicStruture and To-do.
3. Go to save button to keep the features selected
![selectProduct](https://user-images.githubusercontent.com/31322102/124390542-bccff700-dcb1-11eb-8837-55b75f5f802d.gif)

# Download components

In the main branch from this repository download the [_components.zip_](https://github.com/vlondonoo/todo-app/blob/main/components/components.zip) which has all the components of the project, and this is going to be used to generate the product.

# Upload the components

1. Go to the _componentModel_ section
2. Go to the _Derivation_ option
3. Select the option _Upload component pool (.zip) option_, there should be uploaded the compressed folder
4. Select any component
5. Select again the _Derivation_ option
6. Select the option _Show File Code_  this is a code verification, there should appear a pop-up with the fragmented code for that component

![uploadComponents](https://user-images.githubusercontent.com/31322102/124391150-d0c92800-dcb4-11eb-8cd8-379beb3ffba4.gif)

