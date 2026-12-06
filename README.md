\# Voice Bot Response Latency Predictor



Predicts how long a voice Bot takes to reply (latency, in MS) from four facts about each call, using linear regression. The model's coefficients also show which factors add the most delay, so a team knows what to improve first.



\## Why



When a voice Bot is slow to respond, callers lose patience and drop the call. This project builds and checks a model that predicts that delay.



\## Data



`calls.csv` holds 1,500 generated calls (the data is made from a known formula plus random noise, so the model's findings can be checked against the truth).



| column | meaning |

|---|---|

| asr\_conf | speech-recognition confidence (0.4 to 1.0) |

| retries | how many times the caller had to repeat (0 to 3) |

| words | number of words the bot speaks (20 to 120) |

| peak | 1 if the call came in the busy hour, otherwise 0 |

| latency | reply time in ms (the value to predict) |



\## What the notebook does



1\. Creates the data and checks it (summary numbers, no missing values).

2\. Checks how each feature relates to latency.

3\. Splits the calls: 1,200 for training and 300 for testing.

4\. Trains a linear regression and compares its coefficients with the true formula.

5\. Scores it on the 300 test calls with MAE, RMSE and R².

6\. Checks the residuals for leftover patterns.

7\. Removes the peak feature to test whether it is needed.



\## How to run



1\. Install Python 3.10 or newer.

2\. Install the libraries: `pip install NumPy pandas scikit-learn matplotlib jupyter`

3\. Open the notebook: `jupyter notebook project2\_latency\_predictor\_final.ipynb`

4\. Run all cells from top to bottom.



\## Results



| model | R² | MAE (ms) |

|---|---|---|

| all 4 features | 0.981 | 33.3 |

| without peak | 0.935 | 64.9 |



\- The model recovered the true formula from the data: asr\_conf -597 (true -600), retries +119 (true +120), words +8.08 (true +8), peak +152 (true +150) ms.

\- On 300 calls it never saw, the average miss is 33 ms. The residuals are centred on 0 with no pattern.

\- Removing peak almost doubles the MAE, so peak stays in the model.



\## Tools



Python, NumPy, pandas, scikit-learn, matplotlib. Built in Google Colab.

