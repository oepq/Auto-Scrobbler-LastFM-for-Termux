Passo 1: Preparar o Termux
Abra o Termux e instale as dependências necessárias:

pkg update && pkg upgrade
pkg install python git
pip install pylast

Passo 2: Obter suas chaves da API (Necessário)
O Last.fm exige que você tenha uma "API Key" para enviar scrobbles via script.

Vá em https://last.fm/api/account/create.

Preencha qualquer coisa nos campos.

Guarde sua API Key e o Shared Secret.

Passo 3: O Script de Farm
Você pode criar um script simples. 
Digite nano farm.py no Termux e cole o seguinte código (ajustando seus dados):

import pylast
import time

# Insira seus dados aqui
API_KEY = "SUA_API_KEY"
API_SECRET = "SEU_SHARED_SECRET"
username = "SEU_USUARIO"
password_hash = pylast.md5("SUA_SENHA")

network = pylast.LastFMNetwork(
    api_key=API_KEY,
    api_secret=API_SECRET,
    username=username,
    password_hash=password_hash,
)

# Configuração do Farm
artista = "NOME DO ARTISTA"
musica = "NOME DA MUSICA"
album = "NOME DO ALBUM"

print(f"Iniciando farm de {musica}...")

while True:
    try:
        # Registra o scrobble com o timestamp atual
        timestamp = int(time.time())
        network.scrobble(artist=artista, title=musica, timestamp=timestamp, album=album)
        print(f"Scrobble enviado: {musica} - {time.ctime()}")
        # O Last.fm tem limites. Espere pelo menos 30-60 segundos entre scrobbles
        # para evitar banimento ou marcação de spam.
        time.sleep(60) 
    except Exception as e:
        print(f"Erro: {e}")
        time.sleep(10)
        
(Para salvar no nano: Ctrl+O, Enter, Ctrl+X).

Passo 4: Rodar o Script

Bash
python farm.py

⚠️ Avisos Importantes:
Cuidado com o Ban: O Last.fm detecta scrobbles impossíveis (ex: 2.000 músicas em 1 hora). O limite "seguro" é de aproximadamente 2.800 scrobbles por dia. Se passar disso, sua conta pode ser suspensa ou seus stats resetados.

Delay: No script, deixei time.sleep(60). Se você colocar um tempo muito baixo (tipo 1 segundo), o Last.fm vai ignorar os envios por serem duplicados ou rápidos demais.
