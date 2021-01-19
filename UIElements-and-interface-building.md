# Why they exist
The goal of the UIElements is to unify the drawing of shapes and widgets while allowing for interface design that adapts to the window size.

The base principle is that All UIElements are built using other UIElements.

# How to use them
## Create a basic UIElement
For this section, we will create a simple element containing a button that increments a counter when clicked.

It will look like that:

![Counter element](./images/counter.png)

1. Create the element class

    ```ruby
        class Counter < UIElement
        end
    ```
    ___


2. Build a text and a button (and a background color)

    ```ruby
        class Counter < UIElement
            def build
                self.background_color = Gosu::Color::GRAY
                @sub_elements[:incr_text] = Text.new(@root, "0")
                @sub_elements[:incr_button] = Button.new(@root, "Click me!")
            end
        end
    ```
    As you see, to add a sub element you simply instanciate another UIElement inside of the @sub_elements Hash.

    All UIElements take @root as the first parameter (reference to the game window)

    For `Text` and `Button`, the second parameter is the text (lookup the element constructor for specific parameters).
    ___


3. Add constraints (positionning)

    Now we have to tell the elements where they are positionned and how big they should be.  
    ```ruby
        class Counter < UIElement
            def build
                self.background_color = Gosu::Color::GRAY
                @sub_elements[:incr_text] = Text.new(@root, "0"){
                    @rectangle.assign(width: 200, height: 100)
                }
                @sub_elements[:incr_button] = Button.new(@root, "Click me!"){
                    @rectangle.relative_to(x: 210).assign!(width: 200, height: 100)
                }
            end
        end
    ```
    @rectangle represents the parent dimensions, in this example the `Counter` dimensions.  
    - For the text, we want to keep the parent position so we are only assigning the width and height that we want.
    - For the button, we want to position it after the text so we add `210` to the parent `x` position with `relative_to`.

    The constraints are passed in a block to the constructor because they will be invoqued on every parent rectangle change. This itself is a shorthand for the `elem.constrain` method.
    ___


4. Click event

    To add a click event on a button, we have the `onclick` shorthand. But for this example we are going to use more generic `add_event` method.

    ```ruby
        class Counter < UIElement
            def build
                self.background_color = Gosu::Color::GRAY
                @sub_elements[:incr_text] = Text.new(@root, "0"){
                    @rectangle.assign(width: 200, height: 100)
                }
                @sub_elements[:incr_button] = Button.new(@root, "Click me!"){
                    @rectangle.relative_to(x: 210).assign!(width: 200, height: 100)
                }
                
                val = 0
                @sub_elements[:incr_button].add_event(:click) do
                    val += 1
                    @sub_elements[:incr_text].string = val
                end
            end
        end
    ```
## Make an element scrollable
To make an element scrollable, simply make it inherit from the `Scrollable` class instead of UIElement.
```ruby
    class RightMenu < Scrollable
    end
```
You can then choose the direction and if scroll button should be shown by defining those methods.
```ruby
    class RightMenu < Scrollable
        def vertical?
            true
        end
        def scroll_buttons?
            false
        end
    end
```
To allow the sub elements to move with the scroll, you need to use `@scroll_rect` instead of `@rectangle` when defining the sub elements constraints.

## Create a list of repeating elements
For this example we will build a list of products with a view button.

First you need to create the element that will be repeated.

The element must include the Listable module.

```ruby
class Product < UIElement
    include Listable
    def build
        @sub_elements[:name] = Text.new(@root, "..."){@rectangle.relative_to(width: -50)}
        @sub_elements[:view_btn] = Button.new(@root, "View"){@rectangle.relative_to(x: @rectangle.width - 50).assign!(width: 50)}
    end
end
```
Listable elements contraints are not fully defined by the parent, they are defined by the element itself by using the `list_constraint` method. Here our product is going to use the full list width but only 100px in height.
```ruby
class Product < UIElement
    include Listable
    def build
        @sub_elements[:name] = Text.new(@root, "..."){@rectangle.relative_to(width: -50)}
        @sub_elements[:view_btn] = Button.new(@root, "View"){@rectangle.relative_to(x: @rectangle.width - 50).assign!(width: 50)}
    end
    def list_constraint parent_rect
        Rectangle2.new(0, 0, parent_rect.width, 100)
    end
end
```
Next we will define what should happen when the data changes by using `update_data`
```ruby
class Product < UIElement
    include Listable
    def build
        @sub_elements[:name] = Text.new(@root, "..."){@rectangle.relative_to(width: -50)}
        @sub_elements[:view_btn] = Button.new(@root, "View"){@rectangle.relative_to(x: @rectangle.width - 50).assign!(width: 50)}
    end
    def update_data new_data
        @product_id = new_data[:id]
        @sub_elements[:name].string = new_data[:name]
    end
    def list_constraint parent_rect
        Rectangle2.new(0, 0, parent_rect.width, 100)
    end
end
```
> Note that `update_data` will only be called if the data changed and not on every data list update

Now we will create a list containing our products
```ruby
class ProductsPage < UIElement
    def build
        @sub_elements[:products_list] = List.new(@root, Product, direction: :vertical, spacing: 10, start_offset: 10)
        #set data for example
        @sub_elements[:products_list].data = [
            {id: 1, name: "Saucisse"},
            {id: 2, name: "Tomate"},
            {id: 3, name: "Ciseaux"},
        ]
    end
end
```
Result:

![Products list](./images/products_list.png)

# How do they work (technical)
## Rendering
The `render` method is called each frame on every UIElements recursively.  
The result of the `render` calls is an array containing the `Drawable` UIElements.  
The `draw` method is then called on each `Drawable` to actually draw on the screen.

## Constraints
Each UIElement stores the block passed in `contrain` as `@constraint`.  
When a layout change is triggered, for example when the window is resized, the `@constraint` block is called to get the new `@rectangle` of the element.  
The same is then done to all the sub elements recursively.  
`apply_constraints` is the method used to refresh the layout of a UIElement and its sub elements.