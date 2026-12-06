# Dataset Instructions — Task C2 (Abstractive News Summarisation)

- **Dataset:** XSum (Extreme Summarisation — BBC News Articles)
- **Official Source:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Pretrained Model:** `t5-small` (https://huggingface.co/google-t5/t5-small)
- **Access:** Downloaded automatically in `C2_notebook.ipynb` via Hugging Face `datasets`:
```python
from datasets import load_dataset
ds = load_dataset("EdinburghNLP/xsum")
```
