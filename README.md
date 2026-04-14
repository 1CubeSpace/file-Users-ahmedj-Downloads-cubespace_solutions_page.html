[cube_space_industries_3d copy.html](https://github.com/user-attachments/files/26647042/cube_space_industries_3d.copy.html)

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: transparent; }
.scene-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem 1rem 1rem;
  min-height: 520px;
  font-family: var(--font-sans);
}
.title-bar {
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--color-text-secondary);
  margin-bottom: 0.5rem;
}
.sector-name {
  font-size: 15px;
  font-weight: 500;
  color: var(--color-text-primary);
  margin-bottom: 1.5rem;
  min-height: 24px;
  text-align: center;
}
.scene {
  width: 260px;
  height: 260px;
  perspective: 700px;
  cursor: grab;
  user-select: none;
}
.scene:active { cursor: grabbing; }
.cube {
  width: 260px;
  height: 260px;
  position: relative;
  transform-style: preserve-3d;
  transform: rotateX(-20deg) rotateY(0deg);
  transition: transform 0.05s linear;
}
.face {
  position: absolute;
  width: 260px;
  height: 260px;
  border: 2px solid rgba(255,255,255,0.25);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 14px;
}
.face-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 10px;
}
.face-overlay {
  position: absolute;
  inset: 0;
  border-radius: 10px;
}
.face-label {
  position: relative;
  z-index: 2;
  font-size: 13px;
  font-weight: 500;
  color: #fff;
  text-shadow: 0 1px 4px rgba(0,0,0,0.7);
  line-height: 1.3;
}
.face-num {
  position: relative;
  z-index: 2;
  font-size: 10px;
  color: rgba(255,255,255,0.7);
  margin-bottom: 2px;
}
.front  { transform: translateZ(130px); }
.back   { transform: rotateY(180deg) translateZ(130px); }
.left   { transform: rotateY(-90deg) translateZ(130px); }
.right  { transform: rotateY(90deg) translateZ(130px); }
.top    { transform: rotateX(90deg) translateZ(130px); }
.bottom { transform: rotateX(-90deg) translateZ(130px); }

.controls {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 1.5rem;
}
.btn {
  background: var(--color-background-secondary);
  border: 0.5px solid var(--color-border-tertiary);
  border-radius: var(--border-radius-md);
  padding: 6px 14px;
  font-size: 13px;
  color: var(--color-text-primary);
  cursor: pointer;
}
.btn:hover { background: var(--color-background-tertiary); }
.btn.active {
  background: var(--color-background-info);
  color: var(--color-text-info);
  border-color: var(--color-border-info);
}
.counter {
  font-size: 13px;
  color: var(--color-text-secondary);
  min-width: 50px;
  text-align: center;
}
.dots {
  display: flex;
  gap: 5px;
  margin-top: 1rem;
  flex-wrap: wrap;
  justify-content: center;
  max-width: 320px;
}
.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--color-border-secondary);
  cursor: pointer;
  transition: background 0.2s;
}
.dot.active { background: var(--color-text-info, #185FA5); }
.hint { font-size: 11px; color: var(--color-text-tertiary); margin-top: 0.75rem; }
</style>

<div class="scene-wrapper">
  <div class="title-bar">Cube Space Industries</div>
  <div class="sector-name" id="sectorName">Data Centers</div>

  <div class="scene" id="scene">
    <div class="cube" id="cube">
      <div class="face front"  id="f0"></div>
      <div class="face back"   id="f1"></div>
      <div class="face right"  id="f2"></div>
      <div class="face left"   id="f3"></div>
      <div class="face top"    id="f4"></div>
      <div class="face bottom" id="f5"></div>
    </div>
  </div>

  <div class="dots" id="dots"></div>

  <div class="controls">
    <button class="btn" id="prevBtn">&#8592;</button>
    <span class="counter" id="counter">1 / 17</span>
    <button class="btn" id="nextBtn">&#8594;</button>
    <button class="btn active" id="autoBtn">Auto</button>
  </div>

  <div class="hint">اسحب المكعب لتدويره يدوياً</div>
</div>

<script>
const sectors = [
  { name: "Data Centers", color: "#0F3460", accent: "#16213E" },
  { name: "Government & Smart Cities", color: "#1B4332", accent: "#081C15" },
  { name: "Airports", color: "#03045E", accent: "#023E8A" },
  { name: "Education & Training", color: "#3A0CA3", accent: "#4361EE" },
  { name: "Healthcare & Biomedical", color: "#006466", accent: "#065A60" },
  { name: "Fitness & Wellness", color: "#155263", accent: "#05c46b" },
  { name: "Tourism & Culture", color: "#7B2D8B", accent: "#9B59B6" },
  { name: "Hospitality & Restaurants", color: "#7B3F00", accent: "#C8860A" },
  { name: "Retail & Commercial Spaces", color: "#1A1A2E", accent: "#E94560" },
  { name: "Residential & Real Estate", color: "#2C3E50", accent: "#4CA1AF" },
  { name: "Factories & Industrial", color: "#3D3D3D", accent: "#FF6B35" },
  { name: "Linear Infrastructure", color: "#1A3A3A", accent: "#2EC4B6" },
  { name: "Oil & Gas", color: "#2D1B00", accent: "#FF9A00" },
  { name: "Maritime & Ports", color: "#00214D", accent: "#0077B6" },
  { name: "Office & Mixed-Use", color: "#1C1C1C", accent: "#96C93D" },
  { name: "Automotive Showrooms", color: "#0D0D0D", accent: "#C0392B" },
  { name: "Cube Space Industries", color: "#0a0a1a", accent: "#4A90D9" },
];

const gradients = [
  "linear-gradient(135deg,#0F3460 0%,#16213E 100%)",
  "linear-gradient(135deg,#1B4332 0%,#40916C 100%)",
  "linear-gradient(135deg,#023E8A 0%,#0077B6 100%)",
  "linear-gradient(135deg,#3A0CA3 0%,#4CC9F0 100%)",
  "linear-gradient(135deg,#006466 0%,#1DB954 100%)",
  "linear-gradient(135deg,#155263 0%,#05c46b 100%)",
  "linear-gradient(135deg,#7B2D8B 0%,#E040FB 100%)",
  "linear-gradient(135deg,#7B3F00 0%,#F5A623 100%)",
  "linear-gradient(135deg,#1A1A2E 0%,#E94560 100%)",
  "linear-gradient(135deg,#2C3E50 0%,#4CA1AF 100%)",
  "linear-gradient(135deg,#3D3D3D 0%,#FF6B35 100%)",
  "linear-gradient(135deg,#1A3A3A 0%,#2EC4B6 100%)",
  "linear-gradient(135deg,#2D1B00 0%,#FF9A00 100%)",
  "linear-gradient(135deg,#00214D 0%,#0077B6 100%)",
  "linear-gradient(135deg,#1C1C1C 0%,#96C93D 100%)",
  "linear-gradient(135deg,#0D0D0D 0%,#C0392B 100%)",
  "linear-gradient(135deg,#0a0a1a 0%,#4A90D9 100%)",
];

const icons = ["🖥","🏛","✈️","🎓","🏥","💪","🏛","🍽","🛍","🏠","🏭","🛣","⛽","⚓","🏢","🚗","⬡"];

let currentGroup = 0;
let rotY = -30;
let rotX = -20;
let autoOn = true;
let autoTimer;
let dragging = false;
let lastX, lastY;

const cube = document.getElementById("cube");
const counter = document.getElementById("counter");
const sectorName = document.getElementById("sectorName");
const dotsEl = document.getElementById("dots");
const total = Math.ceil(sectors.length / 6);

function getGroupSectors(g) {
  return sectors.slice(g * 6, g * 6 + 6);
}

function renderFaces(g) {
  const group = getGroupSectors(g);
  for (let i = 0; i < 6; i++) {
    const face = document.getElementById("f" + i);
    const idx = g * 6 + i;
    const s = sectors[idx] || { name: "", color: "#111", accent: "#333" };
    const grad = gradients[idx] || gradients[0];
    face.innerHTML = `
      <div class="face-overlay" style="background:${grad};opacity:0.92;"></div>
      <div style="position:absolute;top:50%;left:50%;transform:translate(-50%,-60%);font-size:36px;opacity:0.35;">${icons[idx] || "⬡"}</div>
      <div class="face-num">${String(idx+1).padStart(2,"0")}</div>
      <div class="face-label">${s.name}</div>
    `;
  }
  const frontSector = sectors[g * 6];
  sectorName.textContent = frontSector ? frontSector.name : "";
  counter.textContent = `${g + 1} / ${total}`;
  renderDots();
}

function renderDots() {
  dotsEl.innerHTML = "";
  for (let i = 0; i < total; i++) {
    const d = document.createElement("div");
    d.className = "dot" + (i === currentGroup ? " active" : "");
    d.onclick = () => goTo(i);
    dotsEl.appendChild(d);
  }
}

function goTo(g) {
  currentGroup = ((g % total) + total) % total;
  renderFaces(currentGroup);
}

function updateCube() {
  cube.style.transform = `rotateX(${rotX}deg) rotateY(${rotY}deg)`;
}

document.getElementById("nextBtn").onclick = () => { goTo(currentGroup + 1); };
document.getElementById("prevBtn").onclick = () => { goTo(currentGroup - 1); };

const autoBtn = document.getElementById("autoBtn");
autoBtn.onclick = () => {
  autoOn = !autoOn;
  autoBtn.textContent = autoOn ? "Auto" : "Manual";
  autoBtn.classList.toggle("active", autoOn);
};

const scene = document.getElementById("scene");
scene.addEventListener("mousedown", e => { dragging = true; lastX = e.clientX; lastY = e.clientY; });
window.addEventListener("mousemove", e => {
  if (!dragging) return;
  rotY += (e.clientX - lastX) * 0.6;
  rotX -= (e.clientY - lastY) * 0.4;
  rotX = Math.max(-60, Math.min(60, rotX));
  lastX = e.clientX; lastY = e.clientY;
  updateCube();
  const frontIdx = Math.round(rotY / 90) % 6;
  const s = sectors[currentGroup * 6 + ((((frontIdx % 6) + 6) % 6))];
  if (s) sectorName.textContent = s.name;
});
window.addEventListener("mouseup", () => { dragging = false; });

scene.addEventListener("touchstart", e => {
  const t = e.touches[0];
  dragging = true; lastX = t.clientX; lastY = t.clientY;
}, { passive: true });
window.addEventListener("touchmove", e => {
  if (!dragging) return;
  const t = e.touches[0];
  rotY += (t.clientX - lastX) * 0.6;
  rotX -= (t.clientY - lastY) * 0.4;
  rotX = Math.max(-60, Math.min(60, rotX));
  lastX = t.clientX; lastY = t.clientY;
  updateCube();
}, { passive: true });
window.addEventListener("touchend", () => { dragging = false; });

let frame = 0;
function animate() {
  if (autoOn && !dragging) {
    rotY += 0.4;
    updateCube();
    const idx = ((Math.round(-rotY / 90) % 6) + 6) % 6;
    const s = sectors[currentGroup * 6 + idx];
    if (s) sectorName.textContent = s.name;
    frame++;
    if (frame % 420 === 0) goTo(currentGroup + 1);
  }
  requestAnimationFrame(animate);
}

renderFaces(0);
updateCube();
animate();
</script>
