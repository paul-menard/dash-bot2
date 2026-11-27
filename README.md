# Dashbot 2: Reinforcement Learning Geometry Dash Bot

> **Status: design phase.** Nothing below is implemented yet. This README describes the target architecture and the open questions.

Dashbot 2 is the successor to the original rule-based bot. Instead of hand-written jump and navigation logic, the agent **learns to play Geometry Dash through reinforcement learning (RL)**, from what it sees on screen.

The main change is that the bot no longer assumes it is always "playing". A small **game-state CNN** first recognizes what the game is doing (playing, dead, paused, level finished). Each state triggers a different behavior at the top of every loop iteration.

> **Platform:** Windows only, with an NVIDIA GPU (CUDA), like Dashbot 1.

---

## Architecture

```
                    ┌──────────────────────┐
 Game window ─────► │  Capture (mss)       │
                    └──────────┬───────────┘
                               ▼
                    ┌──────────────────────┐
                    │  State CNN           │  playing / dead / paused / finished / other
                    └──────────┬───────────┘
                               ▼
        ┌─────────────┬────────┴───────┬───────────────┐
        ▼             ▼                ▼               ▼
     PLAYING        DEAD            PAUSED         FINISHED
   RL inference   compute         do nothing     update weights,
   → action       rewards,        (admin did     adjust exploration,
                  start next      it on purpose)  notify admin
                  experiment
```

### Game states

| State | Detected by | Behavior |
|-------|-------------|----------|
| **Playing** | State CNN | Extract state variables, run RL inference, send the action. |
| **Dead** | State CNN | Compute rewards and gains for the finished attempt, store them, then launch a new experiment if any remain. |
| **Paused** | State CNN | Do nothing. A pause is assumed to come from the admin. |
| **Finished level** | State CNN | Update the weights, keep iterating if steps remain (possibly with more exploration), and **send a notification to the admin** so they can review the run. |
| **Other** | State CNN | To be defined (menus, loading screens, popups). Default: do nothing. |

### Main loop (training and test)

```
while running:
    frame = capture()
    state = state_cnn(frame)

    if state == PLAYING:
        obs = extract_variables(frame)     # see "Open problem" below
        action = policy(obs)
        send(action)
    elif state == DEAD:
        finalize_episode()                 # rewards, gains, logging
        start_next_experiment()            # if experiments left
    elif state == PAUSED:
        pass
    elif state == FINISHED:
        update_weights()
        adjust_exploration()
        notify_admin()
    else:
        pass
```

---

## Open problem: what does the RL agent observe?

The hardest design question is **which variables to extract from the frame and feed to the RL model**. This choice largely decides whether training converges.

Candidates to evaluate:

- **Detected objects**: positions and distances of the nearest obstacles (from the YOLO detector of Dashbot 1, or a new one).
- **Character state**: vertical position, vertical speed, game mode (cube, rocket, ...).
- **Level progress**: the progress percentage, which can also serve for rewards.
- **Raw or downscaled frames**: a CNN encoder learns its own features, at the cost of more training time.

This list is a set of options to compare, not a decision. The plan is to run them against each other and keep what gives measurable gains.

---

## Rewards

To be defined. Starting ideas:

- reward for progress made during an attempt;
- penalty on death;
- bonus on level completion.

---

## Planned repository structure

```
.
├── main.py                 # main loop (train / test modes)
├── src/
│   ├── capture.py          # window capture
│   ├── controls.py         # keyboard inputs
│   ├── state_cnn.py        # game-state classifier
│   ├── perception.py       # variable extraction for the RL agent
│   ├── agent.py            # RL policy, training and inference
│   ├── rewards.py          # reward and gain computation
│   └── notify.py           # admin notifications
├── models/
│   ├── state_cnn.pt
│   └── policy.pt
└── README.md
```

This layout is a proposal and may change as the design settles.

---

## Roadmap

- [x] Collect and label frames for each game state
- [x] Train and evaluate the state CNN
- [ ] Decide the observation variables for the RL agent
- [ ] Define the reward function
- [ ] Pick an RL algorithm and build a training environment
- [ ] Implement the state-driven main loop
- [ ] Implement admin notifications
- [ ] Training runs and evaluation against Dashbot 1

---

## Tech stack (planned)

Python · PyTorch (CUDA) · OpenCV · mss · pydirectinput · an RL library or custom implementation (to be chosen)

---

## Disclaimer

This project is for educational and research purposes. It is not affiliated with RobTop Games.
