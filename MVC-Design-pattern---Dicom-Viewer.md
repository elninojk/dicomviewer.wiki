* MVC Pattern stands for Model-View-Controller Pattern. 
* Model      : represents an object or entity classes. It can also have logic to update controller if its data changes.
* View       : represents the visualization of the data that model contains.
* Controller : acts on both model and view. It controls the data flow into model object and updates the view whenever data 
               changes. It keeps view and model separate.
* We're planning to create a DicomViewerController, it will act as a interface between model and view.
* Model  classes are entity classes [PatientStudy, Image, Series, DCMParser].
* View classes are GUI classes.
