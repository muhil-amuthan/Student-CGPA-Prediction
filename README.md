# Student CGPA prediction with linear regression

This small Python exercise fits a linear regression model to eight example student records. It shows how to separate training and test rows, compare predictions with known outcomes and inspect fitted coefficients.

[Python script](Student-CGPA-Prediction/student_cgpa_prediction.py) · [Dependencies](Student-CGPA-Prediction/requirements.txt)

## Run the example

The data lives in the script, so you can run it without downloading a CSV. Use Python 3 and a macOS or Linux shell.

```bash
git clone https://github.com/muhil-amuthan/Student-CGPA-Prediction.git
cd Student-CGPA-Prediction/Student-CGPA-Prediction
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python student_cgpa_prediction.py
```

The repeated directory name is intentional. Both the script and its requirements file are in the nested project folder.

## What to look for

The model uses attendance, internal marks, aptitude score and programming score to predict final CGPA. The script reserves two rows for testing with `test_size=0.2` and `random_state=42`.

| Console output | Meaning |
| --- | --- |
| Actual CGPA | The two held-out values. |
| Predicted CGPA | The model estimates in the same order. |
| Mean Squared Error | The average squared difference between the two sets of values. |
| Feature Importance | The fitted regression coefficients, sorted by value. Their size depends on the units of each input. |

Try changing the random seed and running the example again. With only two test rows, a different split can substantially change the error. The exercise is too small to support decisions about individual students.

[Muhil Amuthan M](https://github.com/muhil-amuthan) · [Portfolio](https://muhil-dev.vercel.app/)
