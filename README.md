<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tic-Tac-Toe</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="game-container">
        <h1 class="title">Tic Tac Toe</h1>
        
        <div id="status" class="status">Player X's Turn</div>
        
        <div class="board" id="board">
            <div class="cell" data-index="0"></div>
            <div class="cell" data-index="1"></div>
            <div class="cell" data-index="2"></div>
            <div class="cell" data-index="3"></div>
            <div class="cell" data-index="4"></div>
            <div class="cell" data-index="5"></div>
            <div class="cell" data-index="6"></div>
            <div class="cell" data-index="7"></div>
            <div class="cell" data-index="8"></div>
        </div>

        <button id="restartBtn" class="restart-btn">Restart Game</button>
    </div>

    <script src="script.js"></script>
</body>
</html>





/ --- Elements ---
const statusDisplay = document.getElementById('status');
const cells = document.querySelectorAll('.cell');
const restartBtn = document.getElementById('restartBtn');

// --- Game State Variables ---
let gameActive = true;
let currentPlayer = "X";
let gameState = ["", "", "", "", "", "", "", "", ""];

// --- Winning Conditions (Row, Column, Diagonal) ---
const winningConditions = [
    [0, 1, 2], // Top row
    [3, 4, 5], // Middle row
    [6, 7, 8], // Bottom row
    [0, 3, 6], // Left col
    [1, 4, 7], // Middle col
    [2, 5, 8], // Right col
    [0, 4, 8], // Diagonal 1
    [2, 4, 6]  // Diagonal 2
];

// --- Messages ---
const winningMessage = () => `Player ${currentPlayer} Wins!`;
const drawMessage = () => `It's a Draw!`;
const currentPlayerTurn = () => `Player ${currentPlayer}'s Turn`;

statusDisplay.innerHTML = currentPlayerTurn();

// --- Event Listeners ---
cells.forEach(cell => cell.addEventListener('click', handleCellClick));
restartBtn.addEventListener('click', restartGame);

// --- Functions ---

function handleCellClick(clickedCellEvent) {
    const clickedCell = clickedCellEvent.target;
    
    // Get the index from the data-index attribute (string to integer)
    const clickedCellIndex = parseInt(clickedCell.getAttribute('data-index'));

    // Check if cell is already taken or game is over
    if (gameState[clickedCellIndex] !== "" || !gameActive) {
        return;
    }

    handleCellPlayed(clickedCell, clickedCellIndex);
    handleResultValidation();
}

function handleCellPlayed(clickedCell, clickedCellIndex) {
    // Update internal state
    gameState[clickedCellIndex] = currentPlayer;
    
    // Update UI
    clickedCell.innerText = currentPlayer;
    clickedCell.classList.add(currentPlayer.toLowerCase()); // Adds .x or .o class for coloring
    clickedCell.classList.add('taken'); // Used to disable hover effect in CSS
}

function handleResultValidation() {
    let roundWon = false;

    // Loop through all winning conditions
    for (let i = 0; i <= 7; i++) {
        const winCondition = winningConditions[i];
        let a = gameState[winCondition[0]];
        let b = gameState[winCondition[1]];
        let c = gameState[winCondition[2]];

        if (a === '' || b === '' || c === '') {
            continue;
        }
        if (a === b && b === c) {
            roundWon = true;
            break;
        }
    }

    if (roundWon) {
        statusDisplay.innerText = winningMessage();
        gameActive = false;
        return;
    }

    // Check for Draw (if no empty strings in gameState)
    let roundDraw = !gameState.includes("");
    if (roundDraw) {
        statusDisplay.innerText = drawMessage();
        gameActive = false;
        return;
    }

    // Continue Game
    handlePlayerChange();
}

function handlePlayerChange() {
    currentPlayer = currentPlayer === "X" ? "O" : "X";
    statusDisplay.innerText = currentPlayerTurn();
}

function restartGame() {
    gameActive = true;
    currentPlayer = "X";
    gameState = ["", "", "", "", "", "", "", "", ""];
    statusDisplay.innerText = currentPlayerTurn();
    
    // Clear UI
    cells.forEach(cell => {
        cell.innerText = "";
        cell.classList.remove('x', 'o', 'taken');
    });





* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #2c3e50; /* Dark background */
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    color: white;
}

.game-container {
    text-align: center;
    width: 320px;
}

.title {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

.status {
    font-size: 1.2rem;
    margin-bottom: 20px;
    height: 1.5rem; /* Reserve height prevents jumping */
}

/* --- The Board (3x3 Grid) --- */
.board {
    display: grid;
    grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
    gap: 5px; /* Spacing between cells */
    background-color: #ecf0f1; /* Color of the gap lines */
    border: 5px solid #ecf0f1;
    border-radius: 10px;
    margin-bottom: 20px;
}

.cell {
    background-color: #34495e; /* Dark blue cells */
    height: 100px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 3rem;
    font-weight: bold;
    cursor: pointer;
    transition: background 0.3s;
}

/* Hover effect for empty cells */
.cell:hover:not(.taken) {
    background-color: #3e5871;
}

/* Colors for X and O */
.cell.x { color: #e74c3c; } /* Red for X */
.cell.o { color: #f1c40f; } /* Yellow for O */

/* --- Restart Button --- */
.restart-btn {
    padding: 10px 20px;
    font-size: 1rem;
    background-color: #27ae60;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: transform 0.2s;
}

.restart-btn:hover {
    background-color: #2ecc71;
    transform: scale(1.05);
}# Tic-tac-toe
