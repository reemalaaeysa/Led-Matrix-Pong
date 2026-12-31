# 2-Player LED Matrix Table Tennis

A two-player table tennis (Pong) game designed in Logisim using only digital logic: no microcontroller and no code.

![Game view](images/game-view.png)

## The idea
An **8×8 LED matrix** is the table, seen from above.

- The **ball** is one lit LED that moves diagonally, one step per game-clock pulse.
- **Columns 1 and 8** are always lit as side walls. The ball bounces off them and plays inside columns 2–7.
- Each player has a **strip of 6 LEDs** (matching columns 2–7). Two adjacent lit LEDs form the **paddle**.
- **By default the two middle LEDs are lit** (columns 4 and 5). LEFT and RIGHT move the paddle one step at a time.
- Player 1 defends row 1 and Player 2 defends row 8.

When the ball reaches a goal row, the circuit checks whether the paddle covers its column. If it does, the ball bounces back. If not, the opponent scores and the ball restarts from the centre. The first player to **2 points** wins.

## Features
- Diagonal ball movement with wall and paddle bounces
- Independent LEFT/RIGHT paddle control, with stops at both ends
- Pressing LEFT and RIGHT together keeps the paddle still
- Automatic miss detection and scoring
- Two 7-segment score displays
- Game freezes when someone wins
- One reset button restores the scores, paddles and ball

## How it works
![Block diagram](images/block-diagram.png)

1. **Ball:** shift registers hold its row and column; two flip-flops remember whether it is going up or down and left or right.
2. **Paddles:** shift registers hold the two lit bits and shift them when a button is held.
3. **Collision:** gates compare the ball column with the paddle position on rows 1 and 8.
4. **Score:** a Moore finite state machine counts points and detects game over.
5. **Display:** the matrix alternates quickly between the ball and the walls, so both appear lit together.

![Ball path](images/ball-trajectory.png)

## Main parts and why they are used

| Part | Why it is used |
|---|---|
| 8×8 LED matrix | Shows the table, side walls and ball |
| 2 × 6 LEDs | Show the two paddles |
| 74HC194 universal shift register | Holds a position and shifts it either way, ideal for moving the ball and paddles |
| 74HC74 D flip-flop | Stores the ball direction |
| 74HC175 quad D flip-flop | Stores the score state |
| AND, OR, NOT gates | Movement control, collision detection and next-state logic |
| 74LS47 decoder | Converts each binary score to 7-segment signals |
| 7-segment displays | Show each player's score |
| Clocks (NE555 in a physical build) | A slow clock moves the game; a fast clock refreshes the matrix |
| Push buttons | LEFT and RIGHT for each player, plus reset |

## Score state machine
![Score FSM](images/score-fsm.png)

Each state is one score. A miss moves to the next state; winning states hold until reset.

## Run the simulation
1. Install **Logisim 2.7.1**.
2. Download this repository (**Code → Download ZIP**) and extract it.
3. In Logisim, choose **File → Open** and select `logisim/led-matrix-pong.circ`.
4. Double-click the **MAIN** circuit in the left panel.
5. Choose **Simulate → Tick Frequency → 1 KHz**. This gives a game speed of about 5 steps per second.
6. Enable **Simulate → Ticks Enabled** (Ctrl+K).
7. Select the **Poke tool** (hand icon).
8. Click and hold **RST** briefly, then release, to start from a clean state.
9. Click and hold a player's **LEFT** or **RIGHT** button to move that paddle.
10. Watch the ball, paddle LEDs and score displays. When the **GAME OVER** LED lights, press **RST** to play again.

### Tips
- A mouse can hold only one button at a time.
- If the ball moves too fast or too slowly, change the tick frequency.
- If nothing moves, check that ticks are enabled.
