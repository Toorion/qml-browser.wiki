# QmlBrowser quick-start 

## Hello world page

Sources:

```
import QtQuick

Item {
    property string title: 'Hello world page'
    property string favicon: 'favicon.ico'

    Text {
        text: "Hello world"
    }
}

```

- **import QtQuick** import the module will be used in this page

- **title** and **favicon** can be set as additional property to show custom title and favicon of your page

- **Text** example **QML** type can be used on page

Detailed information about QML modules and QML types you can found on QT Documentation: [All QML types](https://doc.qt.io/qt-6/qmltypes.html)



## Page with customized component and JavaScript libraries

As with regular QML, customised JavaScript components and libraries are allowed on **QMLBrowser** pages.

#### Custom Button (RedButton.qml)

```
// Simple squary red button
import QtQuick
import "MyScript.js" as MyScript

Rectangle {
    property int side: 100
    width: side; height: side
    color: "red"

    MouseArea {
        anchors.fill: parent
        onClicked: MyScript.click()
    }

```

#### JavaScript library (MyScript.js)

```
export function click()
{
    console.log("Button clicked!")
}
```


#### Page with custom button

```
import QtQuick

Item {
    property string title: 'Hello world page'
    property string favicon: 'favicon.ico'

    RedButton{}
}

```

Also, the **qmldir** file, which is placed in the root web directory of the project, is required to access additional components on the page

#### qmldir

```
MyScript 1.0 MyScript.js
RedButton RedButton.qml 
```