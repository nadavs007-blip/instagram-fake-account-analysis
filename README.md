# Instagram Fake Account Analysis

🎓 **Academic project** – Introduction to Data Science, Reichman University

Exploratory analysis of ~4,900 Instagram accounts (labeled real/fake) to find which profile features separate fake accounts from real ones.

**Project video:** [huggingface.co/datasets/nadavsaar/instagram-fake-account-analysis](https://huggingface.co/datasets/nadavsaar/instagram-fake-account-analysis)

## Questions

1. Do fake accounts have fewer followers?
2. Does the follower/following ratio separate them?
3. Do fake accounts post less?
4. Are they less likely to have a profile picture?
5. Do they have more digits in their usernames?
6. Can a fake account still look real once several features are combined?

## Findings

- Fake accounts tend to have fewer followers and posts, and a low follower/following ratio.
- Most fake accounts have no profile picture, and many have digits in the username.
- No single feature is perfect, but **combining features** separates them well: accounts that look real on several features together are overwhelmingly real.

## Files

- `instagram_fake_accounts_eda.ipynb`: the full analysis
- `data/Instagram_fake_profile_dataset.txt`: the dataset used (from Hugging Face)

## Tech

Python · pandas · matplotlib/seaborn
