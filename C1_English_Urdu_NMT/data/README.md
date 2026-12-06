# Dataset Instructions — Task C1 (English–Urdu Neural Machine Translation)

- **Dataset:** OPUS-100 (`Helsinki-NLP/opus-100`, config `en-ur`)
- **Official Source:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur (MarianMT)
- **Access:** Downloaded automatically in `C1_notebook.ipynb` via Hugging Face `datasets`:
```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
