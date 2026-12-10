# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM:
```
<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Canvas Drawing App</title>

<style>
* { box-sizing: border-box; }

body {
    margin: 0;
    min-height: 100vh;
    background: #f2f6fb;
    color: #18324b;
    font-family: "Segoe UI", Arial, sans-serif;
}

header {
    padding: 22px;
    background: #18324b;
    color: white;
    text-align: center;
}

header h1 { margin: 0; }
header p { margin: 7px 0 0; color: #c9d8e8; }

main {
    width: min(1100px, 96%);
    margin: 20px auto;
}

.toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    margin-bottom: 12px;
    padding: 12px;
    border: 1px solid #d8e1eb;
    border-radius: 10px;
    background: white;
}

button, label {
    min-height: 38px;
    padding: 8px 12px;
    border: 1px solid #d8e1eb;
    border-radius: 8px;
    background: white;
    color: #18324b;
    font: inherit;
}

button { cursor: pointer; }
button:hover { background: #edf4fb; }
button.active { background: #dcecff; border-color: #2868a8; }
button.primary { background: #2868a8; color: white; }
button.danger { background: #e35454; color: white; }

label {
    display: flex;
    align-items: center;
    gap: 7px;
    font-size: 14px;
}

input[type="color"] {
    width: 30px;
    height: 25px;
    padding: 0;
    border: 0;
    cursor: pointer;
}

input[type="range"] { width: 100px; }

.canvas-box {
    overflow: hidden;
    border: 1px solid #d8e1eb;
    border-radius: 10px;
    background: white;
}

.canvas-info {
    padding: 10px 14px;
    border-bottom: 1px solid #d8e1eb;
    color: #64748b;
    font-size: 13px;
}

canvas {
    display: block;
    width: 100%;
    height: auto;
    background: white;
    cursor: crosshair;
    touch-action: none;
}

footer {
    margin: 18px;
    color: #64748b;
    text-align: center;
    font-size: 13px;
}
</style>
</head>

<body>
<header>
    <h1>Canvas Drawing App</h1>
    <p>Choose a tool, pick a color, and draw.</p>
</header>

<main>
    <div class="toolbar">
        <button class="tool active" data-tool="pen">Pen</button>
        <button class="tool" data-tool="line">Line</button>
        <button class="tool" data-tool="circle">Circle</button>
        <button class="tool" data-tool="rectangle">Rectangle</button>
        <button class="tool" data-tool="eraser">Eraser</button>

        <label>
            Color
            <input id="color" type="color" value="#18324b">
        </label>

        <label>
            Width
            <input id="width" type="range" min="1" max="30" value="5">
            <span id="widthValue">5</span>
        </label>

        <button id="undo" disabled>Undo</button>
        <button id="redo" disabled>Redo</button>
        <button id="clear" class="danger">Clear Canvas</button>
        <button id="save" class="primary">Download PNG</button>
    </div>

    <div class="canvas-box">
        <div class="canvas-info" id="status">Tool: Pen</div>
        <canvas id="canvas" width="1000" height="600"></canvas>
    </div>
</main>

<footer>Created by N.M. Santhosh | Reg. No: 26006601</footer>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const colorInput = document.getElementById("color");
const widthInput = document.getElementById("width");
const widthValue = document.getElementById("widthValue");
const statusText = document.getElementById("status");
const undoButton = document.getElementById("undo");
const redoButton = document.getElementById("redo");

let tool = "pen";
let drawing = false;
let startPoint = null;
let lastPoint = null;
let savedCanvas = null;

const undoStack = [];
const redoStack = [];

ctx.lineCap = "round";
ctx.lineJoin = "round";

function pointFromEvent(event) {
    const rect = canvas.getBoundingClientRect();
    return {
        x: (event.clientX - rect.left) * canvas.width / rect.width,
        y: (event.clientY - rect.top) * canvas.height / rect.height
    };
}

function saveState() {
    undoStack.push(ctx.getImageData(0, 0, canvas.width, canvas.height));
    if (undoStack.length > 20) undoStack.shift();
    redoStack.length = 0;
    updateHistoryButtons();
}

function restoreState(image) {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.putImageData(image, 0, 0);
}

function updateHistoryButtons() {
    undoButton.disabled = undoStack.length <= 1;
    redoButton.disabled = redoStack.length === 0;
}

function drawSegment(from, to) {
    ctx.save();
    ctx.globalCompositeOperation = tool === "eraser"
        ? "destination-out"
        : "source-over";

    ctx.strokeStyle = colorInput.value;
    ctx.fillStyle = colorInput.value;
    ctx.lineWidth = tool === "eraser"
        ? Number(widthInput.value) * 3
        : Number(widthInput.value);

    ctx.beginPath();
    ctx.moveTo(from.x, from.y);
    ctx.lineTo(to.x, to.y);
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(to.x, to.y, ctx.lineWidth / 2, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
}

function drawShape(endPoint) {
    ctx.save();
    ctx.globalCompositeOperation = "source-over";
    ctx.strokeStyle = colorInput.value;
    ctx.lineWidth = Number(widthInput.value);
    ctx.beginPath();

    if (tool === "line") {
        ctx.moveTo(startPoint.x, startPoint.y);
        ctx.lineTo(endPoint.x, endPoint.y);
        ctx.stroke();
    } else if (tool === "rectangle") {
        ctx.strokeRect(
            startPoint.x,
            startPoint.y,
            endPoint.x - startPoint.x,
            endPoint.y - startPoint.y
        );
    } else if (tool === "circle") {
        const radius = Math.hypot(
            endPoint.x - startPoint.x,
            endPoint.y - startPoint.y
        );
        ctx.arc(startPoint.x, startPoint.y, radius, 0, Math.PI * 2);
        ctx.stroke();
    }

    ctx.restore();
}

function startDrawing(event) {
    if (event.button !== undefined && event.button !== 0) return;

    event.preventDefault();
    drawing = true;
    startPoint = pointFromEvent(event);
    lastPoint = startPoint;
    savedCanvas = ctx.getImageData(0, 0, canvas.width, canvas.height);
    canvas.setPointerCapture(event.pointerId);

    if (tool === "pen" || tool === "eraser") {
        drawSegment(startPoint, startPoint);
    }
}

function moveDrawing(event) {
    if (!drawing) return;

    event.preventDefault();
    const point = pointFromEvent(event);

    if (tool === "pen" || tool === "eraser") {
        drawSegment(lastPoint, point);
        lastPoint = point;
    } else {
        restoreState(savedCanvas);
        drawShape(point);
    }
}

function stopDrawing(event) {
    if (!drawing) return;

    const point = pointFromEvent(event);

    if (tool !== "pen" && tool !== "eraser") {
        restoreState(savedCanvas);
        drawShape(point);
    }

    drawing = false;
    startPoint = null;
    lastPoint = null;
    savedCanvas = null;
    saveState();
}

document.querySelectorAll(".tool").forEach(button => {
    button.addEventListener("click", () => {
        tool = button.dataset.tool;

        document.querySelectorAll(".tool").forEach(item => {
            item.classList.toggle("active", item === button);
        });

        statusText.textContent =
            "Tool: " + tool.charAt(0).toUpperCase() + tool.slice(1);
        canvas.style.cursor = tool === "eraser" ? "cell" : "crosshair";
    });
});

widthInput.addEventListener("input", () => {
    widthValue.textContent = widthInput.value;
});

canvas.addEventListener("pointerdown", startDrawing);
canvas.addEventListener("pointermove", moveDrawing);
canvas.addEventListener("pointerup", stopDrawing);
canvas.addEventListener("pointercancel", stopDrawing);

document.getElementById("clear").addEventListener("click", () => {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    saveState();
});

undoButton.addEventListener("click", () => {
    if (undoStack.length <= 1) return;

    redoStack.push(undoStack.pop());
    restoreState(undoStack[undoStack.length - 1]);
    updateHistoryButtons();
});

redoButton.addEventListener("click", () => {
    if (redoStack.length === 0) return;

    const nextState = redoStack.pop();
    undoStack.push(nextState);
    restoreState(nextState);
    updateHistoryButtons();
});

document.getElementById("save").addEventListener("click", () => {
    const imageCanvas = document.createElement("canvas");
    imageCanvas.width = canvas.width;
    imageCanvas.height = canvas.height;

    const imageContext = imageCanvas.getContext("2d");
    imageContext.fillStyle = "white";
    imageContext.fillRect(0, 0, imageCanvas.width, imageCanvas.height);
    imageContext.drawImage(canvas, 0, 0);

    imageCanvas.toBlob(blob => {
        if (!blob) return;

        const link = document.createElement("a");
        const url = URL.createObjectURL(blob);
        link.href = url;
        link.download = "my-drawing.png";
        link.click();
        URL.revokeObjectURL(url);
    }, "image/png");
});

saveState();
</script>
</body>
</html>
```


## OUTPUT
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/568a26a2-7dbd-4c8a-bdb2-670d8b6665f6" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
