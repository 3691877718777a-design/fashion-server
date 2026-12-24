python
import os
from flask import Flask, request, jsonify
from openai import OpenAI

app = Flask(__name__)

client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com"
)

@app.route('/generate', methods=['POST'])
def generate():
    data = request.json
    user_prompt = data.get("prompt", "")
    
    if not user_prompt:
        return jsonify({"error": "Нет промпта"}), 400

    try:
        response = client.chat.completions.create(
            model="deepseek-chat",
            messages=[
                {"role": "system", "content": "Ты — стилист и музыкальный продюсер бренда Master.Exclusive. Твоя задача — на основе запроса пользователя создать промпт для генерации фото и текст песни с разметкой для Suno/Udio. Ответь ТОЛЬКО в формате JSON: {\"image_prompt\": \"...\", \"music_prompt\": \"...\", \"style\": \"...\"}. Не пиши никаких лишних слов, только JSON."},
                {"role": "user", "content": user_prompt}
            ],
            temperature=0.7
        )
        
        ai_response = response.choices.message.content
        return jsonify({"result": ai_response}), 200

    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))   





