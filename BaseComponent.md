# INTRODUCTION:
The **BaseComponent** class represents a base component for additional GUI components. It is designed to be extended by other classes that implement more specific components. Key points of the BaseComponent class include:

## 1. Main properties:
* **container:** The component's container HTML element.

* **properties:** Component properties.

* **htmlSegment:** HTML segment of the component.

* **cssStyles:** Internal CSS styles of the component.

* **cssFileUrl:** URL of the component's external CSS file.

* **scriptUrls:** URL of external scripts loaded by the component.

* **childComponentsCollection:** Collection of child components.


## 2. Main Methods:
* **constructor**(properties = {}, cssFileUrl = null): Initialize the component properties.

* **initialize()**: Placeholder method to override to add initialization logic.

* **addEventListeners**(container): Placeholder method to override to add event listeners.

* **loadCss**(url): Upload an external CSS file.

* **loadScript**(url): Load an external script.

* **addChildComponent**(childComponent): Adds a child component.

* **removeChildComponent**(childComponent): Removes a child component and calls its dispose method.

* **render**(parentId): Render the component in the specified HTML container.

* **dispose**(): Removes the component from the DOM and cleans up associated resources.


## FUNCTIONALITIES
* **Initialization:** initialize is called at the beginning of the render method to allow component-specific configuration.

* **Loading CSS and Scripts:** loadCss and loadScript handle the loading of CSS files and external scripts respectively, using Promises to manage the completion of operations.

* **Child Component Management:** The addChildComponent and removeChildComponent methods handle adding and removing child components.

* **Rendering:** render handles the component's rendering logic, including loading CSS styles, adding them to the DOM, and configuring events.

* **Cleaning:** dispose removes the component and associated resources from the DOM, including CSS styles and scripts.
