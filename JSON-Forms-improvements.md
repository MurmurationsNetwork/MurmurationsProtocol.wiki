Here's a list of things that can be improved in JSON Forms to make the user experience better:

### Multi-select inputs in open state

The default view of a multi-select input is closed, and if it is a required field you see a cryptic error indicator.

> ![Default state](https://user-images.githubusercontent.com/32190662/105468425-460ce780-5c97-11eb-9bc0-75264e14229f.png)

You have to click on the addition icon to see the input fields.

> ![Improved state](https://user-images.githubusercontent.com/32190662/105468499-56bd5d80-5c97-11eb-9583-00f22e939f53.png)

This second view should be the default, and the cryptic error indicator should either be removed or explained more clearly (perhaps only showing the "not fewer than 1 items" message once).

### Handle enumerated list labels in form UI

JSON Forms should recognize lists of labels mapped to enum fields and display those labels in place of the enum values in the drop-down lists.

See [this page](./enum-fields) for more details.
