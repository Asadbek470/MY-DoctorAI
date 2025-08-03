# MY-DoctorAI
Doctor
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dr. X-i2 - Ваш цифровой доктор</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap');

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #e0f7fa 0%, #b3e5fc 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            color: #333;
            overflow: hidden;
        }

        .container {
            width: 90%;
            max-width: 700px;
            background-color: #ffffff;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 30px;
            text-align: center;
            position: relative;
        }

        /* Заставка */
        .intro-screen {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100%;
            cursor: pointer;
            animation: fadeIn 1.5s ease-in-out;
        }

        .doctor-image {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #1a73e8;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            animation: scaleIn 1s cubic-bezier(0.68, -0.55, 0.27, 1.55);
        }

        .intro-text {
            font-size: 2.2em;
            font-weight: 600;
            color: #1a73e8;
            margin-top: 20px;
            animation: slideInFromTop 1s ease-out;
        }

        .intro-subtext {
            font-size: 1.2em;
            color: #555;
            margin-top: 10px;
            animation: slideInFromTop 1.2s ease-out;
        }
        
        .intro-screen p {
            margin-top: 30px;
            color: #1a73e8;
            font-weight: bold;
            animation: pulse 2s infinite;
        }

        /* Чат */
        .chat-container {
            display: none; /* Скрыт по умолчанию */
        }

        .header {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
        }

        .avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid #1a73e8;
            margin-right: 20px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
        }

        .title {
            font-size: 2.5em;
            color: #1a73e8;
            font-weight: 600;
            margin: 0;
        }

        .subtitle {
            font-size: 1.1em;
            color: #555;
            margin-top: 10px;
            margin-bottom: 20px;
        }

        .chat-box {
            background-color: #f0f2f5;
            border-radius: 10px;
            padding: 20px;
            min-height: 200px;
            max-height: 400px;
            overflow-y: auto;
            text-align: left;
            margin-bottom: 20px;
            border: 1px solid #ddd;
        }

        .message {
            margin-bottom: 15px;
            padding: 10px 15px;
            border-radius: 15px;
            line-height: 1.6;
            transition: transform 0.3s ease, opacity 0.3s ease;
        }

        .user-message {
            background-color: #1a73e8;
            color: white;
            margin-left: 20%;
            text-align: right;
            border-bottom-right-radius: 0;
            transform: translateX(100%);
            opacity: 0;
        }

        .bot-message {
            background-color: #e3f2fd;
            color: #333;
            margin-right: 20%;
            text-align: left;
            border-bottom-left-radius: 0;
            transform: translateX(-100%);
            opacity: 0;
        }

        .message.show {
            transform: translateX(0);
            opacity: 1;
        }

        .input-area {
            display: flex;
            align-items: center;
        }

        #userInput {
            flex-grow: 1;
            padding: 15px;
            border: 2px solid #ccc;
            border-radius: 25px;
            font-size: 1em;
            outline: none;
            transition: border-color 0.3s;
        }

        #userInput:focus {
            border-color: #1a73e8;
        }

        #sendButton {
            background-color: #1a73e8;
            color: white;
            border: none;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            margin-left: 10px;
            cursor: pointer;
            font-size: 1.5em;
            transition: background-color 0.3s, transform 0.2s;
        }

        #sendButton:hover {
            background-color: #155cb3;
            transform: scale(1.05);
        }

        /* Анимации */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @keyframes scaleIn {
            from { transform: scale(0.5); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }
        @keyframes slideInFromTop {
            from { transform: translateY(-20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>

<div class="container" id="mainContainer">
    <div class="intro-screen" id="introScreen">
        <img src="https://images.unsplash.com/photo-1550616117-641e7195c808?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w0NTI5NzV8MHwxfHNlYXJjaHwxfHxkb2N0b3J8ZW58MHx8fHwxNzIwMjY2MDk5fDA&ixlib=rb-4.0.3&q=80&w=400" alt="Dr. X-i2" class="doctor-image">
        <h1 class="intro-text">Dr. X-i2</h1>
        <p class="intro-subtext">Ваш цифровой помощник по здоровью</p>
        <p>Нажмите, чтобы начать общение</p>
    </div>

    <div class="chat-container" id="chatContainer">
        <div class="header">
            <img src="https://images.unsplash.com/photo-1550616117-641e7195c808?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w0NTI5NzV8MHwxfHNlYXJjaHwxfHxkb2N0b3J8ZW58MHx8fHwxNzIwMjY2MDk5fDA&ixlib=rb-4.0.3&q=80&w=400" alt="Dr. X-i2" class="avatar">
            <h1 class="title">Dr. X-i2</h1>
        </div>
        <p class="subtitle">Пожалуйста, опишите, что вас беспокоит.</p>

        <div class="chat-box" id="chatBox">
            <div class="message bot-message show">Здравствуйте! Я Dr. X-i2. Пожалуйста, опишите, что вас беспокоит.</div>
        </div>

        <div class="input-area">
            <input type="text" id="userInput" placeholder="Опишите вашу проблему...">
            <button id="sendButton">➤</button>
        </div>
    </div>
</div>

<script>
    const introScreen = document.getElementById('introScreen');
    const chatContainer = document.getElementById('chatContainer');
    const chatBox = document.getElementById('chatBox');
    const userInput = document.getElementById('userInput');
    const sendButton = document.getElementById('sendButton');

    // Переход к чату
    introScreen.addEventListener('click', () => {
        introScreen.style.display = 'none';
        chatContainer.style.display = 'block';
    });

    function createMessage(text, sender) {
        const messageDiv = document.createElement('div');
        messageDiv.classList.add('message', `${sender}-message`);
        messageDiv.textContent = text;
        
        setTimeout(() => {
            messageDiv.classList.add('show');
        }, 50);

        return messageDiv;
    }

    function getResponse(userMessage) {
        const lowerCaseMessage = userMessage.toLowerCase();
        let botResponse = "Извините, я всего лишь демонстрация и не могу давать медицинские советы. Пожалуйста, обратитесь к настоящему врачу для консультации.";

        if (lowerCaseMessage.includes('голова') || lowerCaseMessage.includes('головная боль')) {
            botResponse = "Головная боль может быть вызвана стрессом, усталостью, обезвоживанием, или другими причинами. Попробуйте выпить воды, проветрить помещение, отдохнуть в тишине. Если боль сильная, повторяющаяся или сопровождается другими симптомами, обязательно обратитесь к врачу.";
        } else if (lowerCaseMessage.includes('грипп') || lowerCaseMessage.includes('простуда')) {
            botResponse = "При гриппе и простуде важен покой. Пейте много тёплой жидкости (чай с лимоном, морс), чтобы избежать обезвоживания. При высокой температуре можно использовать жаропонижающие средства, но только после консультации с врачом. Помните, что самолечение может быть опасным.";
        } else if (lowerCaseMessage.includes('кашель')) {
            botResponse = "Кашель — симптом, а не болезнь. Чтобы его облегчить, можно использовать увлажнитель воздуха, пить тёплые напитки. Если кашель сухой и сильный, рекомендуется обратиться к врачу для выяснения причины и назначения подходящего лечения.";
        } else if (lowerCaseMessage.includes('температура') || lowerCaseMessage.includes('жар')) {
             botResponse = "Повышенная температура — это защитная реакция организма. Если она не превышает 38.5°C, не стоит её сбивать. Если температура выше или вы плохо себя чувствуете, можно принять жаропонижающее. Важно много пить и не перегреваться. При ухудшении состояния, обязательно вызовите врача.";
        } else if (lowerCaseMessage.includes('боли в животе') || lowerCaseMessage.includes('желудок')) {
             botResponse = "Боль в животе может быть вызвана разными причинами. Не занимайтесь самодиагностикой. Обратите внимание на то, где именно болит и какие ещё симптомы у вас есть. В любом случае, лучше обратиться к врачу для точного диагноза.";
        } else if (lowerCaseMessage.includes('привет') || lowerCaseMessage.includes('здравствуй')) {
            botResponse = "Здравствуйте! Чем могу вам помочь сегодня? Пожалуйста, опишите вашу проблему со здоровьем.";
        }

        return botResponse;
    }

    function sendMessage() {
        const userText = userInput.value.trim();
        if (userText === '') return;

        chatBox.appendChild(createMessage(userText, 'user'));
        userInput.value = '';
        chatBox.scrollTop = chatBox.scrollHeight;

        setTimeout(() => {
            const botText = getResponse(userText);
            chatBox.appendChild(createMessage(botText, 'bot'));
            chatBox.scrollTop = chatBox.scrollHeight;
        }, 1500);
    }

    sendButton.addEventListener('click', sendMessage);

    userInput.addEventListener('keydown', (event) => {
        if (event.key === 'Enter') {
            sendMessage();
        }
    });
</script>

</body>
</html>
