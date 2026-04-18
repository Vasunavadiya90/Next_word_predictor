LSTM Next Word Predictor:-

Overview:

This project predicts the next word in a sequence using LSTM neural networks. The model is trained on FAQ text and works like autocomplete on your phone.

Quick Start:

1. Open LSTM_Next_word_predictor_demo_3.ipynb
2. Run cells in order
3. Model trains on FAQ data for 100 epochs

Model Details:

- Embedding: 100 dimensions
- LSTM: 150 units
- Output: 284 vocabulary classes
- Input sequence: 56 tokens

How it Works:

1. Convert text to numbers (tokenization)
2. Create training sequences from FAQ data
3. Pad sequences to same length
4. Train LSTM model
5. Generate text by predicting one word at a time

Example Usage:

model.compile(loss='categorical_crossentropy', optimizer='adam', metrics=['accuracy'])
model.fit(X, y, epochs=100)

Give it starting text and it predicts next words.


Dependencies:

- TensorFlow/Keras
- NumPy
