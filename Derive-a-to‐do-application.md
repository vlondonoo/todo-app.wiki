In this section, we will learn how to derive a specific to-do application, by using the to-do project.

The next items are available in the _derivation_ menu, some of them will allow us to derive specific spl applications (products). We will explain the use of these elements in this section.

![image](https://user-images.githubusercontent.com/31322102/126471635-5f0e58d8-989e-46e5-b32f-d5532a351abb.png)

# Product configuration
1. Open the VariaMos application over the browser.
2. Select _Projects_ menu option.
3. Select the _to-do_ project.
4. Go to the _FeatureModel_ section.
5. Select or unselect the features that are needed for the new product, there are some components that are mandatory because represent the base for the products which are BasicStruture and To-do. In this example, we will select all the features without including the OrderByTitle feature, which means, we will derive a to-do application that includes everything, but none the OrderByTitle functionality (which allows to order the tasks by title).
6. Click the _save_ button (the first one in the buttons area) to save the selected features.
![selectProduct](https://user-images.githubusercontent.com/31322102/124390542-bccff700-dcb1-11eb-8837-55b75f5f802d.gif)

# Execute derivation
1. Go to _Derivation_ section
2. Select _Execute Derivation_ option
3. Confirm the execution by clicking on the _Confirm_ button

# Customize derivation
1. Go to _Derivation_ section
2. Select _Clean comments_ option
3 In the empty field write the file that is needed to delete the comments after derivation, in this is the package.json because this type of file doesn't allow comments and it will break the application if the comments are no deleted.
4. Confirm the action

![product2](https://user-images.githubusercontent.com/31322102/124483053-8a84cf00-dd6f-11eb-8ed4-5cf40832e48d.gif)

# Verify Derivation 
1. Go to _Derivation_ section
2. Select _Verify Derivation_ option
3. Select _next_ button
4. Customize the constants file, depending on the local MySQL credentials
5. Confirm the action

![custom](https://user-images.githubusercontent.com/31322102/126466543-1d7cd8a8-1aab-4f61-a3d9-1e1745fbb383.gif)

# Obtain product
This item is going to download the executed product to work on

1. Go to _Derivation_ section
2. Select _Obtain Product (.zip)_ option
3. Confirm the action


![image](https://user-images.githubusercontent.com/31322102/124483426-f109ed00-dd6f-11eb-9298-96ff97787e7c.png)



