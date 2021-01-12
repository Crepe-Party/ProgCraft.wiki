# Content
- [Content](#content)
- [Functions for the movement](#functions-for-the-movement)
  - [<ins>walk_forward](#inswalk_forward)
  - [<ins>turn_right](#insturn_right)
  - [<ins>turn_left](#insturn_left)
  - [<ins>turn_back](#insturn_back)
  - [<ins>gps_x](#insgps_x)
  - [<ins>gps_y](#insgps_y)
  - [<ins>is_clear_path](#insis_clear_path)
  - [<ins>is_clear_right](#insis_clear_right)
  - [<ins>is_clear_left](#insis_clear_left)
  - [<ins>compass](#inscompass)
- [Functions for interractions](#functions-for-interractions)
  - [<ins>ask](#insask)
  - [<ins>ask_number](#insask_number)
  - [<ins>say](#inssay)
  - [<ins>detection](#insdetection)
  - [<ins>take](#instake)
  - [<ins>drop](#insdrop)
  - [<ins>count_object_on_map](#inscount_object_on_map)

# Functions for the movement

## <ins>walk_forward

Effect   : Move Robert one square in front of him  
Input    : any  
Return   : any  

## <ins>turn_right

Effect   : Rotate Robert to his right  
Input    : any  
Return   : any  

## <ins>turn_left

Effect   : Rotate Robert to his left  
Input    : any  
Return   : any  

## <ins>turn_back

Effect   : Rotate Robert around  
Input    : any  
Return   : any  

## <ins>gps_x

Effect   : any  
Input    : any  
Return   : Robert's x position in `integer`  

## <ins>gps_y

Effect   : any  
Input    : any  
Return   : Robert's y position in `integer`  

## <ins>is_clear_path

Effect   : any  
Input    : any  
Return   : `true` if the square in front of Robert can be crossed, otherwise returns `false`  

## <ins>is_clear_right

Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  

## <ins>is_clear_left

Effect   : any  
Input    : any  
Return   : `true` if the square in right of Robert can be crossed, otherwise returns `false`  

## <ins>compass

Effect   : any  
Input    : any  
Return   : obert's direction. Possible values are `north`, `south`, `west` or `east`  

# Functions for interractions

## <ins>ask

Effect   : Robert ask a text to user by WhatsArbre  
Input    : `Text`  
Return   : any  

## <ins>ask_number

Effect   : Robert ask a number to user by WhatsArbre  
Input    : `Number`  
Return   : any  

## <ins>say

Effect   : Robert say something by WhatsArbre  
Input    : any  
Return   : `Text`  

## <ins>detection

Effect   : Return what is under Robert  
Input    : any  
Return   : `Object`  

## <ins>take

Effect   : Robert takes the object under him if there is one  
Input    : any  
Return   : any  

## <ins>drop

Effect   : Robert drops the last object added to his inventory  
Input    : any  
Return   : any  

## <ins>count_object_on_map

Effect   : Counts the total number of objects on the map  
Input    : any  
Return   : `Number` of objects  