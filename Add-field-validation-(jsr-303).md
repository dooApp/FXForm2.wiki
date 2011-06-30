# Fields validation

FXForm uses the **JSR-303 Bean Validation API** for JavaBean validation. 

FXForm tries to load a [ValidatorFactory](http://jackson.codehaus.org/javadoc/bean-validation-api/1.0/javax/validation/ValidatorFactory.html) using the [Validation.buildDefaultValidatorFactory()](http://jackson.codehaus.org/javadoc/bean-validation-api/1.0/index.html?javax/validation/Validation.html). When the user edits the form, FXForm will check the edited field against the new input value. If some constraints are violated, they will be displayed to the user and **the model value won't be updated**.

# Defining constraints on JavaFX 2.0 properties

Until now no library implements constraints for JavaFX 2.0 properties such as [StringProperty](http://download.oracle.com/javafx/2.0/api/javafx/beans/property/StringProperty.html)or [IntegerProperty](http://download.oracle.com/javafx/2.0/api/javafx/beans/property/IntegerProperty.html).

However, you can easily use [Property-level constraints](http://docs.jboss.org/hibernate/stable/validator/reference/en-US/html/validator-usingvalidator.html#d0e301) for these fields.

Example:

    public class DemoObject {
    
        private StringProperty mail = new StringProperty();
    
        private IntegerProperty age = new IntegerProperty();
    
        @Email
        public String getMail() {
            return mail.get();
        }
    
        @Min(value = 5)
        public int getAge() {
            return age.get();
        }
    
    }