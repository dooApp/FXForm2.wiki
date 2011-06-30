# Excludes

You can exclude fields from the form by annotating theml with the **@NonVisual** annotation

    public class DemoObject {
    
        private StringProperty name = new StringProperty();
    
        @NonVisual
        private StringProperty shouldNotBeInTheForm = new StringProperty();
    
    }
