# systeme_de_gestion_restaurant-main

## Rôle
Smart Restaurant System de SahelBridge : app serveur, tablette client, écran cuisine, CRM de prospection.

## Stack
Python, Streamlit, MongoDB (pymongo), python-dotenv.

## Lancer
```bash
pip install -r requirements.txt
streamlit run app.py           # gestion
streamlit run app_client.py    # tablette client
streamlit run app_cuisine.py   # écran cuisine
```

## Tester
```bash
python3 -m pytest test_database.py test_system.py
```
