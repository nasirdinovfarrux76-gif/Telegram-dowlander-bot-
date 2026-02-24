import os
import requests
import yt_dlp
import time

# =====================
# ⚡ Bot token (Render.com Environment variable ishlatiladi)
TOKEN = os.environ.get("8027592845:AAEYJPx_brzqEmJC14Hvn1kpzlFw5qTnddk")
URL = f"https://api.telegram.org/bot{TOKEN}/"
# =====================

offset = None
user_links = {}  # chat_id: link

# --- Telegram API funksiyalari ---
def get_updates(offset=None):
    params = {"timeout": 100}
    if offset:
        params["offset"] = offset
    resp = requests.get(URL + "getUpdates", params=params)
    return resp.json()

def send_message(chat_id, text, reply_markup=None):
    data = {"chat_id": chat_id, "text": text}
    if reply_markup:
        data["reply_markup"] = reply_markup
    requests.post(URL + "sendMessage", data=data)

def send_video(chat_id, file_path):
    with open(file_path, "rb") as f:
        requests.post(URL + "sendVideo", data={"chat_id": chat_id}, files={"video": f})

def send_audio(chat_id, file_path):
    with open(file_path, "rb") as f:
        requests.post(URL + "sendAudio", data={"chat_id": chat_id}, files={"audio": f})

# --- Yuklash funksiyalari ---
def download_video(url):
    ydl_opts = {'outtmpl': 'video.mp4', 'format': 'mp4'}
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        ydl.download([url])

def download_audio(url):
    ydl_opts = {
        'format': 'bestaudio',
        'outtmpl': 'audio.%(ext)s',
    }
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        ydl.download([url])

# =====================
print("Bot ishga tushdi...")
# =====================

while True:
    updates = get_updates(offset)
    if "result" in updates:
        for item in updates["result"]:
            offset = item["update_id"] + 1
            if "message" in item and "text" in item["message"]:
                chat_id = item["message"]["chat"]["id"]
                text = item["message"]["text"].strip()

                # Agar avval link yuborilmagan bo‘lsa
                if chat_id not in user_links:
                    if text.startswith("http"):
                        user_links[chat_id] = text
                        # Inline tugmalar bilan tanlash
                        reply_markup = '{"inline_keyboard":[[{"text":"Video","callback_data":"/video"},{"text":"Audio","callback_data":"/audio"}]]}'
                        send_message(chat_id, "Video yoki Audio olamizmi?", reply_markup=reply_markup)
                    else:
                        send_message(chat_id, "Iltimos, avval video link yuboring")
                else:
                    # Link yuborilgan, endi format tanlanmoqda
                    if text.lower() == "/video":
                        send_message(chat_id, "Video yuklanmoqda...")
                        try:
                            download_video(user_links[chat_id])
                            send_video(chat_id, "video.mp4")
                            os.remove("video.mp4")
                        except:
                            send_message(chat_id, "Xatolik yuz berdi")
                        user_links.pop(chat_id)

                    elif text.lower() == "/audio":
                        send_message(chat_id, "Audio yuklanmoqda...")
                        try:
                            download_audio(user_links[chat_id])
                            # fayl nomini topish
                            audio_file = next((f for f in os.listdir() if f.startswith("audio.")), None)
                            if audio_file:
                                send_audio(chat_id, audio_file)
                                os.remove(audio_file)
                        except:
                            send_message(chat_id, "Xatolik yuz berdi")
                        user_links.pop(chat_id)
    time.sleep(2)
