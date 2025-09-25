# Urdu → Roman Urdu Translation (Seq2Seq)

This project implements a **BiLSTM Encoder + LSTM Decoder Seq2Seq model** to translate Urdu poetry into Roman Urdu.  
It follows strict assignment guidelines (no attention, fixed encoder/decoder layers).

## 📂 Project Structure
- `Assignment1_Urdu2Roman.ipynb` — main notebook with preprocessing, training, and experiments.
- `train_pairs.csv`, `val_pairs.csv`, `test_pairs.csv` — cleaned dataset splits.
- `experiment_summary.csv` — results of 3 experiments.
- `best_exp*.pt` — trained model weights.

## ⚙️ Requirements
Install dependencies:
```bash
pip install -r requirements.txt
