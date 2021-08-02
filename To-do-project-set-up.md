In this section, we will learn how to set-up the to-do project, with the use of VariaMos and the VariaMosComponentManagement plugin.

# To-do project set-up
1. Open and run the VariaMos application over the browser.
2. Open and run the VariaMosComponentManagement project.
3. Go to VariaMos _config_ menu option.
4. Look for the _Custom Config_ textarea, and paste the next information:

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

Project-to-do-list.json file includes the SPL diagrams, used to derivate and manage the SPL products
1. Select _Projects_ in left side option
2. Click in _Choose File_ button
3. Select the _to-do-list.json_ file already downloaded

![recordedupload](https://user-images.githubusercontent.com/31322102/124216156-289c3f00-dabb-11eb-96c1-1a6f5f7a9d79.gif)

 # Check backend connection

1. Go to _ComponentModel_ left side option
2. Go to **Derivation** menu option
3. Select the option _Test Component Management Backend_
4. It should appear a pop up saying _backend connection is ok_ that means that backendURL is pointing to the VariaMosComponentManagement application.

![checkBackend](https://user-images.githubusercontent.com/31322102/124389711-fdc60c80-dcad-11eb-997d-f6eb9c07b375.gif)



