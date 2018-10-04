Web, Mobile and Cloud Computing - Lab 2

Team 6:
<hr>

**Name:** Avinash, Banala
**Class Id:** 2

**Name:** Pranoop, Mutha
**Class Id:** 19
<hr>
<hr>

**Objective 1:**

**Develop a Tic-Tac-Toe game with Angular JSSteps:**

1. Define an empty board (3 * 3) [It can be any m * m, but minimum 3 * 3]
1. Create 2 players [It can be any no of players but minimum 2]
1. Create recursive method(function)to fill the blocks until any of the players wins the game

**HTML File:**

<p>This is the HTML file for TicTacToe Game, where we display an drop down selection for the required grid. We have a Start New Game button for starting of a new game.</p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/html.png)
<br>
**Home Page:**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/empty%203.png)
<br>
<p> When we select the grid and click on "Start New Game" button, it selects the required grid matrix and starts a new game. For example, we select a 6*6 matrix, it looks like this. </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/empty%206.png)

<br>

**<p> The code for grid is as follows: </p>**

<p>So , the grid is basically a table with less border (almost no border on the outside). Whenever we increase the grid size, the size of the tables also increases, which is indirectly adding rows and columns to the table, which is being displayed in the below two images. </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/code%20for%20grid.png)

<br> 

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/grid%20formation.png)
<br>

<p> So, now the game starts and the two players "X" and "O" start their turn. In our code, we are starting the player 1 as "X" and the player 2 as "O". These keep on playing until either of the players occupy all the place either horizontally, vertically or diagonally which are the 3 conditions to be a winner. For that, we have written a fndecide function to evaluate the winner. The code is as below: </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/Winner%20found.png)
<br>
<p> Once you found, the winner, it displays an alert message showing the winner and the number of games he won. There is also a case of "Draw" if either of the winning conditions doesn't satisfy. The code for displaying the alert messages is below: </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/choosing%20the%20grid%20available.png) 

**Outputs:**

**"X" winning the game:**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/win%20x.png)

**"Draw Game:"**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/TicTacToe/draw.png)



