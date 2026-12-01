# GRACE: User Profile Generation

This repository accompanies our research paper **Cross-Semantic Alignment via Attention-Enhanced Co-Quantization for Recommendation Systems (GRACE)**.

To facilitate transparency and reproducibility, this repository provides the user profiles generated from historical user–item interactions, along with the profile generation methodology, model specifications, and prompt template employed in our experiments.

## 1. Datasets

User profiles are generated using historical interactions from the following Amazon review datasets:

* **Beauty**
* **Toys and Games**
* **Sports and Outdoors**

The generated profiles capture both historical and contextual user preferences based on their purchase histories.

## 2. Profile Generation Models

The following models are employed for user profile generation:

| Configuration | Details |
| :--- | :--- |
| Primary model | GPT-5-nano |
| Model snapshot | `gpt-5-nano-2025-08-07` |
| Reported knowledge cutoff | May 31, 2024 |
| Profile length instruction | 3–4 sentences |
| Profile generation | Offline preprocessing |
| Input interactions | Training interactions only |
| Profile perspective | Third person |