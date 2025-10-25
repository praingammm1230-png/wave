<!DOCTYPE html>  
<html lang="th">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>จีบนะ</title>  
    <style>  
        /* CSS สำหรับตกแต่งเว็บ */  
        body {  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            min-height: 100vh;  
            margin: 0;  
            font-family: 'Sarabun', sans-serif; /* ใช้ฟอนต์ที่อ่านง่าย */  
            /* พื้นหลังไล่ระดับสีเหมือนในวิดีโอ */  
            background: linear-gradient(135deg, #fde49d, #ffb6c1, #e0aaff);  
            text-align: center;  
            overflow: hidden; /* ป้องกันไม่ให้ปุ่มหนีออกนอกจอแล้วมี scrollbar */  
        }  
  
        .container {  
            background-color: rgba(255, 255, 255, 0.9); /* พื้นหลังสีขาวกึ่งโปร่งใส */  
            padding: 2rem 3rem;  
            border-radius: 20px;  
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);  
            max-width: 90%;  
        }  
  
        h1 {  
            font-size: 2rem;  
            color: #333;  
            margin-bottom: 2rem;  
        }  
  
        .button-container {  
            display: flex;  
            justify-content: center;  
            gap: 1rem; /* ระยะห่างระหว่างปุ่ม */  
            margin-top: 1rem;  
        }  
  
        /* สไตล์ของปุ่ม */  
        button {  
            font-family: 'Sarabun', sans-serif;  
            font-size: 1.1rem;  
            font-weight: bold;  
            padding: 0.8rem 1.5rem;  
            border: none;  
            border-radius: 50px; /* ทำให้ปุ่มมนๆ */  
            cursor: pointer;  
            transition: all 0.3s ease; /* ทำให้การเคลื่อนไหวสมูท */  
        }  
  
        /* ปุ่ม "ใช่" สีแดง */  
        #yes-button {  
            background-color: #ff4757;  
            color: white;  
        }  
  
        #yes-button:hover {  
            background-color: #e04050;  
            transform: scale(1.05); /* ขยายเล็กน้อยเมื่อเมาส์ชี้ */  
        }  
  
        /* ปุ่ม "ไม่" สีขาว */  
        #no-button {  
            background-color: #f1f1f1;  
            color: #555;  
            border: 2px solid #ddd;  
        }  
  
        /* คลาสนี้จะถูกเพิ่มเมื่อปุ่มหนี */  
        .runaway {  
            position: absolute; /* ทำให้ปุ่มลอยได้ */  
            transition: transform 0.3s ease, top 0.3s ease, left 0.3s ease; /* ทำให้การหนีสมูท */  
        }  
  
        /* ส่วนของหน้าจอที่แสดงเมื่อตอบตกลง (ซ่อนไว้ก่อน) */  
        .success-page {  
            display: none; /* ซ่อนไว้เป็นค่าเริ่มต้น */  
        }  
  
        .success-page h2 {  
            color: #ff4757;  
        }  
  
        .success-page p {  
            color: #555;  
            font-size: 1.1rem;  
        }  
  
        .success-page img {  
            max-width: 80%;  
            height: auto;  
            border-radius: 15px;  
            margin-top: 1rem;  
        }  
    </style>  
</head>  
<body>  
  
    <div class="container" id="question-container">  
        <h1>พรุ่งนี้พี่ไปหาได้มั้ย</h1>  
        <p style="color: #666; font-size: 0.9rem;">หนูจะเลือกอะไร 😜</p>  
        <div class="button-container">  
            <button id="yes-button">มาเลยยย ❤️</button>  
              
            <button id="no-button">ไม่ 💔</button>  
        </div>  
    </div>  
  
    <div class="container success-page" id="success-container">  
        <h2>เย่! ไปหาโมจิกานนนน 🎉</h2>  
        <p>ได้หยิกแก้มหนูแล้วสิ 🥰</p>  
        <img src="https://media.tenor.com/E-1_i3gNbrMAAAAi/milk-and-mocha.gif" alt="Milk and Mocha hugging">  
    </div>  
  
    <script>  
        // JavaScript สำหรับทำให้ปุ่มหนี  
          
        const noButton = document.getElementById('no-button');  
        const yesButton = document.getElementById('yes-button');  
        const questionContainer = document.getElementById('question-container');  
        const successContainer = document.getElementById('success-container');  
  
        // เมื่อเมาส์ไปโดนปุ่ม "ไม่"  
        noButton.addEventListener('mouseover', () => {  
            // เพิ่มคลาส .runaway เพื่อให้ปุ่มลอยได้  
            noButton.classList.add('runaway');  
            moveButton();  
        });  
  
        // เมื่อคลิกปุ่ม "ไม่" (เผื่อคลิกโดน)  
        noButton.addEventListener('click', () => {  
            alert("คลิกไม่โดนหรอก! 😜");  
            moveButton();  
        });  
          
        // เมื่อคลิกปุ่ม "ใช่"  
        yesButton.addEventListener('click', () => {  
            // ซ่อนหน้าคำถาม  
            questionContainer.style.display = 'none';  
            // แสดงหน้าสำเร็จ  
            successContainer.style.display = 'block';  
        });  
  
        // ฟังก์ชันสำหรับย้ายปุ่ม  
        function moveButton() {  
            // สุ่มตำแหน่งใหม่ในหน้าจอ  
            // vw (viewport width) = ความกว้างของหน้าจอ, vh (viewport height) = ความสูงของหน้าจอ  
            const newTop = Math.random() * (window.innerHeight - 50); // -50 เพื่อไม่ให้ปุ่มชิดขอบล่าง  
            const newLeft = Math.random() * (window.innerWidth - 100); // -100 เพื่อไม่ให้ปุ่มชิดขอบขวา  
  
            noButton.style.top = `${newTop}px`;  
            noButton.style.left = `${newLeft}px`;  
        }  
    </script>  
  
</body>  
</html>  
