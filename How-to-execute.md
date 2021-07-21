This section deals with how to configure the VariaMos project settings and then build the project.

# Custom configuration
1. Open website for variaMos installed local
2. Go to VariaMos _config_ option
3. In the space definition  for _Custom Config_ , paste the next information:

The backendUrl should match the URL where the VariaMosComponentManagement project is running.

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
1. Select _Projects_ in left side option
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

