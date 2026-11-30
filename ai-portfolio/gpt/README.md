# A character-level GPT on TinyStories

A GPT of about 0.8 million parameters, trained under a fixed compute budget. Loss is in nats per character.

- Final model 0.7016, baseline 0.7478, bigram counting 2.280.
- On equal 128-character windows the final model scored 0.7532, so its gain came from scoring on longer windows.
- Rotary position embeddings helped on a short budget and hurt on the full one (three seeds each).
- The final setting was chosen on the same validation text that gives its score.

![Default run](01_default_run.png)
![Full runs](02_full_runs.png)
![Baselines](03_baselines.png)
![Window effect](05_window_effect.png)
![RoPE](06_rope.png)
![Model size](07_model_size.png)
