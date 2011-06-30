FXForm defines CSS classes and IDs for most form components, so that they can be easily styled:
![Anatomy of a form](http://dooapp.github.com/FXForm2/components.png)

## Global style
### Classes
The default FXForm skin defines the following classes
<table>
    <tr>
        <th>Class name</th>
        <th>Applied to</th>
    </tr>
    <tr>
        <td>form-label</td>
        <td>labels</td>
    </tr>
    <tr>
        <td>form-editor</td>
        <td>editors</td>
    </tr>
    <tr>
        <td>form-tooltip</td>
        <td>tooltips</td>
    </tr>
    <tr>
        <td>form-title</td>
        <td>the title of the form</td>
    </tr>
    <tr>
        <td>form-content-box</td>
        <td>the form background</td>
    </tr>
</table>
### Example

    .form-label {
        -fx-font-size: 20;
    }
    
    .form-editor {
        -fx-font-size: 20;
    }
    
    .form-title {
        -fx-font-size: 20;
        -fx-text-fill: dimgray;
    }
    
    .form-tooltip {
        -fx-font-size: 11;
        -fx-text-fill: gray;
    }
    
    .form-content-box {
        -fx-background-color : linear (0%,0%) to (0%,20%) stops (0%, rgba(225,225,225,1)) (100%, white);
        -fx-background-radius : 5, 5, 5, 5;
        -fx-border-color: linear (0%,0%) to (0%,20%) stops (0%, dimgray) (100%, white);
        -fx-border-radius: 5;
    }

 ## Local style