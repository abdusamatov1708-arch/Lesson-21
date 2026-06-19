# Lesson-21
from datetime import datetime
import json
import logging
import time
from requests import Session
from requests.exceptions import Timeout, HTTPError, RequestException

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)


def retry(max_attempts=5, delay=2):
    def decorator(func):
        def wrapper(*args, **kwargs):
            attempts = 0
            while attempts < max_attempts:
                try:
                    return func(*args, **kwargs)
                except (Timeout, HTTPError, RequestException) as e:
                    attempts += 1
                    logging.warning(f"Urinish {attempts}/{max_attempts} muvaffaqiyatsiz tugadi: {e}")
                    if attempts < max_attempts:
                        time.sleep(delay)
                    else:
                        logging.error("Barcha urinishlar tugadi. Funksiya bajarilmadi.")
                        raise e

        return wrapper

    return decorator


@retry(max_attempts=3, delay=3)
def fetch_weather(session: Session, city: str) -> dict:
    url = f"https://wttr.in/{city}"
    params = {'format': 'j1'}  

    logging.info(f"{city} uchun ob-havo so'ralmoqda...")
    response = session.get(url, params=params, timeout=10)

    response.raise_for_status()

    return response.json()


def parse_weather_data(data: dict, city: str) -> dict:
    current_condition = data['current_condition'][0]

    temp_c = current_condition['temp_C']
    wind_speed = current_condition['windspeedKmph']
    weather_desc = current_condition['weatherDesc'][0]['value']

    return {
        "shahar": city.capitalize(),
        "vaqt": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "temperatura": f"{temp_c}°C",
        "shamol_tezligi": f"{wind_speed} km/s",
        "holat": weather_desc
    }


def main():
    shaharlar = ["Tashkent", "Samarkand", "Bukhara", "London", "Tokyo"]
    yakuniy_natijalar = []

    with Session() as session:
        for shahar in shaharlar:
            try:
                raw_data = fetch_weather(session, shahar)
                parsed_data = parse_weather_data(raw_data, shahar)

                print(f"\n🌍 {parsed_data['shahar']}:")
                print(f"   🌡 Temperatura: {parsed_data['temperatura']}")
                print(f"   💨 Shamol: {parsed_data['shamol_tezligi']}")
                print(f"   ☁️ Holat: {parsed_data['holat']}\n")

                yakuniy_natijalar.append(parsed_data)

            except Exception as msg:
                logging.error(f"{shahar} uchun ma'lumot olishda xatolik yuz berdi: {msg}")
                continue

    fayl_nomi = f"ob_havo_report.json"
    with open(fayl_nomi, "w", encoding="utf-8") as f:
        json.dump(yakuniy_natijalar, f, indent=4, ensure_ascii=False)

    logging.info(f"Barcha ma'lumotlar '{fayl_nomi}' fayliga muvaffaqiyatli yozildi.")


if __name__ == "__main__":
    main()
