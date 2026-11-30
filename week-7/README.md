# Week 7 – Generative AI Programming Practical

## Next-Token Probability Experiment Using DistilGPT-2

## Aim
To explore next-token prediction using the DistilGPT-2 language model and understand how probabilities and logits are used to predict the next token in a sequence.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- DistilGPT-2

## Project Structure

```text
week-7/
│
├── main.py
├── requirements.txt
└── README.md
```

## Description

This experiment uses the open-source DistilGPT-2 model to predict the next possible token based on a user-provided text prompt.

The program loads the tokenizer and model, converts the input text into tokens, calculates next-token probabilities, and displays the top 5 predicted tokens along with their probabilities and raw logits.

## Working Steps

1. Load the DistilGPT-2 model and tokenizer.
2. Accept a text prompt from the user.
3. Convert the prompt into tokens using the tokenizer.
4. Pass the tokenized input to the model.
5. Extract the logits for the next token.
6. Apply Softmax to convert logits into probabilities.
7. Display the top 5 next-token candidates.
8. Display the raw logits of the top 5 candidates.

## Requirements

### requirements.txt

```text
transformers
torch
```

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## How to Run

Execute the following command in the terminal:

```bash
python main.py
```

Enter any text prompt when asked.

### Example Input

```text
Artificial Intelligence is
```

### Example Output

```text
============================================================
       NEXT-TOKEN PROBABILITY EXPERIMENT
============================================================

Loading model...
Model loaded successfully!

Enter your text prompt: Artificial Intelligence is

============================================================
             NEXT TOKEN PREDICTIONS
============================================================

Input Prompt: Artificial Intelligence is

Top 5 Next-Token Candidates:

1. Token: ' a'             Probability:  ...
2. Token: ' the'           Probability:  ...
3. Token: ' becoming'      Probability:  ...
4. Token: ' used'          Probability:  ...
5. Token: ' an'            Probability:  ...

Raw Logits of Top 5 Candidates:
Token: ' a'             Logit: ...
Token: ' the'           Logit: ...
Token: ' becoming'      Logit: ...
Token: ' used'          Logit: ...
Token: ' an'            Logit: ...

EXPERIMENT COMPLETED SUCCESSFULLY!
```

*Note: The predicted tokens, probabilities, and logits may vary depending on the input prompt and model output.*

## Concepts Learned

- Language models and next-token prediction
- Tokenization
- Logits and probability distributions
- Softmax function
- Top-K prediction
- Working with pretrained language models using Hugging Face Transformers

## Conclusion

The next-token probability experiment was successfully implemented using DistilGPT-2. The experiment demonstrates how a language model processes text and predicts the most probable next tokens using logits and probability distributions.
