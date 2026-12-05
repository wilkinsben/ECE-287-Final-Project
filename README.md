# Brick Blaster – ECE 287 Final Project
**Ben Wilkins and Simon Lang** · Miami University · Fall 2026

A brick-breaker game built entirely in Verilog on the DE1-SoC FPGA board, displayed on a VGA monitor at 640x480, 60 frames per second. It has 3 levels, unbreakable steel bricks, lives, and a score on the HEX displays.

📄 **Full report:** [Project Wiki](https://github.com/wilkinsben/ECE-287-Final-Project/wiki)
🎥 **Demo video:** [YouTube](https://youtu.be/pYN-nrVFado)

## Files
- `brick_blaster.v` – top module (wiring, score, pixel colors)
- `vga_driver.v` – VGA timing
- `paddle.v` – paddle movement
- `ball.v` – ball movement and bouncing
- `bricks.v` – level layouts and collisions
- `game_fsm.v` – main game FSM
- `seven_segment.v` – HEX display decoder
- `brick_blaster.qpf / .qsf / .sdc` – Quartus project files

## Controls
KEY3 / KEY2 move the paddle · KEY1 launches the ball · KEY0 resets · SW9–SW8 pick the starting level
