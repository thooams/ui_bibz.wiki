# Create a new component

You can fork gem to create your own components Ui Bibz **v2.0.0**.

## Rules

The component will be created in the part **Ux**.  
The file is called `lib/ui_bibz/ui/ux/`.  
The component must inherit the `component` element.  
The component must meet the convention of the component:  

```
  Component.new(content = nil, options = {}, html_options = {}, &block)
```

A component should contain:

* content
* options
* html_options

_! Important_  
The component must use the `render` method to generate Html code.

## Advices

Some methods are useful to add classes, options or data to html component:  

* component_html_classes (Array or String)
* compontent_html_data et add_html_data
* component_html_options (Hash)

If you want add default options to your component, you can overwrite this method:

* component_options (Hash)

To add some classes, you can overwrite private methods of the component such as:

* state (String)
* effect (String)
* status (String)

Your component is created, congratulations, you have to report in the file `lib/ui_bibz.rb` to autoload it.

## Test & doc

Once the component is created, you will need to test and document it.
An untested or undocumented component will not be accepted.  

After the creation and tests done on a component, you can add a method in the helper file to allow the user to call component more easier. The file called `lib/ui_bibz/ui_ux_helper.rb`.

## Others librairies

If the component needs javascript library or external stylesheets, the libraries will be inserted in the `vendor/assets/javascripts/` or `vendor/assets/stylesheets/`.  

You can create your css or javascript in folders `app/assets/javascripts` or `vendor/assets/stylesheets`.


## Component tree:
```
lib
|_ ui_bibz
  |_ ux
    |_ component_name.rb

# or

lib
|_ ui_bibz
  |_ ux
    |_ component_folders
      |_ component_name.rb
      |_ components
        |_ sub_component_1.rb
        |_ sub_component_2.rb
```
Folder names must be named in plural.

## Component in a future

If the created component has a high demand, it may be one of the component **Core** of the gem in a future.