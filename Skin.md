# Skin

FXForm2 control can be customized by using skins. FXForm2 comes with some default skins: **Default** and **Inline**. You can also implement your own skin.

## Default skin

    fxForm.setSkin(FXFormSkinFactory.DEFAULT_FACTORY.createSkin(fxForm))

![Default skin](http://dooapp.github.com/FXForm2/fxform_default_skin.jpg)

## Inline skin

    fxForm.setSkin(FXFormSkinFactory.INLINE_FACTORY.createSkin(fxForm))

![Default skin](http://dooapp.github.com/FXForm2/fxform_inline_skin.jpg)

## Custom skins

To implement your own skin, extend the class [FXFormSkin](https://github.com/dooApp/FXForm2/blob/master/core/src/main/java/com/dooapp/fxform/view/FXFormSkin.java).

Basically, you have to override three methods:

`protected Node createRootNode()`

This method returns the Node used for the skin representing the whole form.

`protected void addControllers(List<ElementController> controllers)`

This method is called each time fields are added to the form. It's the right place to layout the nodes for the corresponding field in the root node created previously. Access the individual field nodes (label, editor, constraint and tooltip) by the matching `getLabel`, `getEditor`, `getTooltip`, `getConstraint` methods and put them at the place you want in your form.

`protected void removeControllers(List<ElementController> controllers)`

This method is called each time some fields should be removed from the form. Make sure you remove all nodes you added in the `addControllers` method for the concerned fields.

_Also have a look a the default implementations to see some skin examples: [DefaultSkin](https://github.com/dooApp/FXForm2/blob/master/core/src/main/java/com/dooapp/fxform/view/skin/DefaultSkin.java) and [InlineSkin](https://github.com/dooApp/FXForm2/blob/master/core/src/main/java/com/dooapp/fxform/view/skin/InlineSkin.java)_