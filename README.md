# Cotacao-de-Moeda-Estrangeira
Programa que consulte a cotação atual de uma moeda estrangeira em relação ao Real Brasileiro (BRL).
import requests

def consultar_cotacao(moeda):
    url = f"https://economia.awesomeapi.com.br/json/last/{moeda}-BRL"
    
    try:
        resposta = requests.get(url)
        resposta.raise_for_status()
        dados = resposta.json()
        
        # A chave do dicionário vem no formato "USDBRL", "EURBRL", etc.
        chave = f"{moeda}BRL"
        if chave not in dados:
            print("❌ Moeda não encontrada. Verifique o código e tente novamente.")
            return
        
        info = dados[chave]
        
        # Exibe as informações principais
        print("\n--- Cotação Atual ---")
        print(f"Moeda: {info['code']} / {info['codein']}")
        print(f"Valor atual : R$ {float(info['bid']):.2f}")
        print(f"Valor máximo: R$ {float(info['high']):.2f}")
        print(f"Valor mínimo: R$ {float(info['low']):.2f}")
        print(f"Última atualização: {info['create_date']}")
        
    except requests.RequestException as e:
        print("⚠️ Erro ao consultar a API:", e)

# Programa principal
if __name__ == "__main__":
    print("Exemplos de moedas: USD (Dólar), EUR (Euro), GBP (Libra), ARS (Peso Argentino), JPY (Iene).")
    moeda = input("Digite o código da moeda desejada: ").strip().upper()
    
    consultar_cotacao(moeda)
