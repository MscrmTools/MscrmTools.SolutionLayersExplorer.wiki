Welcome to the Solution Layers Explorer documentation

# Prerequisites

Loading unmanaged layer in the Dataverse API can be time consuming. Do not hesitate to raise the timeout of your XrmToolBox connection before using this tool.

![image](https://user-images.githubusercontent.com/10774317/196954202-31228e59-1029-44f8-ad4d-000599652371.png)


# Loading solutions

Use the button "Load solutions" to load managed solutions from the connected environment

![image](https://user-images.githubusercontent.com/10774317/196954464-6f53d504-9619-4809-9c1d-c02512fa71be.png)


You can use the filter textbox to find the appropriate solution

# Loading components

When selecting a solution, it is analyzed to determine the component types that belong to the solution

![image](https://user-images.githubusercontent.com/10774317/196954746-7cc1d9ed-c4d7-4a5d-a19a-5b6d3de7184d.png)


# Loading active layers

You can select a single component type or tick multiple ones, then click on the button "Load Active layers". Please note that the more components, the more time it will take to retrieve active layers. Please avoid to check all component types. Once found, each component type displays the number of active layers found. 

During the search, "..." are displayed

![image](https://user-images.githubusercontent.com/10774317/196955113-7d735d22-f68e-4539-8e08-9dcd3b44c946.png)

Then, the number of found active layers is displayed

![image](https://user-images.githubusercontent.com/10774317/196955317-37929392-f47d-4a4e-a755-96d2d6b45c16.png)


# See active layers

Select a component type with active layer(s) found. The items with active layer are displayed on the right.

![image](https://user-images.githubusercontent.com/10774317/196955810-41e1ec1a-5661-40b7-b453-7a536f216579.png)


# Check detail of an active layer 

When selecting an item with active layer, the right panel displays raw information about the layer
* Changed properties
* All properties
* Children (which can contains additionnal info, like privileges changed for a security role)

![image](https://user-images.githubusercontent.com/10774317/196956247-116ec1c2-f96e-4639-a2e1-e6292de86f4e.png)


I also added a Formatted Changes tab. Indeed, knowing which property has been changed does not tell you what is the change and if it needs to be replicated in development environment and/or if it can be removed safely from the connectd environment.

This tab contains some processed information if the component type is handled specificaly by this tool. 

You can also use two features useful to understand if the active layer can be removed safely or not:
* Comparing the content of the active layer of the connected environment with the content in another environment (the development environment, for example). It uses and requires the tool Advanced Component Comparer. If content are the same in both environments, it means that the change in connected environment has been replicated in the other environment. If a release occured in target environment, we can maybe assume the change has been released in a managed layer.

![image](https://user-images.githubusercontent.com/10774317/196956765-5229beee-a6df-4a18-8e7a-db7bdb4e2f4e.png)


* Comparing the content of the active layer with another layer (generally, the top one under the active one). In this situation, you can select two layers (1/2) and you will see the list of properties (3) for the selected item. Properties different between two layers are displayed in red. Select any property and a comparison control (4) will be displayed to help you determine what are the difference and if it needs to be replicated in DEV and be released before the active layer can be deleted safely.

![image](https://user-images.githubusercontent.com/10774317/196957070-de66b984-7ed8-45f2-a5c6-84de565ecee7.png)

By default, the tool displays the comparison control using all available space in XrmToolBox. You can use the button "Remove Full Screen" (5) to go back to normal display.

# Remove active layers

![image](https://user-images.githubusercontent.com/10774317/196958011-40c63bcf-b4d7-41cd-b785-380208d738f6.png)


Once you determine an active layer can be remove safely from the connected environment, you can select or check item(s) and click on :
* Remove Active layer(s) to remove selected active layer(s) (1)
* Add to removal list (2) to complete a queue of items to clean. Then you can click on the button "Remove X Active layer(s)" (3) on the top toolbar to clean all queued items.

