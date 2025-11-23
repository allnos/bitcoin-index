import yfinance as yf
import pandas as pd
import json
import datetime
import sys

def calculate_200wma_multiplier():
    """
    Calcule la Moyenne Mobile 200 Semaines (200WMA) du Bitcoin
    et le Multiplicateur 2x (souvent utilisé comme borne supérieure du marché haussier).
    """
    try:
        # Télécharge les données historiques hebdomadaires de BTC/USD depuis 2014
        ticker = yf.Ticker("BTC-USD")
        # Période maximale, intervalle hebdomadaire (1 week)
        data = ticker.history(period="max", interval="1wk") 

        if data.empty:
            print("Erreur: Impossible de récupérer les données BTC-USD.")
            return None

        # 1. Calcul de la 200WMA
        data['200WMA'] = data['Close'].rolling(window=200).mean()
        
        # 2. Calcul du Multiplicateur 2x (souvent un sommet)
        data['2x_Multiplier'] = data['200WMA'] * 2

        # 3. Récupération des dernières valeurs
        latest_data = data.iloc[-1]
        current_price = latest_data['Close']
        wma_200 = latest_data['200WMA']
        multiplier_2x = latest_data['2x_Multiplier']
        
        # 4. Évaluation de la phase
        phase = "Neutre"
        if current_price < wma_200:
            phase = "Marché Baissier (Bottom Zone)"
        elif current_price > multiplier_2x:
            phase = "Marché Haussier (Peak Zone)"
        elif current_price > wma_200:
             phase = "Marché Haussier (Croissance)"


        result = {
            "current_price": round(current_price, 2),
            "200wma": round(wma_200, 2),
            "2x_multiplier": round(multiplier_2x, 2),
            "phase": phase,
            "last_updated": datetime.datetime.utcnow().strftime("%d/%m/%Y %H:%M GMT")
        }
        
        return result

    except Exception as e:
        print(f"Erreur lors du calcul de l'indice crypto : {e}")
        return None

def run():
    index_data = calculate_200wma_multiplier()
    
    if index_data:
        # Sauvegarde dans un nouveau fichier JSON
        with open("crypto_index_data.json", "w") as f:
            json.dump(index_data, f, indent=4)
        print("Succès ! Indicateur Crypto mis à jour dans crypto_index_data.json")
    else:
        sys.exit(1)

if __name__ == "__main__":
    run()
