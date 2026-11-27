# Express Server — JWT, Cookies, PUG та EJS

## Опис проєкту

Навчальний сервер, створений за допомогою Node.js та Express.js. Проєкт демонструє роботу з маршрутизацією, middleware, шаблонізаторами PUG та EJS, cookies, сесіями й авторизацією за допомогою JWT.

## Технології

- Node.js
- Express.js
- JavaScript (ES Modules)
- PUG
- EJS
- Cookie Parser
- JSON Web Token (JWT)
- bcryptjs
- dotenv
- HTML та CSS

## Встановлення та запуск

### 1. Клонування репозиторію

```bash
git clone https://github.com/llens202/home-work-63-express-jwt-cookies-static-files
```

### 2. Перехід до папки проєкту

```bash
cd home-work-63-express-jwt-cookies-static-files
```

### 3. Встановлення залежностей

```bash
npm install
```

### 4. Налаштування змінних середовища

Створіть файл `.env` у кореневій папці проєкту та додайте секретний ключ для JWT:

```env
JWT_SECRET=your_secret_key
```

Не публікуйте файл `.env` у репозиторії. Для реального застосунку використовуйте надійний випадковий секретний ключ.

### 5. Запуск сервера

```bash
node server.js
```

Сервер працює за адресою:

`http://localhost:3000`

## Основні можливості

### Маршрутизація

Сервер обробляє запити для головної сторінки, користувачів, статей, авторизації та налаштування теми оформлення.

### Шаблонізатори PUG та EJS

- PUG використовується для відображення сторінок користувачів.
- EJS використовується для відображення сторінок статей.

### Middleware

У проєкті використовуються middleware для:

- логування HTTP-запитів;
- обробки сесій;
- перевірки наявності заголовка авторизації;
- перевірки JWT;
- перевірки даних користувача;
- перевірки доступу до статей;
- обробки помилок.

### Авторизація за допомогою JWT

Реєстрація та вхід користувача реалізовані через окремі маршрути. Паролі хешуються за допомогою bcryptjs, а після успішної реєстрації або входу створюється JWT, який передається в cookie з параметром `httpOnly`.

### Cookies та тема оформлення

Сервер дозволяє зберігати вибрану тему оформлення (`light` або `dark`) у cookie та отримувати її значення.

### Статичні файли

Папка `public` містить CSS-файл для оформлення сторінок і favicon сайту.

## Основні маршрути

| Метод | Маршрут | Призначення |
|---|---|---|
| GET | `/` | Головна сторінка |
| GET | `/users` | Список користувачів |
| POST | `/users` | Створення користувача |
| GET | `/users/:userId` | Отримання користувача за ID |
| PUT | `/users/:userId` | Оновлення користувача |
| DELETE | `/users/:userId` | Видалення користувача |
| GET | `/articles` | Список статей |
| POST | `/articles` | Створення статті |
| GET | `/articles/:articleId` | Отримання статті за ID |
| PUT | `/articles/:articleId` | Оновлення статті |
| DELETE | `/articles/:articleId` | Видалення статті |
| POST | `/auth/register` | Реєстрація користувача |
| POST | `/auth/login` | Вхід користувача |
| GET | `/theme` | Отримання збереженої теми |
| POST | `/theme` | Збереження теми |

> Примітка: доступ до окремих маршрутів може обмежуватися middleware.

## Структура проєкту

```text
home-work-63-express-jwt-cookies-static-files/
├── controllers/
│   ├── articlesController.js
│   ├── authController.js
│   ├── rootController.js
│   ├── themeController.js
│   └── usersController.js
├── middlewares/
│   ├── authMiddleware.js
│   ├── basicAuth.js
│   ├── checkArticleAccess.js
│   ├── errorHandler.js
│   ├── logRequests.js
│   ├── sessionMiddleware.js
│   └── usersMiddleware.js
├── public/
│   ├── favicon.ico
│   └── styles.css
├── routes/
│   ├── articlesRoutes.js
│   ├── authRoutes.js
│   ├── themeRoutes.js
│   └── usersRoutes.js
├── views/
│   ├── articles/
│   │   ├── index.ejs
│   │   └── show.ejs
│   └── users/
│       ├── index.pug
│       └── show.pug
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

## Примітки

- Дані зареєстрованих користувачів зберігаються в пам'яті застосунку й не зберігаються після перезапуску сервера.
- Файл `.env` містить секретні налаштування та не повинен потрапляти до Git.
- Проєкт має навчальний характер і демонструє основні можливості Express.js та пов'язаних технологій.

## Репозиторій

[home-work-63-express-jwt-cookies-static-files](<URL_ВАШОГО_РЕПОЗИТОРІЮ>)
