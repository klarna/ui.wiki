Because of the complexities of style overrides, the UI Components provide three strategies for style overrides:

- A [`className` prop](https://github.com/klarna/ui/wiki/How-to-support-a-custom-className), appended as the last class in the outermost HTML element.
- A [CSS class definition override](https://github.com/klarna/ui/wiki/How-to-make-a-component-styles-overridable), which allows consumers to completely redefine the contents of a particular CSS class.
- A set of [custom colors that are used as inline styles](https://github.com/klarna/ui/wiki/Customizable-components) (only for some components)