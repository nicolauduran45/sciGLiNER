# SciGLiNER

**SciGLiNER** is an adaptation of [GLiNER](https://arxiv.org/abs/2311.08526) for **scientific Named Entity Recognition (NER)**.  
It uses **author keywords** from scientific papers as labels to train a zero-shot NER model specialized for complex scientific entities (e.g. heavy metals, pH, sediment, processes).

---

## ✨ Features
- **Zero-Shot NER**: provide any scientific keyword (even unseen during training) and the model will try to find mentions in text.  
- **Weakly Supervised Training**: labels are built automatically from paper keywords and abstracts.  
- **Domain Adaptation**: designed for scientific literature (chemistry, materials, biology, environmental science, etc.).  

---

## 🚀 Usage (prototype)

```python
from transformers import AutoTokenizer, AutoModelForTokenClassification

# Example: load SciGLiNER checkpoint (to be released)
tokenizer = AutoTokenizer.from_pretrained("your-username/scigliner")
model = AutoModelForTokenClassification.from_pretrained("your-username/scigliner")

text = "Cadmium (Cd) and lead (Pb) were released from the sediment at low pH."
labels = ["Heavy metals", "Sediment", "pH"]

# TODO: add inference script (span extraction + matching)
```
---
## 📂 Project Structure
```txt
.
├── data/           # weakly labeled training data (abstracts + keywords + spans)
├── src/            # training and evaluation scripts
├── models/         # saved checkpoints
└── README.md
```
---
## 📊 Status

 - [x] Collect 2.6M abstracts with author keywords
   - [ ]   Abstract and titles
   - [ ]   Fulltext examples (reconstruct author keywords from those examples)
 - [ ] Prototype weak labeling pipeline
 - [ ] Train baseline SciGLiNER model
 - [ ] Release pretrained checkpoint
