# Giovanni-s-room-hang-man
room

<script>
"use strict";

const PHRASE = "GIOVANNI'S ROOM";
const LETTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("");

let guessedLetters = [];
let wrongGuesses = 0;
let videoLinks = {};
let guessHistory = [];
let selectedLetter = null;
let processing = false;

const $ = id => document.getElementById(id);

function gameWon() {
  return [...PHRASE]
    .filter(c => LETTERS.includes(c))
    .every(c => guessedLetters.includes(c));
}

function gameOver() {
  return wrongGuesses >= 6 || gameWon();
}

function render() {
  $("mistakes").textContent = `Mistakes: ${wrongGuesses} / 6`;
  $("remaining").textContent = `Letters left: ${26 - guessedLetters.length}`;

  const word = $("word");
  word.replaceChildren();

  [...PHRASE].forEach(letter => {
    if (letter === " ") {
      const space = document.createElement("span");
      space.className = "space";
      word.appendChild(space);
      return;
    }

    const slot = document.createElement("span");
    slot.className = "slot";

    if (guessedLetters.includes(letter)) {
      if (videoLinks[letter]) {
        const link = document.createElement("a");
        link.textContent = letter;
        link.href = videoLinks[letter];
        link.target = "_blank";
        link.rel = "noopener noreferrer";
        slot.appendChild(link);
      } else {
        slot.textContent = letter;
      }
    }

    word.appendChild(slot);
  });

  const keyboard = $("keyboard");
  keyboard.replaceChildren();

  LETTERS.forEach(letter => {
    const button = document.createElement("button");
    button.textContent = letter;
    button.type = "button";

    button.disabled =
      guessedLetters.includes(letter) ||
      processing ||
      gameOver();

    button.addEventListener("click", () => chooseLetter(letter));
    keyboard.appendChild(button);
  });

  const history = $("history");
  history.replaceChildren();

  if (guessHistory.length === 0) {
    history.textContent = "No guesses yet.";
  } else {
    [...guessHistory].reverse().forEach(item => {
      const row = document.createElement("div");
      row.textContent =
        `${item.name} guessed ${item.letter} — ${item.correct ? "Correct" : "Incorrect"}`;
      history.appendChild(row);
    });
  }

  if (gameWon()) {
    $("feedback").textContent = "You got it! The title is Giovanni's Room.";
  } else if (wrongGuesses >= 6) {
    $("feedback").textContent = "Game over! Press Restart to play again.";
  }
}

function chooseLetter(letter) {
  if (
    processing ||
    gameOver() ||
    selectedLetter !== null ||
    guessedLetters.includes(letter)
  ) return;

  selectedLetter = letter;

  $("chosenLetter").textContent = letter;
  $("guesser").value = "";
  $("guessPanel").style.display = "block";
  $("feedback").textContent =
    `You chose ${letter}. Enter the guesser's name.`;

  $("guesser").focus();
}

function submitGuess() {
  const name = $("guesser").value.trim();

  if (!name) {
    $("feedback").textContent = "Please enter a name first.";
    return;
  }

  if (selectedLetter === null || processing) return;

  const letter = selectedLetter;
  const correct = PHRASE.includes(letter);

  processing = true;
  guessedLetters.push(letter);

  if (!correct) wrongGuesses++;

  guessHistory.push({
    name: name,
    letter: letter,
    correct: correct
  });

  $("submitGuess").disabled = true;
  $("cancelGuess").disabled = true;

  $("feedback").textContent = correct
    ? `GOOD JOB, ${name}!`
    : `NOT QUITE, ${name}!`;

  render();

  // IMPORTANT FIX: unlock the keyboard after the result animation.
  setTimeout(() => {
    selectedLetter = null;
    processing = false;

    $("guessPanel").style.display = "none";
    $("submitGuess").disabled = false;
    $("cancelGuess").disabled = false;

    render();
    saveGameState();
  }, 800);
}

function cancelGuess() {
  if (processing) return;

  selectedLetter = null;
  $("guessPanel").style.display = "none";
  $("feedback").textContent = "Choose another letter.";

  render();
}

function saveGameState() {
  const state = {
    letters: guessedLetters,
    mistakes: wrongGuesses,
    videos: videoLinks,
    history: guessHistory
  };

  const encoded = btoa(
    unescape(encodeURIComponent(JSON.stringify(state)))
  )
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=+$/, "");

  window.history.replaceState(null, "", "#" + encoded);
}

function loadGameState() {
  if (!location.hash) return;

  try {
    let encoded = location.hash.slice(1)
      .replace(/-/g, "+")
      .replace(/_/g, "/");

    encoded += "=".repeat((4 - encoded.length % 4) % 4);

    const state = JSON.parse(
      decodeURIComponent(escape(atob(encoded)))
    );

    if (Array.isArray(state.letters))
      guessedLetters = state.letters.filter(c => LETTERS.includes(c));

    if (Number.isInteger(state.mistakes))
      wrongGuesses = Math.max(0, Math.min(6, state.mistakes));

    if (state.videos && typeof state.videos === "object")
      videoLinks = state.videos;

    if (Array.isArray(state.history))
      guessHistory = state.history;

  } catch (error) {
    console.warn("Could not load saved game.", error);
  }
}

function saveVideos() {
  const updated = {};

  LETTERS.forEach(letter => {
    const input = $("url-" + letter);
    if (!input) return;

    const value = input.value.trim();

    if (value) {
      try {
        const url = new URL(value);
        if (url.protocol === "https:" || url.protocol === "http:")
          updated[letter] = url.href;
      } catch (error) {}
    }
  });

  videoLinks = updated;
  render();
  saveGameState();

  if ($("saveMessage"))
    $("saveMessage").textContent = "Links saved!";
}

function restartGame() {
  guessedLetters = [];
  wrongGuesses = 0;
  guessHistory = [];
  selectedLetter = null;
  processing = false;

  $("guessPanel").style.display = "none";
  $("submitGuess").disabled = false;
  $("cancelGuess").disabled = false;
  $("feedback").textContent = "Choose a letter to begin.";

  render();
  saveGameState();
}

function copyShareLink() {
  saveGameState();

  const url = location.href;

  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(url)
      .then(() => $("share").textContent = "Link copied!")
      .catch(() => window.prompt("Copy this link:", url));
  } else {
    window.prompt("Copy this link:", url);
  }
}

$("submitGuess").addEventListener("click", submitGuess);
$("cancelGuess").addEventListener("click", cancelGuess);

$("guesser").addEventListener("keydown", event => {
  if (event.key === "Enter") submitGuess();
});

$("restart").addEventListener("click", restartGame);
$("share").addEventListener("click", copyShareLink);
$("saveLinks").addEventListener("click", saveVideos);

loadGameState();
render();
</script>
