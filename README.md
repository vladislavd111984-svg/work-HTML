# work-HTML

<!DOCTYPE html>
<html>
  <head>
    <title>Форма реєстрації</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
      <h1 class="title">Форма реєстрації </h1>
      <p id="currentTime"></p>
      <script src="script.js"></script>
  </body>
</html>

<rofm>
</form>
<label for="firstName">Ім'я:</label>
<input type="text" id="firstName">
<label for="email">Електронна пошта:</label>
<input type="email" id="email">
<label for="password">Пароль:</label>
<input type="password" id="password">
<label for="confirmPassword">Підтвердження паролю:</label>
<input type="password" id="confirmPassword">
<label for="age">Вік:</label>
<input type="number" id="age" min="1" max="100"
<label for="gender*">Стать:</*label>
<select id="gender">
    <option value="male">Чоловіча</option>
    <option value="female">Жіноча</option>
    <option value="other">Інша</option>
</select>

<label for="terms*">
    Я погоджуюсь з умовами використання
    <input type="checkbox" id="terms">
</label>

<button type="submit">Зареєструватися</button>

<link rel="stylesheet" htef="style.css">

<body 
    font-family: arial, sans-serief;
    background: #F7f7f7
    margin-left: 20px


form {
    width:500px
}

label {
    margin-bottom: 5px;
}
input, select {
    width: 100%;
    padding: 8px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

button {
    padding: 10px;
    background: #007bff;
    border: none;
    border-radius: 5px;
    color: #fff;
    font=size: 16px;
    cursor: pointer;
}

button:hover {
    background: #0056b3;
}

>
<!DOCTYPE html>
<html>
  <head>
    <title>Заповніть поля анкети</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
      <p id="currentTime"></p>
      <script src="script.js"></script>
<body>
    <h1 class="title">Заповніть поля анкети</h1>
    <form>
      
      
            <label for="name">Ваше ім'я</label>
            <input for="text" class="first_name" id="name">
        <br>
            <label for="name">Ваше прізвище</label>
            <input for="text" class="last_name" id="last_name">
  <br>
            <label for="email">Електронна пошта</label>
            <input for="email"  id="email">
            
            <p>Ваша стать:</p>
            <input type="radio" id="woman" value="woman" name="gender">
            <label for="woman">Жіноча</label>
            <input type="radio" id="man" value="man" name="gender">
            <label for="man">Чоловіча</label>
        <p>Оберіть види спорту, які вас цікавлять:</p>
            <input type="checkbox" id="football" name="sport"  >
            <label for="football">Футбол</label>
            <input type="checkbox" id="voleyball" name="sport"  >
            <label for="voleyball">Волейбол</label>
            <input type="checkbox" id="tenis" name="sport"  >
            <label for="tenis">Теніс</label>
            <input type="checkbox" id="hokey" name="sport"  >
            <label for="hokey">Хокей</label>
            <input type="checkbox" id="basketball" name="sport"  >
            <label for="basketball">Баскетбол</label>
            
            <button type="submit">Надіслати анкету</button>
            <button type="reset">Очистити бланк</button>
    
</form>
</body>
<body {
    margin: 0;
    padding: 20px;
    font-size: 18px;

    <!DOCTYPE html>
<html>
<body{
    height:100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}
.container{
    display: flex;
    justify-content: center;
    align-items: center;
    width: 50%;
    height: 30%;
    backgtound-color: lightblue;
}
.box{
    display: flex;
    justify-content: center;
    align-items: center;
    width: 50%;
    height: 30%;
    backgtound-color: coral;
    margin: 10px;
    font-size: 28px;
    color: white;
}
<body>
    <nav class="nav">
        <div class="logo">Логотип</div>
        <div class="nav-links">
            <a class="nav-links-item" href="#">Головна</a>
            <a class="nav-links-item" href="#">Про нас</a>
            <a class="nav-links-item" href="#">Послуги</a>
            <a class="nav-links-item" href="#">Контакти</a>
<div class="profile-card">
    <img src="cat.jpg" alt="Фото профілю" class="profile-image">
    <div class="profile-info">
        <h2 class="profile-name">Ім'я Користувача</h2>
        <p class="profile-description">Короткий опис профілю користувача.
            Тут може бути інформація про захоплення, професію тощо.</p>
        <div class="social-links">
            <a href="#" class="social-link">Facebook</a>
            <a href="#" class="social-link">Twitter</a>
            <a href="#" class="social-link">Instagram</a>
        </div>
    </div>
</div>
<body {
    font-family: Arial, sans-serif;
    backgtound-color: #f0f0f0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.profile-card {
    backgtound-color: #fff;
    border-radius: 10px;
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 30px 20px;
    width: 300px;
}

.profile-image {
    border-radius: 50%;
    width: 100px;
    height: 100px;
    object-fit: cover;
    margin-bottom: 20px;
}

.profile-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
}

.profile-name {
    font-size: 24px;
    margin: 0;
    color: #333;
}

.profile-description {
    font-size: 14px;
    color: #777;
    margin: 10px 0;
}

.social-links {
    display: flex;
    margin-top: 20px;
}

.social-link {
    text-decoration: none;
    padding: 0 10px;
    color: #007bff;
}

.social-link:hover {
    text-decoration: underline;
}
