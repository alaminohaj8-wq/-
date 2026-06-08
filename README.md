<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>تطبيق البجاوي</title>
    <style>
        body { font-family: sans-serif; background: #f0f2f5; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        .app-icon { width: 100px; border-radius: 15px; }
        #chat-box { width: 100%; max-width: 400px; height: 300px; background: white; border: 1px solid #ddd; overflow-y: scroll; padding: 10px; margin-top: 10px; }
        .input-area { margin-top: 10px; width: 100%; max-width: 400px; display: flex; }
        input { flex-grow: 1; padding: 10px; }
    </style>
</head>
<body>

    <img src="1000000753.png" class="app-icon">
    <h2>البجاوي</h2>
    
    <div id="chat-box"></div>
    <div class="input-area">
        <input type="text" id="msg" placeholder="اكتب رسالة...">
        <button onclick="send()">إرسال</button>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/9.0.0/firebase-app.js";
        import { getDatabase, ref, push, onValue } from "https://www.gstatic.com/firebasejs/9.0.0/firebase-database.js";

        // استبدل بالبيانات الخاصة بك
        const firebaseConfig = { /* بياناتك هنا */ };
        
        const app = initializeApp(firebaseConfig);
        const db = getDatabase(app);

        // إرسال رسالة
        window.send = () => {
            const msg = document.getElementById("msg").value;
            push(ref(db, 'messages/'), { text: msg });
            document.getElementById("msg").value = "";
        };

        // استقبال الرسائل لحظياً
        onValue(ref(db, 'messages/'), (snapshot) => {
            const chatBox = document.getElementById("chat-box");
            chatBox.innerHTML = "";
            snapshot.forEach((child) => {
                chatBox.innerHTML += `<div>${child.val().text}</div>`;
            });
        });
    </script>
</body>
</html>

