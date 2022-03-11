
# Clean Architecture

![CleanArchitecture](https://user-images.githubusercontent.com/39583890/157987513-00313666-5107-463b-8309-0625d8a31e60.jpg)


The diagram with boxes shows a typical scenario for a web-based Java system using a database. The web server gathers input data from the user and hands it to the Controller on the upper left. The Controller packages that data into a plain old Java object and passes this object through the InputBoundary to the Usecaselnteractor. The UseCaseInteractor interprets that data and uses it to control the dance of the Entities. It calls DataAccessInterface to search by key fields. DataAccess (implementation of DataAccessInterface) will recover from storage and create a new Entity that will be returned to UseCaseInteractor. DataAccess implementation is part of the Framework circle so we can use propietary SQL to access storage. To add in database, use Case will create a new Entity that will be passed as parameter to the DataAccessInterface. The UseCaseInteractor after completion of the Entity - DataAccess dance, will gathers data from the Entities and constructs the outputData as another plain old Java object. The outputData is then passed through the OutputBoundary interface to the Presenter.

The job of the Presenter is to repackage the outputData into viewable form as the ViewModel, which is yet another plain old Java object. The ViewModel contains mostly Strings and flags that the View uses to display the data. Whereas the outputData may contain Date objects, the Presenter will load the ViewModel with corresponding Strings already formatted properly for the user. The same is true of Currency objects or any other business-related data. Button and Menultem names are placed in the ViewModel, as are flags that tell the View whether those Buttons and Menultems should be gray.
This leaves the View with almost nothing to do other than to move the data from the ViewModel into the HTML page.
Note the directions of the dependencies. All dependencies cross the boundary lines pointing inward, following the Dependency Rule.

