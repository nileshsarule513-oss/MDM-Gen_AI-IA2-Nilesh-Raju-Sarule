# AgriVaani AI
Nilesh Raju Sarule | PRN 202301070012 | MDM Generative AI

Educational multilingual retrieval prototype. Uses curated demo replies, not a generative LLM. Reference design: supplied Krishi Mitra documentation; independent simplified implementation. Source links are referral portals, not verified bulletin citations.

## Run
```
python -m pip install -r requirements.txt
python -m unittest -v
python -m streamlit run app.py
```
Open localhost:8501. Voice services require internet and send audio/text to external providers. Live feeds and REST API are not implemented.
