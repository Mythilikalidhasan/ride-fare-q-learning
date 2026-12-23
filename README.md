# Ride Fare Pricing with Q-Learning

Two ride-hailing apps compete for the same riders. Each one learns what fare to charge in off-peak, normal and peak hours, using Q-Learning written from scratch in Python.

RideGo and CabZone are fictional, and the market is simulated. No real company data is used.

## How it works

In every episode:

1. The market is in one of three periods: off-peak, normal or peak.
2. Both apps choose a fare: ₹60, ₹80, ₹100, ₹120 or ₹140.
3. Some riders leave if fares are high. The rest split between the apps, and the cheaper app gets more of them.
4. Each app earns a profit and updates its Q-table.

| Q-Learning part | In this project |
|---|---|
| Agents | RideGo and CabZone, each with its own Q-table |
| State | Current period and the rival's last fare |
| Action | One of 5 fares |
| Reward | Rides × (fare − ₹40 cost per ride) |
| Exploration | Epsilon-greedy, from 1.0 down to 0.01 |
| Training | 20,000 episodes, learning rate 0.1, discount factor 0.5 |

## Results

Average fares over the last 2,000 episodes, compared with the stable fare. At the stable fare, neither app can earn more in that episode by changing its price alone (a Nash equilibrium).

| Period | RideGo | CabZone | Stable fare | Profit vs first 1,000 episodes |
|---|---|---|---|---|
| Off-Peak | ₹89.5 | ₹97.5 | ₹100 | +18.4% |
| Normal | ₹117.1 | ₹114.2 | ₹120 | +10.6% |
| Peak | ₹138.0 | ₹138.8 | ₹140 | +22.4% |

- Both apps learned to charge more when demand is high, without being told to.
- Their fares ended up close to the stable fares in all three periods.
- Five more training runs with different random seeds showed the same pattern.

![Average fare after training](images/learned_fares.png)

![Profit during training](images/training_profit.png)

## Run it

```bash
git clone https://github.com/<your-username>/ride-fare-q-learning.git
cd ride-fare-q-learning
pip install -r requirements.txt
jupyter notebook ride_fare_q_learning.ipynb
```

Then choose **Run All**. The random seed is fixed, so repeat runs should give the same numbers.

## Files

```
ride-fare-q-learning/
├── ride_fare_q_learning.ipynb   # Full project with outputs
├── images/                      # Charts saved by the notebook
├── requirements.txt
└── README.md
```

## Limitations

- The demand formula is a simple assumption, not fitted to real ride data.
- Only 5 fares and 2 apps are modelled.
- In peak hours the learned fare is close to ₹140, the highest one allowed, so a wider fare range could give a different answer.

## Possible next steps

- Add more fare levels or a third app
- Compare Q-Learning with SARSA
- Use real demand data

## Built with

Python, NumPy, Pandas, Matplotlib, Jupyter Notebook
