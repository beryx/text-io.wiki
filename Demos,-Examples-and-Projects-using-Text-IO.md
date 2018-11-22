Feel free to add your own demos, examples or projects that use Text-IO to this page.

## The Text-IO Demo
The demo included in the [release](https://github.com/beryx/text-io/releases/latest) is a collection of small applications illustrating the features of Text-IO.
By choosing the type of TextTerminal on which an application should be executed you can compare the behavior of different terminals.
You are also encouraged to change the configuration files and observe how your modifications affect the applications.

The demo contains the following applications:
- [UserDataCollector](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/UserDataCollector.java) - reading personal data. Shows the basic usage of Text-IO. Properties are initialized at start-up.
- [ECommerce](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/ECommerce.java) - placing an online order. Properties are dynamically changed at runtime using hard-coded values.
- [Cuboid](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/Cuboid.java) - computing the volume of a cuboid. Properties are dynamically changed at runtime using custom properties values.
- [Weather](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/Weather.java) - displaying weather data. Illustrates line resetting, moving to line start, bookmarking and resetting to a bookmark.
- [ShoppingList](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/ShoppingList.java) - creating a shopping list. Shows how to use read handlers to perform various actions.
- [ContactInfo](https://github.com/beryx/text-io/blob/master/text-io-demo/src/main/java/org/beryx/textio/demo/app/ContactInfo.java) - reading contact info. Shows how to use read handlers to allow going back to a previous field.

## Other Demos
- [text-io-web-example](http://text-io-web-example.beryx.org/releases/latest/) - shows how to integrate a WebTextTerminal into a web application
- [text-io-chart-demo](https://github.com/beryx-gist/text-io-chart-demo) - shows how to draw charts while using Text-IO.
- [text-io-multiterm](https://github.com/beryx-gist/text-io-multiterm) - shows how to start two SwingTextTerminals.
- [text-io-swing-handler](https://github.com/beryx-gist/text-io-swing-handler) - shows how to register handlers for the arrow keys in order to scroll through available choices and through previously entered values.
- [text-io-robot](https://github.com/beryx-gist/text-io-robot) - shows how to simulate keyboad input.

## Projects
- [BootHub](http://boothub.org) - a tool that helps software developers to bootstrap their projects by generating project skeletons based on various templates. By using Text-IO, it is able to offer both a command-line (CLI) and a web interface.
