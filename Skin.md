# Skin

FXForm2 control can be customized by using skins. To implement your own skin, extend `FXFormSkin`.

FXForm2 comes with some default skins: Default and Inline

## Default skin

    fxForm.setSkin(FXFormSkinFactory.DEFAULT_FACTORY.createSkin(fxForm))

![Default skin](http://dooapp.github.com/FXForm2/fxform_default_skin.jpg)

## Inline skin

    fxForm.setSkin(FXFormSkinFactory.INLINE_FACTORY.createSkin(fxForm))

![Default skin](http://dooapp.github.com/FXForm2/fxform_inline_skin.jpg)