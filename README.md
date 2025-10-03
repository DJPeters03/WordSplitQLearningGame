# Word-Split Agents Game

## Overview
This project implements **Word-Split**, a four-agent reinforcement learning game built in HTML/JavaScript. Agents manipulate a 30-character string, flipping between spaces and letters to form or disrupt words. Each action is scored, and agents adapt strategies using an ε-greedy bandit learning approach.

---

## 350-Character Description
Word-Split is a 4-agent reinforcement learning game on a 30-char string. Agents take turns flipping characters into spaces or letters, earning points from forming or breaking words. Uses ε-greedy bandit-style learning, step/auto modes, real-time logs, and scoring panels to visualize adaptive strategies.

---

## Gameplay
- **Environment:** 30-character alphanumeric string.  
- **Agents:** 4 independent learners take turns.  
- **Actions:**  
  - Flip a **letter → space** to split words (score = length of the resulting word segment).  
  - Flip a **space → random letter** to extend words (+1 point).  
- **Reward system:** Word formation and disruption directly influence scores.  
- **Exploration vs Exploitation:** Controlled with an adjustable ε slider.  

---

## Features
- **Four adaptive agents** playing in sequence.  
- **Scoring panel** shows agent scores in real time.  
- **Event log** records every action with rewards and context.  
- **Controls:**  
  - New String (reset the board).  
  - Step (advance one agent turn).  
  - Start/Stop auto play.  
  - Adjustable **speed** and **ε (exploration rate)**.  
- **Highlighted words** in the string for easy visualization.  

---

## How to Run
1. Open `WordSplit.html` in a modern browser.  
2. Use the controls to step or auto-play the game.  
3. Adjust exploration and speed parameters to see different agent behaviors.  
4. Watch the log and scoring panel as strategies evolve.  

---

## Educational Value
This game illustrates:  
- **Bandit learning** in a multi-agent competitive setting.  
- The **exploration vs exploitation** trade-off.  
- How simple reward systems can yield emergent strategies.  

---

## File
- `WordSplit.html` → Full interactive simulation with visualization and controls.  
