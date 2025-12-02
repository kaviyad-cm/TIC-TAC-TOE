# TIC-TAC-TOE
<!DOCTYPE html>
<html>
<head>
<style>
  #board
  {
    display: grid;
    grid-template-columns: repeat(3, 80px);
    gap: 5px;
    margin: 20px;
  }
  .cell
  {
    width: 80px;
    height: 80px;
    font-size: 40px;
    text-align: center;
  }
</style>
</head>
<body>
<h2>XOX GAME</h2>
<p id="turn">Turn: X</p>
<div id="board"></div>
<button onclick="resetGame()">Reset</button>
<script>
let board = ["","","","","","","","",""];
let turn = "X";
let gameOver = false;
let container = document.getElementById("board");
for (let i=0; i<9; i++)
{
  let btn = document.createElement("button");
  btn.className = "cell";
  btn.onclick = () => play(i, btn);
  container.appendChild(btn);
}
function resetGame()
{
  board = ["","","","","","","","",""];
  turn = "X";
  gameOver = false;
  document.getElementById("turn").innerHTML = "Turn: X";
const cells = document.querySelectorAll(".cell");
  cells.forEach(cell => cell.innerHTML = "");
}
function play(i, btn)
{
  if (board[i] !== "" || gameOver) return;


  board[i] = turn;
  btn.innerHTML = turn;
if (checkWin()) {
    document.getElementById("turn").innerHTML = turn + " Wins!";
    gameOver = true;
    return;
  }
if (board.every(x => x !== ""))
 {
    document.getElementById("turn").innerHTML = "Draw!";
    gameOver = true;
    return;
  }
turn = turn === "X" ? "O" : "X";
  document.getElementById("turn").innerHTML = "Turn: " + turn;
}
function checkWin()
{
  const w = [
    [0,1,2],[3,4,5],[6,7,8],  
    [0,3,6],[1,4,7],[2,5,8],  
    [0,4,8],[2,4,6]            
  ];
  return w.some(([a,b,c]) =>
    board[a] && board[a] === board[b] && board[b] === board[c]
  );
 
}
</script>
</body>
</html>



