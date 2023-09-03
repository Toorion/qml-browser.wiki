# Styling in QML 

As opposed to HTML QML does not require the stylesheets we are used to. Stylesheets were a crutch to compensate for the main drawback of HTML - the lack of ability to reuse components. QML is free of this drawback, and as a result the work of styling components in QML is much easier! But how do you style your components in QML? Here is an example of how to do it simply and efficiently.

## Typical project with stylebook

### General styles (Styles.qml)

```
pragma Singleton
import QtQuick

QtObject {
    property int pixelSize: 20
    
    property color defaultTextColor: "black"
    
    property QtObject btn: QtObject {
        property int pixelSize: pixelSize
        property color activeColor: "#f6f6f6"
        property color activeHoverColor: "#d6d6d6"
        property color pressedColor: "#bbbbbb"
    }
}
```

### Button component (DefaultButton.qml)

```
import QtQuick.Controls

Button {
    font.pointSize: Styles.btn.pixelSize
    background: Rectangle {
        color: parent.down ? Styles.btn.ActivePressedColor :
            (parent.hovered ? Styles.btn.ActiveHoverColor : Styles.btn.ActiveColor)
    }
}

```


### Basic text block (TextBlock.qml)

```
import QtQuick

Text {

    property string content: "Unset"

    font.pixelSize: Styles.pixelSize
    color: Styles.defaultTextColor
    text: content
}
```

### Final page with components (index.qml)

```
TextBlock {
    content: "First text block content"
}

DefaultButton{}

TextBlock {
    content: "Second text block content"
}
```
