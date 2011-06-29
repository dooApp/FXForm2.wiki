**Stop coding forms: FXForm2 can do it for you!**

FXForm2 is a library providing dynamic JavaFX 2.0 form generation.

## Create your first form in 5 seconds:
  
    MyBean myBean = new MyBean(); // get an instance of the bean to be edited
    Node fxForm = new FXForm(myBean);  // create the FXForm node for your bean
    root.getChildren.add(fxForm);  // add it to your scene graph
    
That's it!

## What's next?
* [[Style your form with CSS]]
* [[i18n]]
* [[Add Tooltips]]
* [[Add field validation (JSR 303)]]
* [[Fields reordering and filtering]]