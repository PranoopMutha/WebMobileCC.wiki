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

<hr>
<hr>

**Objective 2:**

<p>Create an application which will display the desired videos based on the keywords entered by the user in the search tab. </p>

<p> For this, we have used **YouTube API**. The API key generation is as follows: </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/Api%20key%20generation-Youtube.png)
<br>

**Code for calling API:**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/api%20key%20code.PNG)
<br>

<p> We designed the HTML page for youtube in such a way that , it has a search box and button called Search Videos for searching the videos with the key word.</p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/Html%20page%20for%20youtube.PNG)
<br>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/Youtube%20Main%20page.png)

<br>

**Handler Function:**

<p> What happens over here is, whenever we are calling the API, we store the results in a "$scope" variable. Simply as try and catch we use success function. If at all the API is returning any results, what we should do. Since we will be having multiple YouTube videos, and each video will be associated with an unique video id. We take that video id and push all the relevant results which we got from searching the key word in to an array and display that array in the html page using "ng-repeat" command and we use "ng-bind" for holding the values of the videos.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/handler%20function.PNG)

**Output:**

<p> When we searched with a key word called java script, we got the videos related to javascript, simply speaking the results which are being displayed are the videos which are trending </p>

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%202/Documentation/YouTube/Youtube%20Results.png)

**SOurce Code:**[Click here for source code](https://github.com/PranoopMutha/WebMobileCC/tree/master/Lab%20Assignments/Lab%202/Source)

**Youtube Link:** [Click here for video](https://youtu.be/pfsxYHEGwvY)

