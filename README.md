# -
тест создан Сускиным Иваном 
IvaS.ru|1+TeamVivo, [03.11.2025 22:25]
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тест на начальный уровень английского языка (менее 1 года)</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; background-color: #f4f4f9; }
        h1 { color: #333; text-align: center; }
        .question { margin-bottom: 20px; padding: 15px; border: 1px solid #ddd; border-radius: 8px; background-color: #fff; }
        .options label { display: block; margin: 8px 0; cursor: pointer; }
        .options input[type="radio"] { margin-right: 10px; }
        button { padding: 10px 20px; background-color: #28a745; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 16px; transition: background-color 0.3s; }
        button:hover { background-color: #1e7e34; }
        #results { margin-top: 30px; padding: 20px; border: 2px solid #007bff; border-radius: 8px; background-color: #e6f2ff; display: none; }
        .correct-answer { color: green; font-weight: bold; }
        .incorrect-answer { color: red; }
    </style>
</head>
<body>

    <h1>Тест по английскому языку (Начальный уровень A1)</h1>
    <p>Выберите один правильный вариант ответа в каждом вопросе. Этот тест предназначен для тех, кто изучает язык менее одного года.</p>

    <form id="quizForm">
        <div class="question" data-correct="B">
            <p><strong>1. They ___ students from Canada.</strong></p>
            <div class="options">
                <label><input type="radio" name="q1" value="A"> A) is</label>
                <label><input type="radio" name="q1" value="B"> B) are</label>
                <label><input type="radio" name="q1" value="C"> C) am</label>
            </div>
        </div>

        <div class="question" data-correct="A">
            <p><strong>2. This is my sister. ___ name is Anna.</strong></p>
            <div class="options">
                <label><input type="radio" name="q2" value="A"> A) Her</label>
                <label><input type="radio" name="q2" value="B"> B) His</label>
                <label><input type="radio" name="q2" value="C"> C) She</label>
            </div>
        </div>

        <div class="question" data-correct="C">
            <p><strong>3. My mother and my father are my ___.</strong></p>
            <div class="options">
                <label><input type="radio" name="q3" value="A"> A) children</label>
                <label><input type="radio" name="q3" value="B"> B) brothers</label>
                <label><input type="radio" name="q3" value="C"> C) parents</label>
            </div>
        </div>

        <div class="question" data-correct="B">
            <p><strong>4. He usually ___ coffee in the morning.</strong></p>
            <div class="options">
                <label><input type="radio" name="q4" value="A"> A) drink</label>
                <label><input type="radio" name="q4" value="B"> B) drinks</label>
                <label><input type="radio" name="q4" value="C"> C) drinking</label>
            </div>
        </div>

        <div class="question" data-correct="A">
            <p><strong>5. I have three ___.</strong></p>
            <div class="options">
                <label><input type="radio" name="q5" value="A"> A) books</label>
                <label><input type="radio" name="q5" value="B"> B) book</label>
                <label><input type="radio" name="q5" value="C"> C) a book</label>
            </div>
        </div>

        <button type="submit">Проверить ответы</button>
    </form>

    <div id="results">
        <h2>Ваш результат:</h2>
        <p>Вы набрали: <span id="score"></span> из 5.</p>
        <h3>Подробные ответы:</h3>
        <ul id="answersList"></ul>
    </div>

    <script>
        const quizForm = document.getElementById('quizForm');
        const resultsDiv = document.getElementById('results');
        const scoreSpan = document.getElementById('score');
        const answersList = document.getElementById('answersList');

IvaS.ru|1+TeamVivo, [03.11.2025 22:25]
quizForm.addEventListener('submit', function(e) {
            e.preventDefault();
            let score = 0;
            answersList.innerHTML = '';

            const questions = document.querySelectorAll('.question');
            
            questions.forEach((q, index) => {
                const correct = q.getAttribute('data-correct');
                const selectedOption = q.querySelector(input[name="q${index + 1}"]:checked);
                const questionNumber = index + 1;
                const questionText = q.querySelector('p').textContent.trim();
                let listItem = document.createElement('li');

                if (selectedOption) {
                    const userAnswer = selectedOption.value;
                    const selectedText = selectedOption.nextSibling.textContent.trim();

                    if (userAnswer === correct) {
                        score++;
                        listItem.innerHTML = <span class="correct-answer">Вопрос ${questionNumber}: Правильно!</span> (${questionText.replace(/\s+/g, ' ').substring(0, 50)}...);
                    } else {
                        const correctAnswerText = q.querySelector(input[value="${correct}"]).nextSibling.textContent.trim();
                        listItem.innerHTML = <span class="incorrect-answer">Вопрос ${questionNumber}: Неправильно.</span> Ваш ответ: ${selectedText}. Правильный ответ: ${correctAnswerText}. (${questionText.replace(/\s+/g, ' ').substring(0, 50)}...);
                    }
                } else {
                    const correctAnswerText = q.querySelector(input[value="${correct}"]).nextSibling.textContent.trim();
                    listItem.innerHTML = <span class="incorrect-answer">Вопрос ${questionNumber}: Ответ не выбран.</span> Правильный ответ: ${correctAnswerText}. (${questionText.replace(/\s+/g, ' ').substring(0, 50)}...);
                }

                answersList.appendChild(listItem);
            });

            scoreSpan.textContent = score;
            resultsDiv.style.display = 'block';
        });
    </script>

</body>
</html>
