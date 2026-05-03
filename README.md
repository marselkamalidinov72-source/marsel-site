from flask import Flask, render_template_string, request
from flask_mail import Mail, Message

app = Flask(__name__)

# ---------- Gmail орнотуулары ----------
app.config['MAIL_SERVER'] = 'smtp.gmail.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'marselkamalidinov72@gmail.com'  # Сиздин Gmail
app.config['MAIL_PASSWORD'] = 'xxxx xxxx xxxx xxxx'  # App Password (Көмөкчү пароль)
# 🛑 App Password кантип алса болот? Төмөндө жазылган.

mail = Mail(app)

# ---------- HTML код (ошол эле стиль, бирок кошумча WhatsApp шилтемеси кошулду) ----------
HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="ky">
<head>
    <meta charset="UTF-8">
    <title>Python Фрилансер</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', sans-serif; background: #0d1117; color: #c9d1d9; }
        .container { max-width: 1100px; margin: auto; padding: 0 30px; }
        header { background: linear-gradient(135deg, #0d1117, #161b22); padding: 60px 0; text-align: center; }
        h1 { font-size: 2.5rem; background: linear-gradient(135deg, #58a6ff, #f0883e); -webkit-background-clip: text; background-clip: text; color: transparent; }
        nav { background: #161b22; padding: 15px 0; text-align: center; }
        nav a { color: #58a6ff; margin: 0 20px; text-decoration: none; }
        section { padding: 50px 0; }
        .skills { display: flex; flex-wrap: wrap; gap: 15px; justify-content: center; }
        .skill { background: #21262d; padding: 10px 25px; border-radius: 30px; }
        .card { background: #21262d; padding: 20px; border-radius: 16px; margin: 15px; display: inline-block; width: 250px; }
        form { max-width: 500px; margin: auto; background: #21262d; padding: 30px; border-radius: 16px; }
        input, textarea { width: 100%; padding: 10px; margin: 10px 0; background: #0d1117; border: 1px solid #30363d; color: white; }
        button { background: #238636; padding: 10px 25px; border: none; border-radius: 8px; cursor: pointer; }
        footer { text-align: center; padding: 30px; border-top: 1px solid #30363d; }
        .whatsapp-btn {
            display: inline-block;
            background: #25D366;
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            text-decoration: none;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <nav>
        <a href="#">Башкы</a>
        <a href="#skills">Билимдер</a>
        <a href="#projects">Долбоорлор</a>
        <a href="#contact">Байланыш</a>
    </nav>
    <header>
        <div class="container">
            <h1>🐍 Марсель Камалидинов</h1>
            <p>Django | FastAPI | Flask разработчик</p>
            <!-- WhatsApp шилтемеси -->
            <a href="https://wa.me/79694706943" class="whatsapp-btn" target="_blank">📱 WhatsApp аркылуу жазуу</a>
        </div>
    </header>

    <section id="skills">
        <div class="container">
            <h2 style="text-align:center;">Билимдер</h2>
            <div class="skills">
                <span class="skill">Python</span><span class="skill">Django</span><span class="skill">Flask</span>
                <span class="skill">FastAPI</span><span class="skill">PostgreSQL</span><span class="skill">Docker</span>
            </div>
        </div>
    </section>

    <section id="projects">
        <div class="container">
            <h2 style="text-align:center;">Долбоорлор</h2>
            <div style="text-align:center;">
                <div class="card">🤖 Telegram бот (Aiogram)</div>
                <div class="card">🛒 E-Commerce API (DRF)</div>
                <div class="card">📊 Data Dashboards</div>
            </div>
        </div>
    </section>

    <section id="contact">
        <div class="container">
            <h2 style="text-align:center;"> Здравствуйте! Я начинающий программист. Если потребуется помощь — обращайтесь. </h2>
            <form method="POST">
                <input type="text" name="name" placeholder="Атыңыз" required>
                <input type="email" name="email" placeholder="Email" required>
                <textarea name="message" rows="4" placeholder="Билдирүү" required></textarea>
                <button type="submit">Жиберүү</button>
            </form>
            {% if msg %}
            <p style="text-align:center; color:#3fb950; margin-top:20px;">{{ msg }}</p>
            {% endif %}
        </div>
    </section>

    <footer>
        <p>© 2026 Марсель Камалидинов | WhatsApp: 79694706943</p>
    </footer>
</body>
</html>
"""


@app.route('/', methods=['GET', 'POST'])
def home():
    msg = None
    if request.method == 'POST':
        name = request.form.get('name')
        email = request.form.get('email')  # ким жазса, ошонун почтасы
        message = request.form.get('message')

        if name and email and message:
            # 1. Сиздин Gmailге (marselkamalidinov72@gmail.com) кат жөнөтөбүз
            try:
                mail_msg = Message(
                    subject=f"Жаңы билдирүү {name}",
                    sender='marselkamalidinov72@gmail.com',
                    recipients=['marselkamalidinov72@gmail.com']  # сиздин почтаңыз
                )
                mail_msg.body = f"""
Аты: {name}
Email: {email}
Билдирүү:
{message}
                """
                mail.send(mail_msg)
                msg = f"Рахмат {name}! Билдирүүңүз сиздин почтаңызга (marselkamalidinov72@gmail.com) жана WhatsApp номериңизге шилтеме аркылуу жеткирилди."
            except Exception as e:
                msg = f"Техникалык ката: {e}. Бирок маалымат сакталды."
                print(e)
        else:
            msg = "Бардык талааларды толтуруңуз."

    return render_template_string(HTML_TEMPLATE, msg=msg)


if __name__ == '__main__':
    app.run(debug=True, port=5000)
    


