# -Criando-um-App-Android-com-Suporte-a-V-rios-Idiomas

from fastapi import FastAPI, Header
from typing import Optional

app = FastAPI(title="E-sports TrainStation API - i18n")

TRANSLATIONS = {
    "en": {
        "welcome": "Welcome to the E-sports TrainStation!",
        "tournament_created": "Tournament successfully created.",
        "error_capacity": "Room capacity exceeded."
    },
    "pt": {
        "welcome": "Bem-vindo à TrainStation de E-sports!",
        "tournament_created": "Torneio criado com sucesso.",
        "error_capacity": "Capacidade da sala excedida."
    },
    "es": {
        "welcome": "¡Bienvenido a la TrainStation de E-sports!",
        "tournament_created": "Torneo creado con éxito.",
        "error_capacity": "Capacidad de la sala excedida."
    }
}

def get_language(accept_language: str) -> str:
    """
    Analisa o header Accept-Language e retorna o idioma suportado.
    Exemplo: 'pt-BR,pt;q=0.9,en-US;q=0.8' -> Retorna 'pt'
    """
    default_lang = "en"
    
def t(key: str, accept_language: str) -> str:
    lang = get_language(accept_language)
    # Retorna a string traduzida, ou a própria chave se não encontrar
    return TRANSLATIONS[lang].get(key, key)

@app.get("/")
def read_root(accept_language: Optional[str] = Header(None)):
    """Rota principal que retorna as boas-vindas internacionalizadas."""
    return {
        "status": "online",
        "message": t("welcome", accept_language)
    }

@app.post("/tournaments")
def create_tournament(accept_language: Optional[str] = Header(None)):
    """Simula a criação de um torneio com resposta no idioma do cliente."""
    return {
        "action": "create",
        "message": t("tournament_created", accept_language)
    }
