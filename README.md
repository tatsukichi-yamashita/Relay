# Relay

Can a language model reach the same validation loss in fewer GPU-hours while still recalling information from long documents?

Relay is an experimental attention mechanism for language models. This repository outlines the study and the comparisons planned at 1.7 billion parameters.

## Progress

Initial experiments at 100M and 350M parameters ran on RTX 5090 GPUs rented from Lium. The next step is to test Relay at 1.7B parameters. The training code and results from the larger study are not yet public.

## Planned comparison

The study will compare Relay, standard softmax attention, and Qwen-style gated attention. Each method will use the same tokenizer and training-token budget. For each of three random seeds, the data order will be identical across methods.

| Question | Measurement |
| --- | --- |
| How much training does each model need? | Tokens and GPU-hours to reach a shared validation loss |
| How fast is training and how much memory does it use? | Training tokens per second per GPU and peak GPU memory |
| Does the model remember corrections? | Accuracy in distinguishing accepted updates from rejected proposals in contexts up to 32,768 tokens |
| Which components matter? | Two ablation studies using the same seeds and matched token budgets |

## Reporting plan

The main comparison will use up to 10 billion training tokens per run. The study will report the actual parameter counts, hardware, token budgets, and results for every seed, including runs that miss the target loss. This will make it possible to tell whether a reduction in training tokens also saves GPU time.
