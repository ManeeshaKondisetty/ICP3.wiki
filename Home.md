# Welcome to the ICP3 wiki!All about Java Script and Bootstrap!

## TASK-1
 This ICP demonstrates how to build a game using JavaScript along with HTML-CSS.\
Rock paper Scissors is not new to anyone!\
You could build a game and see who wins, _you or the computer or a tie!_\
I have used `Math.random()` function using javascript in order to randomly generate a number by the computer and then map it to either rock , paper or scissors.\
We can compare the user's pick with the randomly generated computer's pick and decide who gets a point!

```
computerPick = Math.random();
    if (computerPick < 0.34) {
        document.getElementById("compImg").src = "SrcImages/rock.png";
        computerSelection = "rock";

    } else if (computerPick < 0.67) {
        document.getElementById("compImg").src = "SrcImages/paper.png";
        computerSelection = "paper";
    } else {
        document.getElementById("compImg").src = "SrcImages/scissors.png";
        computerSelection = "scissors";
    }
```
After obtaining the computer's choice, we need user's choice as well. We can get the user's pick as follows,
```
    userSelection = window.event.target.id;
```

The output of the code is shown below:
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/SrcImages/RPS1.png)

Once the game starts...and it is tie!
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/SrcImages/RPS2.png)
When you win!
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/SrcImages/RPS3.png)
When the computer wins...
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/SrcImages/RPS4.png)

Source code HTML:[Source code](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/index.html)\
Source code CSS:[Source code](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/StylingRPS.css)\
Source code JavaScript:[Source code](https://github.com/ManeeshaKondisetty/ICP3/blob/main/RockPaperScissors/rps.js)


## TASK-2
In this task I have learnt about the implementation of bootstrap in order to style your HTML web page.
Bootstrap's grid is used in order to complete the task.Also how to make the web page responsive. \
I have used the `container-fluid` class in order to make the web page responsive. Another new learning is how to import new fonts for the web page.
Use @font-face class and define the new font which can be referred in a class to change the font contained by the corresponding class.\
Also explored on how to make the images resize according to the screen size.\
Below is the output of the project:
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/Web_Lesson3/InClassProgramming/RWD%20Task/input/SampleImages/RWD1.png)

When we minimize the screen, the output is as shown below:\
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/Web_Lesson3/InClassProgramming/RWD%20Task/input/SampleImages/rwd2.jpeg)\
![](https://github.com/ManeeshaKondisetty/ICP3/blob/main/Web_Lesson3/InClassProgramming/RWD%20Task/input/SampleImages/rwd3.jpeg)\
Source code-HTML:[Source code](https://github.com/ManeeshaKondisetty/ICP3/blob/main/Web_Lesson3/InClassProgramming/RWD%20Task/input/input.html)\
Source code-CSS:https://github.com/ManeeshaKondisetty/ICP3/blob/main/Web_Lesson3/InClassProgramming/RWD%20Task/input/css/bootstrap.css

