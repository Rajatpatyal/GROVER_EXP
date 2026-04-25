# 🧪 GROVER-ClinTox Demo (Ersilia)

This project demonstrates how to use a pretrained GROVER-based model to predict:

- ⚠️ Toxicity probability
- 💊 FDA approval probability

The model is accessed via the Ersilia Model Hub.

---

## 🚀 How It Works

1. Input molecules in SMILES format  
2. Model processes molecular structure  
3. Outputs:
   - Toxicity likelihood
   - Clinical trial success probability  

---

## ⚙️ Setup

```bash
pip install -r requirements.txt
ersilia fetch eos6fza

⚠️ Disclaimer

This project is for educational and demonstration purposes only.

The model predictions are not medically validated
Do not use this for clinical, pharmaceutical, or regulatory decisions
The author does not claim expertise in medical interpretation

The model is based on research work:

Rong et al., GROVER (2020)
Implemented via Ersilia Model Hub

🔗 References
https://github.com/ersilia-os/eos6fza
https://arxiv.org/abs/2007.02835
🌍 About

Part of a demo exploring AI in Life Sciences and platforms like BioAIrepo.

👤 Author

Rajat Patyal