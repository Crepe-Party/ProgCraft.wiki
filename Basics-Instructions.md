# Standard

## comments

Comments start with `#`
```ruby
# This is a comments
```

## variable
```ruby
# Number
my_var_number = 12
# Text
my_var_text = "It's a text"

# Array
my_var_array = [value1, value2, value3, ...]
```

## if / elsif / else
```ruby
if condition
    # code
elsif condition
    # code
else
    # code
end
```

## for
```ruby
elements = ["M.Favre", "M.Chavey", "M.Carrel"]
for element in elements
    # code
end
```

## while
```ruby
while condition
    # code
end
# or 
begin
    # code
end while condition
```

## switch
```ruby
my_var_number = 12
case my_var_number
    when my_var_number <= 10
        # code
    when my_var_number > 10 && my_var_number < 15
        # code
    when my_var_number == 42
        # code
    else
        # cdoe
end
```

## function
```ruby
def myfunction(parameter1, parameter2)
    #code
end
# and call it
myfunction("parameter1", "parameter2")
```

# Bonus

## each
```ruby
elements = ["M.Favre", "M.Chavey", "M.Carrel"]
elements.each do |element|
    # code
end
```

## times
```ruby
# to execute a code 10 time
10.times do
    # code
end
```