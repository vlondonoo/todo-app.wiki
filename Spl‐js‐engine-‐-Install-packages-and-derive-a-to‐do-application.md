In this section, we will derive a specific to-do application by using the _to-do_ project, and for that, it is necessary:

1. Download todo-app project [here](https://github.com/vlondonoo/todo-app) or clone the repository with the command  `git clone git@github.com:vlondonoo/todo-app.git` in the terminal.

![image](https://user-images.githubusercontent.com/31322102/144907242-5d0655c9-5c75-49dc-bde6-468b4fc53219.png) 

2. Unzip the project  and go to _todo-app\spl-js-engine_, then run `npm i` command to install the packages for the project

3. Go to the _product.json_ file, located in _spl-js-engine/ToDo/product.json_ , and modify the features array, filling with the desired variability; for this case, as shown in the picture is set the product with all features:  **Images** and **OrderByTitle**.

![image](https://user-images.githubusercontent.com/31322102/132140497-5a1bd9cd-6b0d-4c0f-a441-c3f38de5af54.png)

4. Verify that your node version is > v16.14.2 and _Go to todo-app/spl-js-engine/ToDo_ and in the terminal run the command `spl-js-engine --featureModel model.json \ --product product.json \ --config config.json \ --extra extra.js \ --code code \ --output output` to generate the to-do application.

The result in the terminal will be: **Product generated at output**,  which means a new folder called output was generated, and the structure looks like this:

![image](https://user-images.githubusercontent.com/31322102/142780159-80aeb005-e11e-4603-9ece-7ee94610c7a5.png)