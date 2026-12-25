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
    ELSE IF choiceNumber is 1
        RETURN "paper"
    ELSE
        RETURN "scissors"
END FUNCTION

console.log(getComputerChoice())

## Human Choice

FUNCTION getHumanChoice
    
    ASK the player to enter "rock", "paper", or "scissors" 
    RETURN the player's choice

END FUNCTION

console.log(getHumanChoice())

## Declare players score variables

    SET humanScore TO 0
    SET computerScore TO 0

## Write logic to play a single round

FUNCTION playRound(humanChoice, computerChoice)
    
    CONVERT humanChoice TO lowercase
    CONVERT computerChoice TO lowercase
    
    IF humanChoice equals computerChoice
        DISPLAY "It's a tie! You both chose " + humanChoice

    ELSE IF (humanChoice is 'rock' AND computerChoice is 'scissors')
        OR (humanChoice is 'paper' AND computerChoice is 'rock')
        OR (humanChoice is 'scissors' AND computerChoice is 'paper')
        DISPLAY "You win! " + humanChoice + " beats " + computerChoice
        SET humanScore TO humanScore + 1

    ELSE
        DISPLAY "You lose! " + computerChoice + " beats " + humanChoice
        SET computerScore TO computerScore + 1
    
END FUNCTION


playRound(getHumanChoice(), getComputerChoice())


