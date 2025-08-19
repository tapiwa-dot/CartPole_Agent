# CartPole_Agent
Agents using tensorflow
# DQN CartPole with TF-Agents

This project implements a **Deep Q-Network (DQN)** agent using **TensorFlow Agents (TF-Agents)** to solve the classic CartPole-v1 environment from OpenAI Gym.

---

## 📌 Features

* Uses **TF-Agents** for reinforcement learning.
* Implements a **Q-Network** with two hidden layers (100, 50 units).
* Replay buffer with uniform sampling.
* Periodic evaluation of agent performance.
* Training loss and average return visualization.
* Demonstration of the trained agent in action.

---

## 🛠️ Requirements

Install dependencies:

```bash
pip install tensorflow tf-agents "gym==0.26.*" matplotlib
```

> ⚠️ Note: Gym version is fixed to `0.26.*` for compatibility with TF-Agents.

---

## 🚀 Running the Training

Run the script:

```bash
python dqn_cartpole.py
```

During training, you’ll see logs like:

```
Iter   200 | Step   200 | Loss 0.1234 | AvgReturn 35.2
Iter   400 | Step   400 | Loss 0.0821 | AvgReturn 77.4
...
```

After training, plots of **training loss** and **average returns** will be shown, followed by a demonstration of the trained agent.

---

## 📊 Results

* The agent learns to balance the pole within \~1000 iterations.
* Expected final performance: **Average Return \~500** (solved).

---

## 📂 Project Structure

```
├── dqn_cartpole.py   # Main training and evaluation script
├── README.md         # Project documentation
```

---

## ✨ Future Improvements

* Add **epsilon decay** schedule for better exploration.
* Save & load checkpoints for resuming training.
* Integrate **TensorBoard logging** for advanced monitoring.

---

## 📜 License

MIT License. Free to use and modify.
