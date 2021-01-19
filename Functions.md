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

## turn_right

Call     : turn_right()  
Effect   : Rotate Robert to his right  
Input    : any  
Return   : any  

## turn_left

Call     : turn_left()  
Effect   : Rotate Robert to his left  
Input    : any  
Return   : any  

## turn_back

Call     : turn_back()  
Effect   : Rotate Robert around  
Input    : any  
Return   : any  

## gps_x

Call     : gps_x()  
Effect   : any  
Input    : any  
Return   : Robert's x position in `integer`  

## gps_y

Call     : gps_y()  
Effect   : any  
Input    : any  
Return   : Robert's y position in `integer`  

## is_clear_path

Call     : is_clear_path()  
Effect   : any  
Input    : any  
Return   : `true` if the square in front of Robert can be crossed, otherwise returns `false`  

## is_clear_right

Call     : is_clear_right()  
Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  

## is_clear_left

Call     : is_clear_left()  
Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  

## compass

Call     : compass()  
Effect   : any  
Input    : any  
Return   : obert's direction. Possible values are `north`, `south`, `west` or `east`  

# Functions for interractions

## ask

Call     : ask(`String`)  
Effect   : Robert ask a text to user by WhatsArbre  
Input    : `String`
Return   : any  

## ask_number

Call     : ask_number(`String`)  
Effect   : Robert ask a number to user by WhatsArbre  
Input    : `String`  
Return   : any  

## say

Call     : say(`String`)  
Effect   : Robert say something by WhatsArbre  
Input    : any  
Return   : `String`  

## detection

Call     : detection()  
Effect   : Return what is under Robert  
Input    : any  
Return   : `Object`  

## take

Call     : take()  
Effect   : Robert takes the object under him if there is one  
Input    : any  
Return   : any  

## drop

Call     : drop()  
Effect   : Robert drops the last object added to his inventory  
Input    : any  
Return   : any  