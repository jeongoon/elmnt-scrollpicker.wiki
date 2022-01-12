# Version 2.x Main feature

Only low level picker module `BaseScrollPicker` is available under version 2.x.
and its main features are listed below.

## Use mouse scrolling

version 2.0 uses **natural mouse scrolling** (not drag-and-drop) on real viewport.
(from version 3.0, I would separate the element for view and the _element for control_ which will take scroll events)

the benefit of natural mouse scrolling is that swiping no mobile is also working.

## Support Horizontal / Vertical Scrolling

Sometimes horizontal scrolling(or swiping) picker is useful and this module will provide
basic functionality by changing the `pickerDirection` field when you initialise the state record.

## Support for different sizes of option element with Limitation

It is possible to you can put different size of element into the view.
However, the picker always put the selected option in the middle of view frame.

