# Content
- [Content](#content)
- [Functions for the movement](#functions-for-the-movement)
  - [walk_forward](#walk_forward)
  - [turn_right](#turn_right)
  - [turn_left](#turn_left)
  - [turn_back](#turn_back)
  - [gps_x](#gps_x)
  - [gps_y](#gps_y)
  - [is_clear_path](#is_clear_path)
  - [is_clear_right](#is_clear_right)
  - [is_clear_left](#is_clear_left)
  - [compass](#compass)
- [Functions for interractions](#functions-for-interractions)
  - [ask](#ask)
  - [ask_number](#ask_number)
  - [say](#say)
  - [detection](#detection)
  - [take](#take)
  - [drop](#drop)

# Functions for the movement

## walk_forward

Call     : walk_forward()  
Effect   : Move Robert one square in front of him  
Input    : any  
Return   : any  
Example  : Move robert by 4 squares
```ruby
walk_forward()
walk_forward()
walk_forward()
walk_forward()
``` 

## turn_right

Call     : turn_right()  
Effect   : Rotate Robert to his right  
Input    : any  
Return   : any  
```ruby
# Example : Turn around
turn_right()
turn_right()
```

## turn_left

Call     : turn_left()  
Effect   : Rotate Robert to his left  
Input    : any  
Return   : any  
Example  : Turn around
```ruby
turn_left()
turn_left()
```

## turn_back

Call     : turn_back()  
Effect   : Rotate Robert around  
Input    : any  
Return   : any  
Example  : Turn around if path is not clear in front
```ruby
if(is_clear_path() == false)
    turn_back()
end
```

## gps_x

Call     : gps_x()  
Effect   : any  
Input    : any  
Return   : Robert's x position in `integer`  
Example  : Say robert's position
```ruby
posx = gps_x()
say("Robert x position is : #{posx}")
```

## gps_y

Call     : gps_y()  
Effect   : any  
Input    : any  
Return   : Robert's y position in `integer`  
Example  : Say robert's position
```ruby
posy = gps_y()
say("Robert x position is : #{posy}")
```

## is_clear_path

Call     : is_clear_path()  
Effect   : any  
Input    : any  
Return   : `true` if the square in front of Robert can be crossed, otherwise returns `false`  
Example  : Move forward while path in front is clear
```ruby
while(is_clear_path() == true)
    walk_forward()
end
```

## is_clear_right

Call     : is_clear_right()  
Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  
Example  : Turn right if path is clear
```ruby
if(is_clear_right() == true)
    turn_right()
end
```

## is_clear_left

Call     : is_clear_left()  
Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  
Example  : Turn left if path is clear
```ruby
if(is_clear_left() == true)
    turn_left()
end
```

## compass

Call     : compass()  
Effect   : any  
Input    : any  
Return   : Robert's direction. Possible values are `north`, `south`, `west` or `east`  
Example  : Say Robert direction
```ruby
say("Robert look at #{compass()}")
```

# Functions for interractions

## ask

Call     : ask(`String`)  
Effect   : Robert ask a text to user by WhatsArbre  
Input    : `String`
Return   : any  
Example  : Robert ask and say your name
```ruby
firstname = ask(`What is your name ?`)
say("Hello #{firstname}")
```

## ask_number

Call     : ask_number(`String`)  
Effect   : Robert ask a number to user by WhatsArbre  
Input    : `String`  
Return   : any  
Example  : Robert ask how many step do you want that he does
```ruby
step = ask_number(`How many step do you want ?`)
while(step >= 0)
    walk_forward()
    step -= 1
end
```

## say

Call     : say(`String`)  
Effect   : Robert say something by WhatsArbre  
Input    : any  
Return   : `String`  
Example  : Robert greets you
```ruby
firstname = ask(`What is your name ?`)
say("Hello #{firstname}")
```

## detection

Call     : detection()  
Effect   : Return what is under Robert  
Input    : any  
Return   : `Object`  
Example  : Take if robert is on an apple 
```ruby
if(detection == "Apple")
    take()
end
```

## take

Call     : take()  
Effect   : Robert takes the object under him if there is one  
Input    : any  
Return   : any  
Example  : Take if robert is on an apple 
```ruby
if(detection == "Apple")
    take()
end
```

## drop

Call     : drop()  
Effect   : Robert drops the last object added to his inventory  
Input    : any  
Return   : any  
Example  : Drop a number of items asked by player
```ruby
count = ask_number(`How many object do you want drop ?`)
while(step >= 0)
    drop()
    walk_forward()
end
```