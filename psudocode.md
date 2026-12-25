# Rock Paper Scissors Game

Create the game that will be played entirely in the console. There will be no GUI yet.
The game will be played against the computer. A function will randomly return "rock", "paper" or "scissors".

## Computer's Choice
Create function  `getComputerChoice`.
`getComputerChoice` randomly `return` either "rock", "paper" or "scissors"
Test the function with `console.log`.

FUNCTION getComputerChoice
    SET choiceNumber TO getRandomInt(0, 2)

    IF choiceNumber is 0
        RETURN "rock"
    ELSE IF choiceNUmber is 1
        RETURN "paper"
    ELSE
        RETURN "scissors"
END FUNCTION

console.log(getComputerChoice())

## Human Choice

FUNCTION getHumanChoice
    ask the player to enter "rock", "paper", or "scissors"
    RETURN the player's choice
END FUNCTION

console.log(getHumanChoice())
