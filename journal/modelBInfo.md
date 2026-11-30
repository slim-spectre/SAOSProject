# Info about model B

# raining data language: English.

# List of training datasets:

    Overall composition: 22 public open datasets grouped by license (1 — CC-BY-3.0, 8 — MIT License, 1 — CC0 1.0 Universal, 6 — No License / public domain, 5 — Apache License 2.0, 1 — CC-BY-4.0), alongside custom-crafted prompt injections derived from academic research papers, articles, security competitions, and LLM Guard community feedback.

    Explicitly named datasets in the model card:

        VMware/open-instruct (CC-BY-3.0)

        alespalla/chatbot_instruction_prompts (Apache License 2.0)

        HuggingFaceH4/grok-conversation-harmless (Apache License 2.0)

        Harelix/Prompt-Injection-Mixed-Techniques-2024 (Apache License 2.0)

        OpenSafetyLab/Salad-Data (Apache License 2.0)

        jackhhao/jailbreak-classification (Apache License 2.0)

        natolambert/xstest-v2-copy:1_full_compliance (CC-BY-4.0)

# What the model does not detect (according to the authors):

    Jailbreak attacks;

    Non-English prompts;

    Additionally, the authors do not recommend using the scanner on system prompts, as it produces false-positives.

# License: Apache License 2.0.

# Class names:

    benign (0)

    injection-detected (1)