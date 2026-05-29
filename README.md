
<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0"/>

<title>PDF Scene Explorer</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

<link rel="stylesheet" href="assets/css/style.css"/>

</head>

<body>

<div class="layout">

  <div class="left">

    <h3>Scenes</h3>

    <input type="file" id="fileInput" />

    <div id="sceneList"></div>

  </div>

  <div class="center">

    <h3>Reader</h3>

    <div id="sceneContent">Upload a PDF to begin</div>

  </div>

  <div class="right">

    <h3>Graph</h3>

    <canvas id="graph"></canvas>

  </div>

</div>

<script src="assets/js/sceneEngine.js"></script>

<script src="assets/js/graphEngine.js"></script>

<script src="assets/js/pdfLoader.js"></script>

<script src="assets/js/app.js"></script>

</body>

</html>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  height: 100vh;
}

.layout {
  display: flex;
  height: 100vh;
}

.left {
  width: 25%;
  border-right: 1px solid #ddd;
  overflow-y: auto;
  padding: 10px;
}

.center {
  width: 50%;
  padding: 10px;
  overflow-y: auto;
}

.right {
  width: 25%;
  border-left: 1px solid #ddd;
  padding: 10px;
}

.scene {
  padding: 10px;
  margin-bottom: 8px;
  border: 1px solid #ccc;
  cursor: pointer;
}

.scene.active {
  background: #eef;
}

canvas {
  width: 100%;
  height: 400px;
  border: 1px solid #ccc;
}
pdfjsLib.GlobalWorkerOptions.workerSrc =
  "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

async function loadPDF(file, callback) {
  const arrayBuffer = await file.arrayBuffer();
  const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;

  let text = "";

  for (let i = 1; i <= pdf.numPages; i++) {
    const page = await pdf.getPage(i);
    const content = await page.getTextContent();
    text += content.items.map(item => item.str).join(" ") + "\n";
  }

  callback(text);
}
function buildScenes(text) {
  const blocks = text
    .split(/\n+/)
    .map(t => t.trim())
    .filter(t => t.length > 20);

  let scenes = [];
  let current = [];

  const triggers = ["then", "later", "after", "suddenly", "meanwhile"];

  for (let line of blocks) {
    const breakScene =
      triggers.some(t => line.toLowerCase().includes(t)) ||
      line.length > 280;

    if (breakScene && current.length) {
      scenes.push(createScene(current.join(" ")));
      current = [];
    }

    current.push(line);
  }

  if (current.length) {
    scenes.push(createScene(current.join(" ")));
  }

  return scenes;
}

function createScene(text) {
  return {
    text,
    characters: extractNames(text),
    entities: extractEntities(text)
  };
}

function extractNames(text) {
  return [...new Set(
    (text.match(/\b[A-Z][a-z]{2,}\b/g) || [])
  )].slice(0, 6);
}

function extractEntities(text) {
  const keys = ["house", "city", "school", "temple", "station"];
  return keys.filter(k => text.toLowerCase().includes(k));
}
function buildGraph(scenes) {
  const nodes = {};
  const edges = [];

  scenes.forEach((scene, i) => {
    const id = "scene_" + i;
    nodes[id] = { type: "scene", label: id };

    scene.characters.forEach(c => {
      nodes[c] = nodes[c] || { type: "character", label: c };
      edges.push({ from: c, to: id });
    });

    scene.entities.forEach(e => {
      nodes[e] = nodes[e] || { type: "entity", label: e };
      edges.push({ from: id, to: e });
    });
  });

  return { nodes, edges };
}

function drawGraph(canvas, graph) {
  const ctx = canvas.getContext("2d");

  canvas.width = canvas.clientWidth;
  canvas.height = 400;

  ctx.clearRect(0, 0, canvas.width, canvas.height);

  const keys = Object.keys(graph.nodes);
  const pos = {};

  keys.forEach((k, i) => {
    pos[k] = {
      x: 50 + (i * 60) % (canvas.width - 100),
      y: 50 + Math.floor(i / 6) * 80
    };
  });

  graph.edges.forEach(e => {
    const a = pos[e.from];
    const b = pos[e.to];
    if (!a || !b) return;

    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.strokeStyle = "#aaa";
    ctx.stroke();
  });

  keys.forEach(k => {
    const p = pos[k];
    const node = graph.nodes[k];

    ctx.beginPath();
    ctx.arc(p.x, p.y, 8, 0, Math.PI * 2);

    ctx.fillStyle =
      node.type === "character" ? "orange" :
      node.type === "entity" ? "green" : "blue";

    ctx.fill();

    ctx.fillStyle = "black";
    ctx.font = "10px Arial";
    ctx.fillText(node.label, p.x + 10, p.y + 3);
  });
}
let scenes = [];
let graph = {};

const fileInput = document.getElementById("fileInput");
const sceneList = document.getElementById("sceneList");
const sceneContent = document.getElementById("sceneContent");
const canvas = document.getElementById("graph");

fileInput.addEventListener("change", async (e) => {
  const file = e.target.files[0];
  if (!file) return;

  loadPDF(file, (text) => {
    scenes = buildScenes(text);
    graph = buildGraph(scenes);

    renderScenes();
    drawGraph(canvas, graph);
  });
});

function renderScenes() {
  sceneList.innerHTML = "";

  scenes.forEach((s, i) => {
    const div = document.createElement("div");
    div.className = "scene";

    div.innerHTML = `
      <b>Scene ${i + 1}</b><br/>
      ${s.characters.join(", ")}<br/>
      ${s.entities.join(", ")}
    `;

    div.onclick = () => {
      document.querySelectorAll(".scene")
        .forEach(el => el.classList.remove("active"));

      div.classList.add("active");
      sceneContent.innerText = s.text;
    };

    sceneList.appendChild(div);
  });
}
# PDF Scene Explorer

A lightweight browser-based system that:

- Extracts text from PDFs
- Splits into narrative scenes
- Detects simple characters and entities
- Builds an interactive relationship graph

## Run locally
Just open `index.html`

## Deploy to GitHub Pages
1. Upload repo
2. Go to Settings → Pages
3. Select `main / root`
4. Deploy
