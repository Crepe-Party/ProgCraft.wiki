# Create a custom instruction

To add a student-callable instruction, you must define a method in a file inside `/MyFunctions`

## Simple instruction
For this example we will create the `gps_x` which simply returns the x position on the map where robert is.
```ruby
def gps_x
    return @robert.position.x
end
```

To allow the step-by-step to actually stop on this instruction, we must call `mark_instruction` where we want the execution to wait.
```ruby
def gps_x
    mark_instruction
    return @robert.position.x
end
```

## Timed/async instruction
In this example, we are going to create a `jump` instruction so that robert can jump.
This time, we cannot simply call `mark_instruction` because the program would continue before the jump animation finishes.

If an instruction has to wait for a task to finish (for example an animation) to let the program resume, we need to use:
- `start_instruction` to notify the game that the instruction started
- `finish_instruction` to allow the program the resume.
- `wait_for_clearance` to freeze the execution until `finish_instruction` is called

```ruby
def jump
    start_instruction
    @root.animate(
        1.5,
        from: @robert.position.y,
        to: @robert.position.y - 0.5,
        timing_function: :bounce,
        on_progression: ->(progress){@robert.position.y = progress},
        on_finish: ->(){finish_instruction}
    )
    wait_for_clearance
end
```