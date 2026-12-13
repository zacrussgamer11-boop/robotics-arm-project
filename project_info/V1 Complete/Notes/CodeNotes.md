## Code Notes

## V0.1 - Sep 19 - 1.38AM - Finished
    Initial Hardware Validation. Legacy proof of concept. Code deprecated, removed, and nonexistent. Potentiometer moved a servo which triggered a LED to light.

## V1 - Current
    Final code is located in the V1 software folder
    Code acomplished what was needed.
    Remote button pressed -> IR receiver detects the signal -> Arduino recieves this command -> Command 96 or 97 is identified -> Servo angle changes (within a certain safe range) respectively -> Servo moves -> IR waits for next command
    