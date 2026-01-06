const puzzle = document.getElementById("puzzle");
const message = document.getElementById("message");

let pieces = [];

for (let y = 0; y < 4; y++) {
  for (let x = 0; x < 4; x++) {
    const div = document.createElement("div");
    div.className = "piece";
    div.style.backgroundPosition = `-${x * 100}px -${y * 100}px`;
    div.dataset.correct = y * 4 + x;
    pieces.push(div);
  }
}

// Shuffle
pieces.sort(() => Math.random() - 0.5);

// Add pieces
pieces.forEach(p => puzzle.appendChild(p));

// Simple check
puzzle.addEventListener("mouseup", () => {
  const current = [...puzzle.children].map(p => p.dataset.correct);
  const solved = current.every((v, i) => v == i);
  if (solved) message.classList.remove("hidden");
});
