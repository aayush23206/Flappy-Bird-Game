# Flappy-Bird-Game
This project is made using html css and js.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flappy Bird Clone</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="gameContainer">
        <div id="score">0</div>
        <div id="bird"></div>
        
        <div id="startScreen">
            <h1>Flappy Bird</h1>
            <p>Click or press SPACE to flap<br>Avoid the pipes!</p>
            <button onclick="startGame()">Start Game</button>
        </div>

        <div id="gameOverScreen" class="hidden">
            <h1>Game Over!</h1>
            <div id="finalScore">Score: 0</div>
            <button onclick="restartGame()">Play Again</button>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
const gameContainer = document.getElementById('gameContainer');
const bird = document.getElementById('bird');
const scoreDisplay = document.getElementById('score');
const startScreen = document.getElementById('startScreen');
const gameOverScreen = document.getElementById('gameOverScreen');
const finalScoreDisplay = document.getElementById('finalScore');

let birdY = 250;
let birdVelocity = 0;
let gravity = 0.3;
let jumpStrength = -9;
let score = 0;
let gameActive = false;
let pipes = [];
let gameLoop;
let pipeSpawnTimer;
let frameCount = 0;

const PIPE_WIDTH = 60;
const PIPE_GAP = 180;
const PIPE_SPEED = 3.5;
const GAME_WIDTH = 400;
const GAME_HEIGHT = 600;
const BIRD_SIZE = 40;

function startGame() {
    startScreen.classList.add('hidden');
    gameActive = true;
    birdY = 250;
    birdVelocity = 0;
    score = 0;
    pipes = [];
    frameCount = 0;
    scoreDisplay.textContent = score;
    
    // Clear any existing pipes
    document.querySelectorAll('.pipe').forEach(p => p.remove());
    
    // Start game loop
    gameLoop = setInterval(update, 1000/60); // 60 FPS
    pipeSpawnTimer = setInterval(spawnPipe, 2000);
}

function restartGame() {
    gameOverScreen.classList.add('hidden');
    startGame();
}

function jump() {
    if (gameActive) {
        birdVelocity = jumpStrength;
        bird.style.transform = 'rotate(-20deg)';
        setTimeout(() => {
            if (gameActive) bird.style.transform = 'rotate(0deg)';
        }, 100);
    }
}

function spawnPipe() {
    if (!gameActive) return;

    const minHeight = 50;
    const maxHeight = GAME_HEIGHT - PIPE_GAP - 150;
    const topHeight = Math.random() * (maxHeight - minHeight) + minHeight;
    const bottomHeight = GAME_HEIGHT - topHeight - PIPE_GAP - 70;

    // Top pipe
    const topPipe = document.createElement('div');
    topPipe.className = 'pipe top';
    topPipe.style.height = topHeight + 'px';
    topPipe.style.left = GAME_WIDTH + 'px';
    topPipe.style.top = '0px';
    gameContainer.appendChild(topPipe);

    // Bottom pipe
    const bottomPipe = document.createElement('div');
    bottomPipe.className = 'pipe bottom';
    bottomPipe.style.height = bottomHeight + 'px';
    bottomPipe.style.left = GAME_WIDTH + 'px';
    bottomPipe.style.bottom = '0px';
    gameContainer.appendChild(bottomPipe);

    pipes.push({
        top: topPipe,
        bottom: bottomPipe,
        x: GAME_WIDTH,
        scored: false
    });
}

function update() {
    if (!gameActive) return;

    frameCount++;

    // Apply gravity
    birdVelocity += gravity;
    birdY += birdVelocity;

    // Rotate bird based on velocity
    const rotation = Math.min(Math.max(birdVelocity * 3, -30), 90);
    bird.style.transform = `rotate(${rotation}deg)`;

    // Update bird position
    bird.style.top = birdY + 'px';

    // Check ground and ceiling collision
    if (birdY > GAME_HEIGHT - BIRD_SIZE - 70 || birdY < 0) {
        endGame();
        return;
    }

    // Update pipes
    pipes = pipes.filter(pipe => {
        pipe.x -= PIPE_SPEED;
        pipe.top.style.left = pipe.x + 'px';
        pipe.bottom.style.left = pipe.x + 'px';

        // Check collision
        const birdLeft = 80;
        const birdRight = birdLeft + BIRD_SIZE;
        const birdTop = birdY;
        const birdBottom = birdY + BIRD_SIZE;

        const pipeLeft = pipe.x;
        const pipeRight = pipe.x + PIPE_WIDTH;
        const topPipeBottom = parseInt(pipe.top.style.height);
        const bottomPipeTop = GAME_HEIGHT - parseInt(pipe.bottom.style.height);

        if (birdRight > pipeLeft && birdLeft < pipeRight) {
            if (birdTop < topPipeBottom || birdBottom > bottomPipeTop) {
                endGame();
                return false;
            }
        }

        // Score point
        if (!pipe.scored && pipe.x + PIPE_WIDTH < birdLeft) {
            pipe.scored = true;
            score++;
            scoreDisplay.textContent = score;
        }

        // Remove off-screen pipes
        if (pipe.x < -PIPE_WIDTH) {
            pipe.top.remove();
            pipe.bottom.remove();
            return false;
        }

        return true;
    });
}

function endGame() {
    gameActive = false;
    clearInterval(gameLoop);
    clearInterval(pipeSpawnTimer);
    finalScoreDisplay.textContent = `Score: ${score}`;
    gameOverScreen.classList.remove('hidden');
}

// Event listeners
document.addEventListener('keydown', (e) => {
    if (e.code === 'Space') {
        e.preventDefault();
        jump();
    }
});

gameContainer.addEventListener('click', () => {
    if (gameActive) jump();
});

// Initialize bird position
bird.style.left = '80px';
bird.style.top = birdY + 'px';
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: linear-gradient(to bottom, #4ec0ca 0%, #87ceeb 100%);
    font-family: 'Arial', sans-serif;
}

#gameContainer {
    position: relative;
    width: 400px;
    height: 600px;
    background: linear-gradient(to bottom, #4ec0ca 0%, #87ceeb 70%, #ded895 70%, #ded895 100%);
    border: 4px solid #333;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

#bird {
    position: absolute;
    width: 40px;
    height: 40px;
    background: #ffd700;
    border-radius: 50%;
    border: 3px solid #ff8c00;
    transition: transform 0.1s;
}

#bird::before {
    content: '';
    position: absolute;
    width: 15px;
    height: 10px;
    background: #ff4500;
    right: -10px;
    top: 15px;
    border-radius: 0 5px 5px 0;
}

#bird::after {
    content: '';
    position: absolute;
    width: 8px;
    height: 8px;
    background: #000;
    border-radius: 50%;
    top: 12px;
    left: 25px;
}

.pipe {
    position: absolute;
    width: 60px;
    background: #4caf50;
    border: 3px solid #2e7d32;
    border-radius: 5px;
}

.pipe::before {
    content: '';
    position: absolute;
    width: 70px;
    height: 30px;
    background: #4caf50;
    border: 3px solid #2e7d32;
    border-radius: 5px;
    left: -8px;
}

.pipe.top::before {
    bottom: -3px;
}

.pipe.bottom::before {
    top: -3px;
}

#score {
    position: absolute;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 48px;
    font-weight: bold;
    color: white;
    text-shadow: 3px 3px 0 #000;
    z-index: 100;
}

#startScreen, #gameOverScreen {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.7);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 200;
    color: white;
}

#startScreen h1, #gameOverScreen h1 {
    font-size: 48px;
    margin-bottom: 20px;
    text-shadow: 3px 3px 0 #000;
}

#startScreen p, #gameOverScreen p {
    font-size: 20px;
    margin-bottom: 30px;
    text-align: center;
    padding: 0 20px;
}

button {
    padding: 15px 40px;
    font-size: 24px;
    background: #4caf50;
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    box-shadow: 0 5px 0 #2e7d32;
    transition: all 0.1s;
}

button:hover {
    background: #45a049;
}

button:active {
    box-shadow: 0 2px 0 #2e7d32;
    transform: translateY(3px);
}

#finalScore {
    font-size: 32px;
    margin-bottom: 20px;
    color: #ffd700;
}

.hidden {
    display: none !important;
}
