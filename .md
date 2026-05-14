# Node.js + Express.js + MySQL2: MVC Architecture бүхий Backend Гарын Авлага

**Хэл:** Монгол  
**Түвшин:** Beginner → Intermediate  
**Төслийн сэдэв:** Өдөр тутмын хийх ажлын жагсаалт (Todo List) Backend API  
**Технологи:** Node.js, Express.js, MySQL2, JWT, bcryptjs, cookie-parser, nodemon

---

## Агуулгын Хүснэгт

1. [Төслийн Танилцуулга](#1-төслийн-танилцуулга)
2. [MVC Architecture гэж юу вэ?](#2-mvc-architecture-гэж-юу-вэ)
3. [Folder Structure](#3-folder-structure)
4. [Dependency Суулгах](#4-dependency-суулгах)
5. [Express Server Тохируулах](#5-express-server-тохируулах)
6. [Middleware гэж юу вэ?](#6-middleware-гэж-юу-вэ)
7. [MySQL Холболт Тохируулах](#7-mysql-холболт-тохируулах)
8. [Database болон Хүснэгт Үүсгэх](#8-database-болон-хүснэгт-үүсгэх)
9. [Хэрэглэгчийн Бүртгэл ба Нэвтрэлт](#9-хэрэглэгчийн-бүртгэл-ба-нэвтрэлт)
10. [JWT Implementation](#10-jwt-implementation)
11. [Route Protection — Authentication Middleware](#11-route-protection--authentication-middleware)
12. [Task CRUD API](#12-task-crud-api)
13. [7 Хоногийн Validation Logic](#13-7-хоногийн-validation-logic)
14. [Postman-аар Тестлэх](#14-postman-аар-тестлэх)
15. [Нийтлэг Алдаа ба Засах Арга](#15-нийтлэг-алдаа-ба-засах-арга)
16. [Аюулгүй Байдлын Зөвлөгөө](#16-аюулгүй-байдлын-зөвлөгөө)
17. [Төслийн Дүгнэлт](#17-төслийн-дүгнэлт)
18. [Цаашдын Сайжруулалт](#18-цаашдын-сайжруулалт)

---

## 1. Төслийн Танилцуулга

### Энэ гарын авлагаар юу сурах вэ?

Энэ гарын авлагаар та **бодит production-д ашиглагддаг** backend API системийг эхнээс нь бариж сурна. Энгийнээр хэлбэл, та өдөр бүр ашигладаг аппуудын "арын тал" — серверийн хэсгийг хэрхэн бичихийг сурна.

### Манай систем юу хийх вэ?

Бид **"Өдөр тутмын хийх ажлын жагсаалт"** гэсэн backend API хийнэ. Энэ систем:

- Хэрэглэгч **бүртгүүлэх** боломжтой
- Хэрэглэгч **нэвтрэх** (login) боломжтой
- Нэвтэрсэн хэрэглэгч **өөрийн task-уудыг** харах, нэмэх, өөрчлөх, устгах боломжтой
- Нэг хэрэглэгч **өөр хүний task-ийг харах боломжгүй** (хувийн нууцлал)
- Task-ийн deadline **хамгийн ихдээ 7 хоног** дотор байна

### Backend API гэж юу вэ?

Frontend (браузер, мобайл апп) болон database хооронд **зуучлагч** үүрэг гүйцэтгэдэг сервер програм. Frontend нь `HTTP request` илгээхэд backend хүлээн авч, database-тэй харилцаж, `JSON response` буцааж өгдөг.

```
[Клиент/Browser] ←→ [Backend API сервер] ←→ [MySQL Database]
```

### Яагаад Node.js + Express.js?

- **Node.js**: JavaScript-ийг серверт ажиллуулдаг орчин. Хурдан, хөнгөн.
- **Express.js**: Node.js дээр суурилсан web framework. Route, middleware бичихэд хялбар болгодог.
- **MySQL2**: MySQL database-тэй Node.js-ээс харилцах package.

---

## 2. MVC Architecture гэж юу вэ?

### MVC тайлбар

**MVC** гэдэг нь **Model–View–Controller** гэсэн үгийн товчлол. Энэ нь кодоо **3 хэсэгт хуваах** дизайн загвар (design pattern) юм.

```
M - Model      → Database-тэй ажилладаг хэсэг (өгөгдөл)
V - View       → Хэрэглэгчид харагддаг хэсэг (манайд JSON response)
C - Controller → Логик бичдэг хэсэг (M болон V-ийг холбодог)
```

### Яагаад MVC ашигладаг вэ?

Хэрвээ та бүх кодоо нэг файлд бичвэл:

- 500+ мөр кодыг уншиж, ойлгох **маш хэцүү** болно
- Нэг хэсгийг өөрчлөхөд **бусад хэсэгт нөлөөлдөг**
- Багаар ажиллахад **маш хэцүү**

MVC ашигласнаар:

- Код **цэвэр, унших хялбар** болно
- Нэг хэсгийг өөрчлөхөд **бусдад нөлөөлөхгүй**
- **Олон хүн** хамтран ажиллахад тохиромжтой

### MVC-ийн урсгал (Flow)

Хэрэглэгч `GET /tasks` гэсэн request илгээхэд яг юу болдог вэ?

```
1. Request ирнэ:    [Browser/Postman] → GET /tasks
2. Router:          routes/task.routes.js → "Энэ route-ийг Controller руу дамжуул"
3. Middleware:      auth.middleware.js → "JWT token хүчинтэй юу? Шалга"
4. Controller:      task.controller.js → "Database-аас task-уудыг авч ир"
5. Model:           task.model.js → "SQL query ажиллуул"
6. Database:        MySQL → Өгөгдөл буцаана
7. Response:        res.json([...tasks]) → Browser руу JSON буцаана
```

### Backend MVC-д View хэсэг хаана байдаг вэ?

Backend API хийхдээ бид HTML рендер хийдэггүй. Тиймээс "View" гэдэг нь манайд `res.json()` буюу **JSON хариу** болно. Жинхэнэ View нь frontend (React, Vue гэх мэт) дээр байна.

---

## 3. Folder Structure

Доорх бол манай төслийн бүтэн folder бүтэц:

```
todo-api/
│
├── src/
│   ├── config/
│   │   └── db.js                  ← MySQL pool connection
│   │
│   ├── controllers/
│   │   ├── auth.controller.js     ← Register, Login логик
│   │   └── task.controller.js     ← Task CRUD логик
│   │
│   ├── middleware/
│   │   └── auth.middleware.js     ← JWT шалгах middleware
│   │
│   ├── models/
│   │   ├── user.model.js          ← Users хүснэгттэй ажилладаг SQL
│   │   └── task.model.js          ← Tasks хүснэгттэй ажилладаг SQL
│   │
│   ├── routes/
│   │   ├── auth.routes.js         ← /api/auth/* routes
│   │   └── task.routes.js         ← /api/tasks/* routes
│   │
│   └── app.js                     ← Express app тохиргоо
│
├── .env                           ← Нууц тохиргоо (git-д оруулахгүй!)
├── .gitignore                     ← Git-д upload хийхгүй файлуудын жагсаалт
├── package.json                   ← Төслийн тодорхойлолт, dependency-ууд
└── server.js                      ← Серверийг эхлүүлдэг файл
```

### app.js болон server.js ялгаа

Энэ хоёр файлыг ялгах нь **маш чухал** зарчим:

**`app.js`** — Express application-ийн **тохиргоо**:
```
- Middleware-уудыг холбоно
- Route-уудыг холбоно
- Error handler-ийг тохируулна
- Гэхдээ серверийг ЭХЛҮҮЛДЭГГҮЙ
```

**`server.js`** — Серверийг **ажиллуулдаг** файл:
```
- app.js-ийг импортлоно
- PORT-ийг тохируулна
- app.listen() дуудна — сервер эхэлнэ
```

**Яагаад ингэж хувааж байгаа вэ?**

Тестлэх үед `server.js`-ийг ажиллуулахгүйгээр зөвхөн `app.js`-ийг import хийх боломжтой болдог. Мөн production-д deploy хийхэд хялбар болдог.

---

## 4. Dependency Суулгах

### Алхам 1: Шинэ folder үүсгэж, project эхлүүлэх

```bash
mkdir todo-api
cd todo-api
npm init -y
```

**Тайлбар:**
- `mkdir todo-api` — "todo-api" нэртэй folder үүсгэнэ
- `cd todo-api` — тэр folder руу орно
- `npm init -y` — `package.json` файл үүсгэнэ (`-y` нь бүх асуултад "тийм" гэж хариулна)

### Алхам 2: Үндсэн package-уудыг суулгах

```bash
npm install express mysql2 bcryptjs jsonwebtoken cookie-parser dotenv
```

**Тайлбар — юу суулгаж байна вэ?**

| Package | Үүрэг |
|---|---|
| `express` | Web framework — route, middleware бичихэд |
| `mysql2` | MySQL database-тэй холбогдоход |
| `bcryptjs` | Нууц үгийг hash хийхэд (шифрлэх) |
| `jsonwebtoken` | JWT token үүсгэх, шалгахад |
| `cookie-parser` | Cookie уншихад |
| `dotenv` | `.env` файлаас нууц тохиргоо уншихад |

### Алхам 3: Development tool суулгах

```bash
npm install --save-dev nodemon
```

**Тайлбар:**
- `nodemon` — файл хадгалах бүрт серверийг автоматаар дахин эхлүүлдэг. Хөгжүүлэлтийг хялбарчилдаг.
- `--save-dev` — зөвхөн development (хөгжүүлэлт) үед ашиглана, production-д биш.

### Алхам 4: package.json скриптүүд тохируулах

`package.json` файлыг нээж `"scripts"` хэсгийг өөрчил:

```json
{
  "name": "todo-api",
  "version": "1.0.0",
  "description": "Өдөр тутмын хийх ажлын жагсаалт Backend API",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.6",
    "dotenv": "^16.0.3",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0",
    "mysql2": "^3.2.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

**Тайлбар:**
- `npm start` — production сервер эхлүүлнэ
- `npm run dev` — development (nodemon) сервер эхлүүлнэ — файл өөрчлөхөд автоматаар reload хийнэ

### Алхам 5: .env файл үүсгэх

Төслийн root дотор `.env` файл үүсгэж дараах мөрүүдийг бич:

```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tanii_mysql_nuuts_ug
DB_NAME=todo_db
JWT_SECRET=энэ_маш_урт_нууц_тугалга_байх_ёстой_12345!
JWT_EXPIRES_IN=7d
```

**Тайлбар:**
- `PORT` — Сервер ямар port дээр ажиллах вэ
- `DB_HOST` — MySQL сервер хаана байна (localhost = өөрийн компьютер)
- `DB_USER` / `DB_PASSWORD` — MySQL нэвтрэх мэдээлэл
- `DB_NAME` — Ашиглах database-ийн нэр
- `JWT_SECRET` — JWT token гарын үсэг хийхэд ашиглах нууц түлхүүр. **Урт, санамсаргүй байх ёстой!**
- `JWT_EXPIRES_IN` — Token хэдий хугацааны дараа хүчинтэй байхаа болих вэ (`7d` = 7 хоног)

### Алхам 6: .gitignore файл үүсгэх

```
node_modules/
.env
```

**Тайлбар:** Эдгээр файлыг GitHub-д upload хийхгүй байхын тулд хасна. `.env` нь нууц мэдээлэл агуулдаг тул онцгойлон хасах хэрэгтэй!

### Алхам 7: src дотор folder бүтэц үүсгэх

```bash
mkdir -p src/config src/controllers src/middleware src/models src/routes
```

---

## 5. Express Server Тохируулах

### server.js файл

```javascript
// server.js
// Энэ файл серверийг эхлүүлдэг гол цэг (entry point)

// dotenv-ийг хамгийн эхэнд дуудна — .env файлаас тохиргоог уншина
require('dotenv').config();

// app.js-ийг импортлоно — Express application объект
const app = require('./src/app');

// PORT-ийг .env файлаас унш, байхгүй бол 3000 ашигла
const PORT = process.env.PORT || 3000;

// Сервер дуртай port дээр "сонсож" эхэлнэ
app.listen(PORT, () => {
  console.log(`✅ Сервер амжилттай эхэллээ! Port: ${PORT}`);
  console.log(`🌐 URL: http://localhost:${PORT}`);
});
```

**Тайлбар:**
- `require('dotenv').config()` — `.env` файлаа уншиж, `process.env.PORT` гэх мэт хэлбэрээр ашиглах боломж олгоно
- `app.listen(PORT, callback)` — Тодорхой port дээр хүсэлт хүлээн авч эхэлнэ. Callback нь сервер амжилттай эхэлмэгц ажиллана.

---

### app.js файл

```javascript
// src/app.js
// Express application-ийн тохиргоо. Сервер эхлүүлдэггүй — зөвхөн тохируулна.

const express = require('express');
const cookieParser = require('cookie-parser');

// Route файлуудыг импортлоно
const authRoutes = require('./routes/auth.routes');
const taskRoutes = require('./routes/task.routes');

// express() — Express application үүсгэнэ
// Энэ нь бүх зүйлийн суурь болох "app" объект
const app = express();

// =====================================================
// MIDDLEWARE-УУД (дэлгэрэнгүй тайлбар 6-р хэсэгт)
// =====================================================

// express.json() — JSON форматтай request body-ийг уншихад
// Жишээ: POST /users body дотор {"username": "bat"} байвал req.body.username авна
app.use(express.json());

// express.urlencoded() — HTML form-оос илгээсэн өгөгдөл уншихад
// extended: true → nested объект дэмжинэ
app.use(express.urlencoded({ extended: true }));

// cookie-parser — HTTP cookie уншихад
// Жишээ: req.cookies.token гэж авна
app.use(cookieParser());

// =====================================================
// ROUTES — URL path-ийг controller-тэй холбоно
// =====================================================

// /api/auth/* → authRoutes руу дамжуул
// Жишээ: POST /api/auth/register → authRoutes доторх /register route руу
app.use('/api/auth', authRoutes);

// /api/tasks/* → taskRoutes руу дамжуул
app.use('/api/tasks', taskRoutes);

// =====================================================
// 404 HANDLER — Тохирох route олдоогүй үед
// =====================================================
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: `${req.method} ${req.originalUrl} — Энэ route олдсонгүй`
  });
});

// =====================================================
// GLOBAL ERROR HANDLER — Ямар ч алдаа гарсан энд ирнэ
// =====================================================
// 4 параметр байх ёстой — Express error handler-ийн стандарт
app.use((err, req, res, next) => {
  console.error('⚠️ Алдаа:', err.message);
  res.status(err.status || 500).json({
    success: false,
    message: err.message || 'Серверт алдаа гарлаа'
  });
});

// app объектыг export хийж server.js-д ашиглуулна
module.exports = app;
```

---

### express() гэж юу вэ?

```javascript
const express = require('express');
const app = express();
```

`express()` дуудахад **Express application** объект үүснэ. Энэ `app` объект нь:
- Route бүртгэдэг (`app.get()`, `app.post()` гэх мэт)
- Middleware нэмдэг (`app.use()`)
- Серверийг эхлүүлдэг (`app.listen()`)

Доорх `app` гэсэн хувьсагч **бүх зүйлийн удирдлагын цэг** болно.

---

### express.use() гэж юу вэ?

```javascript
app.use(middleware);               // Бүх route-д ажиллана
app.use('/api', middleware);       // Зөвхөн /api-ээр эхэлсэн route-д
app.use('/api/auth', authRoutes);  // /api/auth/* route-уудыг authRoutes руу дамжуул
```

`app.use()` нь **middleware болон route-ийг бүртгэдэг** арга. "Энэ middleware-ийг ашигла" гэсэн утгатай. Дуудах дарааллаар ажилладаг — **дараалал чухал!**

---

### express.json() гэж юу вэ?

```javascript
app.use(express.json());
```

HTTP request-ийн `body` хэсэгт JSON өгөгдөл байвал уншиж, `req.body` болгодог **built-in middleware**.

**Жишээ:**
```
POST /api/auth/register
Content-Type: application/json
Body: {"username": "Bat", "password": "123456"}
```
Энэ middleware байхгүй бол `req.body` нь `undefined` байна. Байвал `req.body.username` → `"Bat"` гэж авна.

---

### express.urlencoded() гэж юу вэ?

```javascript
app.use(express.urlencoded({ extended: true }));
```

HTML `<form>` submit хийхэд `Content-Type: application/x-www-form-urlencoded` форматтай өгөгдөл ирдэг. Энэ middleware тэр өгөгдлийг уншиж `req.body` болгоно.

`extended: true` гэдэг нь `name[first]=Bat&name[last]=Gantulga` гэх мэт **nested (W давхар) объект** дэмжинэ гэсэн үг.

API хийхдээ ихэвчлэн `express.json()` л хэрэгтэй болдог. Гэхдээ хоёуланг нь нэмэх нь аюулгүй.

---

### express.Router() гэж юу вэ?

```javascript
const router = express.Router();
router.get('/tasks', controller.getTasks);
router.post('/tasks', controller.createTask);
module.exports = router;
```

`express.Router()` нь **mini application** буюу жижиг route бүлэглэгч. Том системд route-уудыг файлаар хуваахад ашигладаг.

**Яагаад Router ашигладаг вэ?**

```javascript
// Router БАЙХГҮЙ бол (муу хэлбэр):
app.get('/api/auth/register', ...);
app.post('/api/auth/login', ...);
app.get('/api/tasks', ...);
app.post('/api/tasks', ...);
app.put('/api/tasks/:id', ...);
// Бүгд нэг файлд → маш их код, уншихад хэцүү

// Router БАЙГАА бол (сайн хэлбэр):
// auth.routes.js дотор:
router.post('/register', ...);
router.post('/login', ...);

// task.routes.js дотор:
router.get('/', ...);
router.post('/', ...);
router.put('/:id', ...);

// app.js дотор:
app.use('/api/auth', authRoutes);  // цэвэр, богино
app.use('/api/tasks', taskRoutes);
```

---

## 6. Middleware гэж юу вэ?

### Middleware тайлбар

**Middleware** гэдэг нь request ирж, response буцаах хооронд **дундуур дайрч өнгөрдөг функц** юм.

```
Request → [middleware 1] → [middleware 2] → [middleware 3] → Controller → Response
```

Middleware нь `(req, res, next)` гурван параметр авна:
- `req` — Хүсэлтийн объект (юу ирэв?)
- `res` — Хариуны объект (юу буцаах вэ?)
- `next` — Дараагийн middleware рүү шилжих функц

**`next()` дуудаагүй бол дараагийн middleware/controller ажиллахгүй!**

---

### Custom Middleware жишээ

#### Жишээ 1: Logger Middleware — Бүх хүсэлтийг log хийнэ

```javascript
// src/middleware/logger.middleware.js

const logger = (req, res, next) => {
  // Хүсэлтийн цаг, арга, URL-ийг console-д хэвлэнэ
  const time = new Date().toISOString();
  console.log(`[${time}] ${req.method} ${req.url}`);

  // ЗААВАЛ next() дуудах ёстой, эс бол дараагийн зүйл ажиллахгүй
  next();
};

module.exports = logger;
```

**app.js-д нэмэх:**
```javascript
const logger = require('./middleware/logger.middleware');
app.use(logger); // Бүх route-д ажиллана
```

---

#### Жишээ 2: Authentication Middleware — JWT шалгана

Энэ middleware нь "Хэрэглэгч нэвтэрсэн үү?" гэдгийг шалгана. Дэлгэрэнгүй нь 11-р хэсэгт байна.

---

### req объект гэж юу вэ?

`req` (request) нь клиентээс ирсэн **бүх мэдээлэл** агуулсан объект.

```javascript
// Дэлгэрэнгүй жишээ:

app.post('/example/:id', (req, res) => {

  // req.params — URL дахь :параметр утгууд
  // URL: /example/42 бол req.params.id === "42"
  console.log(req.params);     // { id: "42" }
  console.log(req.params.id);  // "42"

  // req.query — URL-ийн ? дараах query string утгууд
  // URL: /example/42?page=2&limit=10
  console.log(req.query);        // { page: "2", limit: "10" }
  console.log(req.query.page);   // "2"

  // req.body — POST/PUT request-ийн body дахь өгөгдөл
  // Body: {"title": "Даалгавар 1", "description": "Тайлбар"}
  console.log(req.body);             // { title: "Даалгавар 1", description: "Тайлбар" }
  console.log(req.body.title);       // "Даалгавар 1"

  // req.headers — HTTP header-ууд
  console.log(req.headers);
  console.log(req.headers['authorization']); // "Bearer eyJhbGci..."

  // req.cookies — Cookie-ууд (cookie-parser шаардлагатай)
  console.log(req.cookies);        // { token: "eyJhbGci..." }
  console.log(req.cookies.token);  // "eyJhbGci..."

  // req.method — HTTP арга
  console.log(req.method);  // "POST"

  // req.url — Хүсэлтийн URL
  console.log(req.url);  // "/example/42?page=2&limit=10"

  // req.ip — Клиентийн IP хаяг
  console.log(req.ip);  // "::1" (localhost)

  // Middleware-ээс дамжсан нэмэлт өгөгдөл
  // auth middleware нь req.user-ийг нэмдэг (дараа харна)
  console.log(req.user);  // { id: 1, username: "Bat" }
});
```

---

### res объект гэж юу вэ?

`res` (response) нь клиент рүү **хариу илгээхэд** ашигладаг объект.

```javascript
app.get('/example', (req, res) => {

  // res.json() — JSON өгөгдөл буцаана, Content-Type автоматаар application/json болно
  res.json({ success: true, data: "Мэдээлэл" });

  // res.send() — Текст, HTML, Buffer буцаана
  res.send("Сайн уу, дэлхий!");
  res.send("<h1>HTML хариу</h1>");

  // res.status() — HTTP status код тохируулна, chain хийж болно
  res.status(404).json({ message: "Олдсонгүй" });
  res.status(201).json({ message: "Амжилттай үүслээ" });

  // res.cookie() — Cookie тохируулна
  res.cookie('token', 'eyJhbGci...', {
    httpOnly: true,   // JavaScript-ээс хандаж чадахгүй (аюулгүй)
    maxAge: 7 * 24 * 60 * 60 * 1000  // 7 хоног millisecond-ээр
  });

  // res.clearCookie() — Cookie устгана
  res.clearCookie('token');

  // res.redirect() — Өөр URL руу чиглүүлнэ
  res.redirect('/api/auth/login');

  // res.set() — Header тохируулна
  res.set('Content-Type', 'application/json');
});
```

---

### req.params, req.query, req.body ялгаа

| Утга | Хаанаас ирдэг | Жишээ URL/Body |
|---|---|---|
| `req.params.id` | URL path дотроос | `/tasks/42` → `id = "42"` |
| `req.query.page` | URL-ийн ? дараас | `/tasks?page=2` → `page = "2"` |
| `req.body.title` | Request body-оос | `{"title": "Шинэ даалгавар"}` |

---

### HTTP Status Code-ууд

HTTP status code нь хариуны **төлөв байдлыг** илэрхийлдэг тоо:

| Код | Утга | Хэзээ ашигладаг |
|---|---|---|
| `200` | OK | Амжилттай GET, PUT |
| `201` | Created | Шинэ өгөгдөл амжилттай үүссэн (POST) |
| `204` | No Content | DELETE амжилттай, буцаах зүйл алга |
| `400` | Bad Request | Хэрэглэгч буруу өгөгдөл илгээсэн |
| `401` | Unauthorized | Нэвтрээгүй хэрэглэгч (token алга/буруу) |
| `403` | Forbidden | Нэвтэрсэн ч эрх байхгүй |
| `404` | Not Found | Хайж буй зүйл олдсонгүй |
| `409` | Conflict | Давхардал (бүртгэлтэй email давхцсан) |
| `422` | Unprocessable Entity | Validation алдаа |
| `500` | Internal Server Error | Серверт гэнэтийн алдаа гарсан |

---

## 7. MySQL Холболт Тохируулах

### mysql2 package гэж юу вэ?

`mysql2` нь Node.js-ийг MySQL database-тэй **харилцуулдаг** package. Гол онцлогууд:
- **Promise/async-await** дэмжинэ
- **Connection Pool** дэмжинэ — олон холболтыг удирдана
- `mysql` package-ийн сайжруулсан хувилбар

### Connection Pool гэж юу вэ?

**Тайлбар:** Imagine кофе шоп нэг кассын машинтай байна. Олон хүн зэрэг ирвэл дараалал болно. Харин **3 кассын машин** (pool) байвал зэрэг 3 хүнд үйлчилж чадна.

Database connection pool мөн адил:
- Сервер эхлэхэд **урьдчилан** тодорхой тооны database холболт нээдэг
- Request ирхэд **боломжтой холболтыг** авч ашигладаг
- Дуусмагц **буцааж тавьдаг** — дахин ашиглагдана
- Ашигтай тал: **Хурдан** (холболт нээх хугацаа алддаггүй), **Хэмнэлттэй** (хэт олон холболт нэгэн зэрэг нээдэггүй)

### src/config/db.js

```javascript
// src/config/db.js
// MySQL database-тэй холбогдох pool тохиргоо

const mysql = require('mysql2');

// createPool() — Connection pool үүсгэнэ
// createConnection()-оос ялгаа: pool нь олон request-ийг зэрэг дааж чадна
const pool = mysql.createPool({
  host: process.env.DB_HOST,         // MySQL сервер хаяг (localhost)
  user: process.env.DB_USER,         // MySQL нэвтрэх нэр
  password: process.env.DB_PASSWORD, // MySQL нууц үг
  database: process.env.DB_NAME,     // Ашиглах database нэр
  waitForConnections: true,          // Холболт дүүрвэл хүлээх үү? (true = тийм)
  connectionLimit: 10,               // Нэгэн зэрэг хамгийн их 10 холболт
  queueLimit: 0,                     // Хүлээх дарааллын хязгаар (0 = хязгааргүй)
  timezone: '+08:00',                // MySQL сервер цагийн бүс (Улаанбаатар UTC+8)
});

// pool.promise() — async/await ашиглах боломж олгоно
// Үүнгүйгээр callback хэлбэрт ажиллана — async/await-тай ажиллахад тохиромжгүй
const promisePool = pool.promise();

// Холболтыг шалгах — сервер эхлэхэд нэг удаа холбогдож туршина
pool.getConnection((err, connection) => {
  if (err) {
    console.error('❌ MySQL холболт амжилтгүй:', err.message);
    return;
  }
  console.log('✅ MySQL database амжилттай холбогдлоо!');
  // Ашигласан холболтыг буцааж тавина — pool дахин ашиглаж чадна
  connection.release();
});

// promisePool-ийг export хийнэ — бусад файлд ашиглагдана
module.exports = promisePool;
```

**Тайлбар:**
- `mysql.createPool()` нь **pool** үүсгэнэ. `createConnection()` бол дан нэг холболт.
- `.promise()` нь callback-аас **async/await** хэлбэрт шилжүүлнэ
- `connection.release()` нь ашигласан холболтыг **pool руу буцаана** — хаадаггүй, харин сулладаг

---

## 8. Database болон Хүснэгт Үүсгэх

### MySQL-д нэвтрэж database үүсгэх

```bash
mysql -u root -p
```

MySQL-ийн command line-д дараах SQL-ийг ажиллуул:

```sql
-- Шинэ database үүсгэнэ
CREATE DATABASE IF NOT EXISTS todo_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

-- Үүсгэсэн database-ийг ашиглана
USE todo_db;
```

**Тайлбар:**
- `utf8mb4` — Монгол тэмдэгт, emoji дэмжих encoding
- `utf8mb4_unicode_ci` — Case-insensitive харьцуулалт

---

### users хүснэгт үүсгэх

```sql
CREATE TABLE IF NOT EXISTS users (
  id         INT           NOT NULL AUTO_INCREMENT,  -- Автоматаар нэмэгдэх ID
  username   VARCHAR(50)   NOT NULL UNIQUE,           -- Нэр, давтагдашгүй
  email      VARCHAR(100)  NOT NULL UNIQUE,           -- Email, давтагдашгүй
  password   VARCHAR(255)  NOT NULL,                  -- bcrypt hash — урт байх ёстой
  created_at TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP, -- Бүртгүүлсэн огноо

  PRIMARY KEY (id)  -- id нь үндсэн түлхүүр
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Тайлбар:**
- `AUTO_INCREMENT` — Шинэ мөр нэмэхэд `id` автоматаар `1, 2, 3...` болно
- `UNIQUE` — Давтагдах утга оруулахыг хориглоно (нэг email хоёр хэрэглэгчид байж болохгүй)
- `VARCHAR(255)` — Bcrypt hash нь 60 тэмдэгт болдог ч 255 үлдээх нь зөв дадал
- `DEFAULT CURRENT_TIMESTAMP` — Мөр нэмэх үеийн одоогийн цагийг автоматаар оруулна

---

### tasks хүснэгт үүсгэх

```sql
CREATE TABLE IF NOT EXISTS tasks (
  id          INT           NOT NULL AUTO_INCREMENT,
  title       VARCHAR(200)  NOT NULL,                          -- Даалгаврын гарчиг
  description TEXT,                                            -- Дэлгэрэнгүй тайлбар (optional)
  deadline    DATETIME      NOT NULL,                          -- Дуусах хугацаа
  user_id     INT           NOT NULL,                          -- Хэний task вэ
  created_at  TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (id),

  -- Foreign key: user_id нь users.id-тэй холбоотой
  -- Хэрэглэгч устгагдвал түүний task-ууд мөн устгагдана (CASCADE)
  CONSTRAINT fk_task_user
    FOREIGN KEY (user_id) REFERENCES users(id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Тайлбар:**
- `FOREIGN KEY (user_id) REFERENCES users(id)` — `user_id` нь `users` хүснэгтийн `id`-тэй холбоотой
- `ON DELETE CASCADE` — Хэрэглэгч устгагдвал түүний бүх task автоматаар устгагдана
- `TEXT` — Урт тексттэй хэсэг (VARCHAR-аас илүү урт агуулж чадна)

---

## 9. Хэрэглэгчийн Бүртгэл ба Нэвтрэлт

### Authentication Flow (Алхам алхмаар)

```
БҮРТГЭЛ (Register):
1. POST /api/auth/register → { username, email, password }
2. Email давхардаж байна уу? Шалга
3. Нууц үгийг bcrypt-ээр hash хий
4. Database-д хадгала
5. { success: true, message: "Бүртгэл амжилттай" } буцаа

НЭВТРЭЛТ (Login):
1. POST /api/auth/login → { email, password }
2. Email-ээр хэрэглэгчийг хайж ол
3. bcrypt.compare() — нууц үгийг шалга
4. JWT token үүсгэ
5. Token-ийг cookie-д хадгала
6. { success: true, token, user } буцаа

ДАРААГИЙН ХҮСЭЛТҮҮД:
1. Cookie-оос token уншина
2. JWT verify хийнэ
3. Token хүчинтэй бол req.user-д хэрэглэгчийн мэдээлэл нэмнэ
4. Controller ажиллана
```

---

### src/models/user.model.js

```javascript
// src/models/user.model.js
// Users хүснэгттэй ажиллах бүх SQL query-үүд

const db = require('../config/db');

const UserModel = {

  /**
   * Email-ээр хэрэглэгч хайх
   * @param {string} email
   * @returns {object|null} Хэрэглэгч объект эсвэл null
   */
  async findByEmail(email) {
    // db.execute() нь SQL query ажиллуулна
    // ? нь placeholder — SQL injection-оос хамгаалдаг
    // [email] нь ? дээр орлуулах утга
    const [rows] = await db.execute(
      'SELECT * FROM users WHERE email = ? LIMIT 1',
      [email]
    );
    // rows нь массив → [хэрэглэгч_объект] эсвэл []
    // rows[0] нь эхний хэрэглэгч, байхгүй бол undefined
    return rows[0] || null;
  },

  /**
   * ID-аар хэрэглэгч хайх (нууц үгийг буцаадаггүй — аюулгүй)
   * @param {number} id
   */
  async findById(id) {
    // SELECT-д password оруулахгүй байгааг анхаар — хариуд буцаагдахгүй
    const [rows] = await db.execute(
      'SELECT id, username, email, created_at FROM users WHERE id = ? LIMIT 1',
      [id]
    );
    return rows[0] || null;
  },

  /**
   * Шинэ хэрэглэгч үүсгэх
   * @param {object} userData - { username, email, password (hashed) }
   * @returns {number} Шинэ хэрэглэгчийн ID
   */
  async create({ username, email, password }) {
    const [result] = await db.execute(
      'INSERT INTO users (username, email, password) VALUES (?, ?, ?)',
      [username, email, password]
    );
    // result.insertId нь автоматаар үүссэн ID
    return result.insertId;
  },
};

module.exports = UserModel;
```

**MySQL Query Тайлбар:**

`db.execute(sql, [params])` буцаадаг утга:
```javascript
const [rows, fields] = await db.execute('SELECT ...', [...]);
// rows   → Илэрсэн мөрүүдийн массив: [{id:1, ...}, {id:2, ...}]
// fields → Баганын мэдээлэл (ихэвчлэн ашиглахгүй)

const [result] = await db.execute('INSERT ...', [...]);
// result.insertId    → Шинэ мөрийн ID
// result.affectedRows → Хэдэн мөр нөлөөлсөн
```

---

### src/controllers/auth.controller.js

```javascript
// src/controllers/auth.controller.js
// Register болон Login логик

const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const UserModel = require('../models/user.model');

const AuthController = {

  /**
   * POST /api/auth/register
   * Шинэ хэрэглэгч бүртгүүлэх
   */
  async register(req, res) {
    // try/catch — async операцийн алдааг барихад
    try {
      // req.body-оос шаардлагатай талбаруудыг авна
      const { username, email, password } = req.body;

      // ── Validation ──
      // Шаардлагатай талбарууд бүгд байна уу?
      if (!username || !email || !password) {
        return res.status(400).json({
          success: false,
          message: 'username, email, password бүгд шаардлагатай'
        });
      }

      // Нууц үгийн урт шалга
      if (password.length < 6) {
        return res.status(400).json({
          success: false,
          message: 'Нууц үг дор хаяж 6 тэмдэгттэй байх ёстой'
        });
      }

      // ── Email давхардал шалгах ──
      const existingUser = await UserModel.findByEmail(email);
      if (existingUser) {
        return res.status(409).json({
          success: false,
          message: 'Энэ email бүртгэлтэй байна'
        });
      }

      // ── Нууц үгийг Hash хийх ──
      // bcrypt.hash(нууц_үг, давталтын_тоо)
      // 12 → хэдэн удаа hash хийх вэ? Их байх тусам аюулгүй ч удаан
      // 10-12 нь production-д тохиромжтой
      const hashedPassword = await bcrypt.hash(password, 12);

      // ── Database-д хадгалах ──
      const userId = await UserModel.create({
        username,
        email,
        password: hashedPassword // Plain нууц үг БИШ, hash хийсэн хувилбар
      });

      // 201 Created — шинэ зүйл амжилттай үүссэн
      return res.status(201).json({
        success: true,
        message: 'Бүртгэл амжилттай!',
        data: { id: userId, username, email }
      });

    } catch (error) {
      console.error('Register алдаа:', error);
      return res.status(500).json({
        success: false,
        message: 'Бүртгэлд алдаа гарлаа'
      });
    }
  },

  /**
   * POST /api/auth/login
   * Хэрэглэгч нэвтрэх
   */
  async login(req, res) {
    try {
      const { email, password } = req.body;

      // ── Validation ──
      if (!email || !password) {
        return res.status(400).json({
          success: false,
          message: 'Email болон нууц үг шаардлагатай'
        });
      }

      // ── Хэрэглэгч хайх ──
      const user = await UserModel.findByEmail(email);
      if (!user) {
        // Аюулгүй байдлын зорилгоор "email буруу" гэж хэлдэггүй
        return res.status(401).json({
          success: false,
          message: 'Email эсвэл нууц үг буруу'
        });
      }

      // ── Нууц үг шалгах ──
      // bcrypt.compare(оруулсан_нууц_үг, database_дахь_hash)
      // Hash буцаагаад plain text болгодоггүй — харьцуулж шалгана
      const isPasswordValid = await bcrypt.compare(password, user.password);
      if (!isPasswordValid) {
        return res.status(401).json({
          success: false,
          message: 'Email эсвэл нууц үг буруу'
        });
      }

      // ── JWT Token үүсгэх ──
      // jwt.sign(payload, нууц_түлхүүр, тохиргоо)
      // payload: Token дотор хадгалагдах мэдээлэл
      const token = jwt.sign(
        { id: user.id, email: user.email }, // Payload — шаардлагатай хамгийн бага мэдээлэл
        process.env.JWT_SECRET,              // Нууц түлхүүр (.env-ээс)
        { expiresIn: process.env.JWT_EXPIRES_IN || '7d' } // Хугацаа
      );

      // ── Token-ийг Cookie-д хадгалах ──
      res.cookie('token', token, {
        httpOnly: true,                          // JavaScript-ээс хандаж чадахгүй
        secure: process.env.NODE_ENV === 'production', // HTTPS дээр л ажиллана (production)
        sameSite: 'strict',                      // CSRF хамгаалалт
        maxAge: 7 * 24 * 60 * 60 * 1000         // 7 хоног (millisecond-ээр)
      });

      // Хариуд буцаах (password-ийг буцаадаггүй — аюулгүй байдал!)
      return res.status(200).json({
        success: true,
        message: 'Нэвтрэлт амжилттай!',
        data: {
          token, // Frontend нь Authorization header-т ашиглах боломж олгоно
          user: {
            id: user.id,
            username: user.username,
            email: user.email
          }
        }
      });

    } catch (error) {
      console.error('Login алдаа:', error);
      return res.status(500).json({
        success: false,
        message: 'Нэвтрэлтэд алдаа гарлаа'
      });
    }
  },

  /**
   * POST /api/auth/logout
   * Гарах — cookie устгана
   */
  async logout(req, res) {
    res.clearCookie('token');
    return res.status(200).json({
      success: true,
      message: 'Гарлаа'
    });
  }
};

module.exports = AuthController;
```

---

### src/routes/auth.routes.js

```javascript
// src/routes/auth.routes.js
// Authentication-тэй холбоотой route-ууд

const express = require('express');
const router = express.Router();
const AuthController = require('../controllers/auth.controller');

// POST /api/auth/register → AuthController.register
router.post('/register', AuthController.register);

// POST /api/auth/login → AuthController.login
router.post('/login', AuthController.login);

// POST /api/auth/logout → AuthController.logout
router.post('/logout', AuthController.logout);

module.exports = router;
```

---

## 10. JWT Implementation

### JWT гэж юу вэ?

**JWT (JSON Web Token)** нь хэрэглэгчийн таних тэмдэг. Гурван хэсэгтэй, `.` ба тусгаарлагддаг:

```
eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MX0.abcXYZ123
     ↑ Header              ↑ Payload    ↑ Signature
```

- **Header**: Алгоритмийн төрөл (HS256)
- **Payload**: Хадгалсан мэдээлэл (`{id: 1, email: "bat@test.com"}`)
- **Signature**: Header + Payload-ийг нууц түлхүүрээр "гарын үсэг" хийсэн хэсэг

**Яагаад аюулгүй вэ?** Signature нь нууц түлхүүртэй холбоотой тул хэн нэгэн Payload-ийг өөрчлөвол Signature нь тохирохгүй болж, системд мэдэгдэнэ.

### JWT Flow

```
1. Login хийнэ
2. Сервер: jwt.sign({id: 1}, SECRET) → token үүснэ
3. Token → клиентэд явна (cookie эсвэл response body)

4. Дараагийн хүсэлтэд token явуулна
5. Сервер: jwt.verify(token, SECRET) → {id: 1, iat: ..., exp: ...} гарна
6. req.user = {id: 1} → Controller ашигладаг
```

---

## 11. Route Protection — Authentication Middleware

### src/middleware/auth.middleware.js

```javascript
// src/middleware/auth.middleware.js
// JWT token шалгах middleware
// Энэ middleware нь "хамгаалалтын хаалт" — нэвтрэлгүй хэрэглэгчийг нэвтрүүлэхгүй

const jwt = require('jsonwebtoken');
const UserModel = require('../models/user.model');

/**
 * protect — Route-ийг хамгаалдаг middleware
 * Нэвтрэлгүй бол 401 алдаа буцаана
 * Нэвтэрсэн бол req.user-д хэрэглэгчийн мэдээлэл нэмнэ
 */
const protect = async (req, res, next) => {
  try {
    let token;

    // ── Token авах (2 аргаар) ──

    // 1-р арга: Authorization Header-ээс
    // Клиент: Authorization: Bearer eyJhbGci...
    const authHeader = req.headers['authorization'];
    if (authHeader && authHeader.startsWith('Bearer ')) {
      // "Bearer eyJhbGci..." → "eyJhbGci..."
      token = authHeader.split(' ')[1];
    }

    // 2-р арга: Cookie-оос (browser-ийн хувьд илүү аюулгүй)
    if (!token && req.cookies && req.cookies.token) {
      token = req.cookies.token;
    }

    // Token байхгүй бол хандалт хориглоно
    if (!token) {
      return res.status(401).json({
        success: false,
        message: 'Нэвтрэх шаардлагатай. Token олдсонгүй.'
      });
    }

    // ── Token-ийг шалгах (verify) ──
    // jwt.verify() нь token хүчинтэй эсэхийг шалгана
    // Хүчингүй эсвэл хугацаа дууссан бол алдаа шиднэ
    let decoded;
    try {
      decoded = jwt.verify(token, process.env.JWT_SECRET);
      // decoded → { id: 1, email: "bat@test.com", iat: 1234, exp: 5678 }
    } catch (jwtError) {
      // TokenExpiredError: хугацаа дуусан
      // JsonWebTokenError: буруу token
      const message = jwtError.name === 'TokenExpiredError'
        ? 'Token хугацаа дууссан. Дахин нэвтэрнэ үү.'
        : 'Token хүчингүй.';
      return res.status(401).json({ success: false, message });
    }

    // ── Хэрэглэгчийг database-ээс шалгах ──
    // Яагаад? Token-ийн id-тэй хэрэглэгч database-д байгаа эсэхийг баталгаажуулна
    // (Устгагдсан хэрэглэгчийн token дахин ашиглагдахаас сэргийлнэ)
    const user = await UserModel.findById(decoded.id);
    if (!user) {
      return res.status(401).json({
        success: false,
        message: 'Хэрэглэгч олдсонгүй. Token хүчингүй.'
      });
    }

    // ── req.user-д хэрэглэгчийн мэдээлэл нэмнэ ──
    // Дараагийн middleware болон controller-ууд req.user ашиглаж болно
    req.user = user; // { id, username, email, created_at }

    // Дараагийн middleware/controller рүү шилжих
    next();

  } catch (error) {
    console.error('Auth middleware алдаа:', error);
    return res.status(500).json({
      success: false,
      message: 'Нэвтрэлт шалгахад алдаа гарлаа'
    });
  }
};

module.exports = { protect };
```

**Middleware хэрхэн ажилладаг вэ — жишээгээр:**

```
POST /api/tasks (Token байхгүй):
  → protect middleware → "Token олдсонгүй" → 401 буцаана → Controller ажиллахгүй

POST /api/tasks (Хугацаа дуусан token):
  → protect middleware → "Token хугацаа дууссан" → 401 буцаана

POST /api/tasks (Зөв token):
  → protect middleware → req.user = {id:1, ...} → next() → Controller ажиллана
```

---

## 12. Task CRUD API

### API Endpoint-ууд

| Method | URL | Тайлбар | Auth |
|---|---|---|---|
| `GET` | `/api/tasks` | Өөрийн бүх task харах | ✅ |
| `GET` | `/api/tasks/:id` | Нэг task харах | ✅ |
| `POST` | `/api/tasks` | Шинэ task үүсгэх | ✅ |
| `PUT` | `/api/tasks/:id` | Task засах | ✅ |
| `DELETE` | `/api/tasks/:id` | Task устгах | ✅ |

### src/models/task.model.js

```javascript
// src/models/task.model.js
// Tasks хүснэгттэй ажиллах бүх SQL query-үүд

const db = require('../config/db');

const TaskModel = {

  /**
   * Хэрэглэгчийн бүх task-уудыг авах
   * @param {number} userId - Хэрэглэгчийн ID
   */
  async findAllByUser(userId) {
    const [rows] = await db.execute(
      // ORDER BY → Шинэ task эхэнд гарна
      `SELECT id, title, description, deadline, user_id, created_at
       FROM tasks
       WHERE user_id = ?
       ORDER BY created_at DESC`,
      [userId]
    );
    return rows;
  },

  /**
   * ID болон userId-аар нэг task хайх
   * userId шалгах нь маш ЧУХАЛ — бусдын task-ийг авахгүй байхын тулд
   */
  async findByIdAndUser(taskId, userId) {
    const [rows] = await db.execute(
      `SELECT id, title, description, deadline, user_id, created_at
       FROM tasks
       WHERE id = ? AND user_id = ?
       LIMIT 1`,
      [taskId, userId]
    );
    return rows[0] || null;
  },

  /**
   * Шинэ task үүсгэх
   * @param {object} taskData - { title, description, deadline, userId }
   */
  async create({ title, description, deadline, userId }) {
    const [result] = await db.execute(
      `INSERT INTO tasks (title, description, deadline, user_id)
       VALUES (?, ?, ?, ?)`,
      [title, description || null, deadline, userId]
    );
    // Шинэ task-ийг буцааж авна
    return this.findByIdAndUser(result.insertId, userId);
  },

  /**
   * Task шинэчлэх
   * userId шалгалт: зөвхөн өөрийн task-ийг засах боломжтой
   */
  async update(taskId, userId, { title, description, deadline }) {
    const [result] = await db.execute(
      `UPDATE tasks
       SET title = ?, description = ?, deadline = ?
       WHERE id = ? AND user_id = ?`,
      [title, description || null, deadline, taskId, userId]
    );
    // affectedRows = 0 бол task олдсонгүй эсвэл эрх байхгүй
    if (result.affectedRows === 0) return null;
    return this.findByIdAndUser(taskId, userId);
  },

  /**
   * Task устгах
   */
  async delete(taskId, userId) {
    const [result] = await db.execute(
      `DELETE FROM tasks WHERE id = ? AND user_id = ?`,
      [taskId, userId]
    );
    return result.affectedRows > 0; // true = амжилттай, false = олдсонгүй
  },
};

module.exports = TaskModel;
```

---

### src/controllers/task.controller.js

```javascript
// src/controllers/task.controller.js
// Task-уудтай холбоотой CRUD логик

const TaskModel = require('../models/task.model');
const { validateDeadline } = require('../utils/validation');

const TaskController = {

  /**
   * GET /api/tasks
   * Нэвтэрсэн хэрэглэгчийн бүх task-уудыг буцаана
   */
  async getAllTasks(req, res) {
    try {
      // req.user нь auth middleware-ийн нэмсэн хэрэглэгчийн мэдээлэл
      const userId = req.user.id;

      const tasks = await TaskModel.findAllByUser(userId);

      return res.status(200).json({
        success: true,
        count: tasks.length,
        data: tasks
      });
    } catch (error) {
      console.error('getAllTasks алдаа:', error);
      return res.status(500).json({ success: false, message: 'Серверт алдаа гарлаа' });
    }
  },

  /**
   * GET /api/tasks/:id
   * Нэг task-ийн дэлгэрэнгүйг буцаана
   */
  async getTaskById(req, res) {
    try {
      // req.params.id нь URL-ийн :id хэсэг
      // parseInt: "42" (string) → 42 (number)
      const taskId = parseInt(req.params.id);
      const userId = req.user.id;

      if (isNaN(taskId)) {
        return res.status(400).json({ success: false, message: 'ID буруу байна' });
      }

      // findByIdAndUser → userId-аар шалгаж — бусдын task-ийг харуулахгүй
      const task = await TaskModel.findByIdAndUser(taskId, userId);
      if (!task) {
        return res.status(404).json({ success: false, message: 'Task олдсонгүй' });
      }

      return res.status(200).json({ success: true, data: task });
    } catch (error) {
      console.error('getTaskById алдаа:', error);
      return res.status(500).json({ success: false, message: 'Серверт алдаа гарлаа' });
    }
  },

  /**
   * POST /api/tasks
   * Шинэ task үүсгэх
   */
  async createTask(req, res) {
    try {
      const { title, description, deadline } = req.body;
      const userId = req.user.id;

      // ── Validation ──
      if (!title || !deadline) {
        return res.status(400).json({
          success: false,
          message: 'title болон deadline шаардлагатай'
        });
      }

      if (title.trim().length === 0) {
        return res.status(400).json({
          success: false,
          message: 'title хоосон байж болохгүй'
        });
      }

      // ── 7 хоногийн deadline шалгах ──
      // validateDeadline нь 13-р хэсэгт тайлбарласан
      const deadlineError = validateDeadline(deadline);
      if (deadlineError) {
        return res.status(422).json({ success: false, message: deadlineError });
      }

      // ── Task үүсгэх ──
      const newTask = await TaskModel.create({
        title: title.trim(),
        description: description ? description.trim() : null,
        deadline,
        userId
      });

      return res.status(201).json({
        success: true,
        message: 'Task амжилттай үүслээ',
        data: newTask
      });
    } catch (error) {
      console.error('createTask алдаа:', error);
      return res.status(500).json({ success: false, message: 'Серверт алдаа гарлаа' });
    }
  },

  /**
   * PUT /api/tasks/:id
   * Task шинэчлэх
   */
  async updateTask(req, res) {
    try {
      const taskId = parseInt(req.params.id);
      const userId = req.user.id;
      const { title, description, deadline } = req.body;

      if (isNaN(taskId)) {
        return res.status(400).json({ success: false, message: 'ID буруу байна' });
      }

      if (!title || !deadline) {
        return res.status(400).json({
          success: false,
          message: 'title болон deadline шаардлагатай'
        });
      }

      // 7 хоногийн deadline шалгах
      const deadlineError = validateDeadline(deadline);
      if (deadlineError) {
        return res.status(422).json({ success: false, message: deadlineError });
      }

      // update() нь userId-аар шалгадаг — бусдын task-ийг өөрчлөхгүй
      const updatedTask = await TaskModel.update(taskId, userId, {
        title: title.trim(),
        description: description ? description.trim() : null,
        deadline
      });

      if (!updatedTask) {
        return res.status(404).json({ success: false, message: 'Task олдсонгүй' });
      }

      return res.status(200).json({
        success: true,
        message: 'Task амжилттай шинэчлэгдлээ',
        data: updatedTask
      });
    } catch (error) {
      console.error('updateTask алдаа:', error);
      return res.status(500).json({ success: false, message: 'Серверт алдаа гарлаа' });
    }
  },

  /**
   * DELETE /api/tasks/:id
   * Task устгах
   */
  async deleteTask(req, res) {
    try {
      const taskId = parseInt(req.params.id);
      const userId = req.user.id;

      if (isNaN(taskId)) {
        return res.status(400).json({ success: false, message: 'ID буруу байна' });
      }

      const deleted = await TaskModel.delete(taskId, userId);
      if (!deleted) {
        return res.status(404).json({ success: false, message: 'Task олдсонгүй' });
      }

      // 200 OK + мессэж (204 No Content ч ашиглаж болно)
      return res.status(200).json({
        success: true,
        message: 'Task амжилттай устгагдлаа'
      });
    } catch (error) {
      console.error('deleteTask алдаа:', error);
      return res.status(500).json({ success: false, message: 'Серверт алдаа гарлаа' });
    }
  },
};

module.exports = TaskController;
```

---

### src/routes/task.routes.js

```javascript
// src/routes/task.routes.js
// Task-уудтай холбоотой route-ууд — бүгд хамгаалагдсан

const express = require('express');
const router = express.Router();
const TaskController = require('../controllers/task.controller');
const { protect } = require('../middleware/auth.middleware');

// protect middleware-ийг бүх route-д нэмнэ
// router.use(protect) → энэ файлын БҮГД route-д ажиллана
router.use(protect);

// GET    /api/tasks       → Бүх task авах
// POST   /api/tasks       → Шинэ task үүсгэх
router.route('/')
  .get(TaskController.getAllTasks)
  .post(TaskController.createTask);

// GET    /api/tasks/:id   → Нэг task авах
// PUT    /api/tasks/:id   → Task засах
// DELETE /api/tasks/:id   → Task устгах
router.route('/:id')
  .get(TaskController.getTaskById)
  .put(TaskController.updateTask)
  .delete(TaskController.deleteTask);

module.exports = router;
```

---

## 13. 7 Хоногийн Validation Logic

### src/utils/validation.js

```javascript
// src/utils/validation.js
// Deadline validation utility

/**
 * Deadline шалгах функц
 * Дүрэм: Deadline нь одоогоос хамгийн ихдээ 7 хоногийн дотор байх ёстой
 *
 * @param {string} deadline - "2024-12-31T18:00:00" хэлбэрийн огноо
 * @returns {string|null} Алдааны мессэж эсвэл null (алдаагүй бол)
 */
const validateDeadline = (deadline) => {
  // ── Огноо форматыг шалгах ──
  const deadlineDate = new Date(deadline);

  // Invalid Date шалгах
  // isNaN(deadlineDate.getTime()) → буруу огноо бол true
  if (isNaN(deadlineDate.getTime())) {
    return 'Deadline-ийн формат буруу байна. Жишээ: 2024-12-31T18:00:00';
  }

  // ── Одоогийн цаг ──
  const now = new Date();

  // ── Өнгөрсөн цаг шалгах ──
  // Deadline нь одоогийн цагаас өмнө байж болохгүй
  if (deadlineDate <= now) {
    return 'Deadline нь ирээдүйн цаг байх ёстой';
  }

  // ── 7 хоногийн хязгаар шалгах ──
  // 7 хоног millisecond-ээр: 7 × 24 × 60 × 60 × 1000
  const sevenDaysFromNow = new Date(now.getTime() + 7 * 24 * 60 * 60 * 1000);

  if (deadlineDate > sevenDaysFromNow) {
    return 'Deadline нь одоогоос 7 хоногоос хэтрэхгүй байх ёстой';
  }

  // Бүх шалгалт давсан — алдаагүй
  return null;
};

module.exports = { validateDeadline };
```

**Validation Logic Тайлбар:**

```
Жишээ: Одоо 2024-01-01 12:00 байна гэвэл

✅ deadline = "2024-01-03 10:00"  → 2 хоногийн дотор → Зөв
✅ deadline = "2024-01-08 11:59"  → 7 хоногийн дотор → Зөв
❌ deadline = "2023-12-31 00:00"  → Өнгөрсөн цаг → Алдаа
❌ deadline = "2024-01-09 00:00"  → 7 хоногоос давсан → Алдаа

Тооцоолол:
7 хоног = 7 × 24 цаг × 60 минут × 60 секунд × 1000 ms
        = 604,800,000 millisecond
```

---

## 14. Postman-аар Тестлэх

### Сервер эхлүүлэх

```bash
npm run dev
```

Хэрвээ амжилттай бол:
```
✅ MySQL database амжилттай холбогдлоо!
✅ Сервер амжилттай эхэллээ! Port: 3000
```

### Postman тест кейсүүд

#### 1. Бүртгэл (Register)

```
Method: POST
URL: http://localhost:3000/api/auth/register
Headers:
  Content-Type: application/json
Body (raw JSON):
{
  "username": "Bat",
  "email": "bat@example.com",
  "password": "password123"
}

Хүлээгдэх хариу (201):
{
  "success": true,
  "message": "Бүртгэл амжилттай!",
  "data": {
    "id": 1,
    "username": "Bat",
    "email": "bat@example.com"
  }
}
```

---

#### 2. Нэвтрэх (Login)

```
Method: POST
URL: http://localhost:3000/api/auth/login
Headers:
  Content-Type: application/json
Body:
{
  "email": "bat@example.com",
  "password": "password123"
}

Хүлээгдэх хариу (200):
{
  "success": true,
  "message": "Нэвтрэлт амжилттай!",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "username": "Bat",
      "email": "bat@example.com"
    }
  }
}
```

**Token хадгалах:** Хариуд ирсэн `token` утгыг хуулаад доорх хүсэлтүүдэд ашиглана.

---

#### 3. Task Үүсгэх (Create Task)

```
Method: POST
URL: http://localhost:3000/api/tasks
Headers:
  Content-Type: application/json
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Body:
{
  "title": "Express сурах",
  "description": "Node.js backend гарын авлагыг дуусгах",
  "deadline": "2024-12-10T18:00:00"
}

Хүлээгдэх хариу (201):
{
  "success": true,
  "message": "Task амжилттай үүслээ",
  "data": {
    "id": 1,
    "title": "Express сурах",
    "description": "Node.js backend гарын авлагыг дуусгах",
    "deadline": "2024-12-10T18:00:00",
    "user_id": 1,
    "created_at": "2024-12-03T10:00:00"
  }
}
```

---

#### 4. Бүх Task Харах (Get All Tasks)

```
Method: GET
URL: http://localhost:3000/api/tasks
Headers:
  Authorization: Bearer eyJhbGci...

Хүлээгдэх хариу (200):
{
  "success": true,
  "count": 1,
  "data": [
    {
      "id": 1,
      "title": "Express сурах",
      ...
    }
  ]
}
```

---

#### 5. Task Засах (Update Task)

```
Method: PUT
URL: http://localhost:3000/api/tasks/1
Headers:
  Content-Type: application/json
  Authorization: Bearer eyJhbGci...
Body:
{
  "title": "Express болон MySQL сурах",
  "description": "Шинэчилсэн тайлбар",
  "deadline": "2024-12-11T20:00:00"
}
```

---

#### 6. Task Устгах (Delete Task)

```
Method: DELETE
URL: http://localhost:3000/api/tasks/1
Headers:
  Authorization: Bearer eyJhbGci...

Хүлээгдэх хариу (200):
{
  "success": true,
  "message": "Task амжилттай устгагдлаа"
}
```

---

#### 7. Validation Тест — 7 хоногоос давсан deadline

```
Method: POST
URL: http://localhost:3000/api/tasks
Body:
{
  "title": "Test",
  "deadline": "2099-01-01T00:00:00"
}

Хүлээгдэх хариу (422):
{
  "success": false,
  "message": "Deadline нь одоогоос 7 хоногоос хэтрэхгүй байх ёстой"
}
```

---

#### 8. Бусдын Task харах оролдлого

```
Хэрэглэгч А нэвтэрсэн (id=1), Хэрэглэгч Б-ийн task (id=5) харах оролдлого:

Method: GET
URL: http://localhost:3000/api/tasks/5
Headers:
  Authorization: Bearer [Хэрэглэгч А-ийн token]

Хүлээгдэх хариу (404):
{
  "success": false,
  "message": "Task олдсонгүй"
}
```

*Тайлбар: findByIdAndUser() нь `WHERE id = ? AND user_id = ?` ашигладаг тул бусдын task олдохгүй.*

---

## 15. Нийтлэг Алдаа ба Засах Арга

### Алдаа 1: `Cannot GET /api/tasks`

```
Шалтгаан: Route бүртгэгдэгүй эсвэл буруу path

Шалгах зүйлс:
1. app.js-д app.use('/api/tasks', taskRoutes) байна уу?
2. task.routes.js export хийсэн үү? (module.exports = router)
3. npm run dev дахин ажиллуулж үз
```

---

### Алдаа 2: `req.body is undefined`

```
Шалтгаан: express.json() middleware байхгүй

Засах: app.js-д нэмэх
app.use(express.json());

ЗААВАЛ routes-аас ӨМНӨ байх ёстой!
```

---

### Алдаа 3: `ER_ACCESS_DENIED_ERROR`

```
Шалтгаан: MySQL нэвтрэх мэдээлэл буруу

Засах:
1. .env файлын DB_USER, DB_PASSWORD-ийг шалгах
2. MySQL-д тэр хэрэглэгч байгаа эсэхийг шалгах:
   mysql -u root -p
   SELECT user, host FROM mysql.user;
```

---

### Алдаа 4: `jwt malformed` / `invalid token`

```
Шалтгаан: Token буруу форматтай

Шалгах зүйлс:
1. Authorization header: "Bearer [token]" (Bearer дараа зай байх ёстой!)
2. Token нь login-оос авсан бүтэн token мөн үү?
3. JWT_SECRET .env-д байна уу?
```

---

### Алдаа 5: `TokenExpiredError`

```
Шалтгаан: Token хугацаа дуусан (JWT_EXPIRES_IN-д тохируулсан хугацаанаас давсан)

Засах: Дахин login хийж шинэ token аваарай
```

---

### Алдаа 6: `ECONNREFUSED` (MySQL холбогдохгүй)

```
Шалтгаан: MySQL сервер ажиллаагүй

Засах:
Windows:  services.msc → MySQL → Start
macOS:    brew services start mysql
Linux:    sudo systemctl start mysql
```

---

### Алдаа 7: `ER_NO_SUCH_TABLE`

```
Шалтгаан: Database буюу хүснэгт үүсгэгдээгүй

Засах: 8-р хэсгийн SQL-ийг MySQL-д ажиллуулаарай
```

---

### Алдаа 8: `SyntaxError: Cannot use import statement`

```
Шалтгаан: ES Module syntax ашиглаж байгаа

Засах: require() syntax ашигла
❌ import express from 'express';
✅ const express = require('express');
```

---

## 16. Аюулгүй Байдлын Зөвлөгөө

### 1. Нууц үгийг хэзээ ч plain text-ээр хадгалж болохгүй

```javascript
// ❌ БУРУУ — маш аюултай!
await db.execute('INSERT INTO users (password) VALUES (?)', [password]);

// ✅ ЗӨВ — bcrypt hash хийж хадгал
const hashed = await bcrypt.hash(password, 12);
await db.execute('INSERT INTO users (password) VALUES (?)', [hashed]);
```

---

### 2. SQL Injection-оос хамгаалах

```javascript
// ❌ БУРУУ — SQL injection-д өртөмтгий
const query = `SELECT * FROM users WHERE email = '${email}'`;
// Хэрэглэгч email = "' OR '1'='1" оруулвал БҮГД харагдана!

// ✅ ЗӨВ — Placeholder ашигла
await db.execute('SELECT * FROM users WHERE email = ?', [email]);
// ? нь автоматаар escaping хийнэ
```

---

### 3. JWT Secret урт, санамсаргүй байх ёстой

```
❌ JWT_SECRET=123456
❌ JWT_SECRET=mysecret
✅ JWT_SECRET=xK9#mP2@vL5$qR8nYjW3uZ1dH6cE4bA0fT7sN
```

Санамсаргүй 32+ тэмдэгтийн нууц түлхүүр үүсгэх:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

### 4. .env файлыг git-д commit хийхгүй

```
.gitignore-д байх ёстой:
.env
node_modules/
```

---

### 5. Response-д нууц үгийг буцааж болохгүй

```javascript
// ❌ БУРУУ
res.json({ user });  // user.password hash ч гэсэн буцаагдаж болохгүй

// ✅ ЗӨВ
res.json({ user: { id: user.id, username: user.username, email: user.email } });
// password талбарыг явуулаагүй
```

---

### 6. User validation хийх

```javascript
// Бүх input-ийг шалгана — хэзээ ч клиентэд итгэж болохгүй
if (!title || typeof title !== 'string' || title.trim().length === 0) {
  return res.status(400).json({ message: 'title шаардлагатай' });
}
```

---

### 7. httpOnly Cookie — XSS хамгаалалт

```javascript
// httpOnly: true гэвэл browser-ийн JavaScript-ээс хандаж чадахгүй
// XSS халдлагаас token-ийг хамгаалдаг
res.cookie('token', token, { httpOnly: true, ... });
```

---

## 17. Төслийн Дүгнэлт

### Бичсэн файлуудын жагсаалт

```
todo-api/
├── src/
│   ├── config/db.js              ✅
│   ├── controllers/
│   │   ├── auth.controller.js    ✅
│   │   └── task.controller.js    ✅
│   ├── middleware/
│   │   └── auth.middleware.js    ✅
│   ├── models/
│   │   ├── user.model.js         ✅
│   │   └── task.model.js         ✅
│   ├── routes/
│   │   ├── auth.routes.js        ✅
│   │   └── task.routes.js        ✅
│   ├── utils/
│   │   └── validation.js         ✅
│   └── app.js                    ✅
├── .env                          ✅
├── .gitignore                    ✅
├── package.json                  ✅
└── server.js                     ✅
```

### Системийн бүтэн урсгал

```
1. npm run dev → server.js → app.js → MySQL холбогдоно

2. POST /api/auth/register
   → express.json() → AuthController.register
   → UserModel.create (bcrypt hash + SQL INSERT)
   → 201 response

3. POST /api/auth/login
   → AuthController.login
   → UserModel.findByEmail + bcrypt.compare
   → jwt.sign → cookie + response

4. POST /api/tasks (token-тэй)
   → protect middleware → jwt.verify → req.user тохируулна
   → validateDeadline (7 хоног шалгах)
   → TaskModel.create
   → 201 response

5. GET /api/tasks
   → protect middleware → req.user.id авна
   → TaskModel.findAllByUser(userId)
   → Зөвхөн өөрийнх task-ууд буцаана

6. DELETE /api/tasks/:id
   → protect middleware
   → TaskModel.delete(id, userId) — userId шалгалттай
   → 200 response
```

---

## 18. Цаашдын Сайжруулалт

### Pagination нэмэх

Task-ийн тоо олширхад бүгдийг нэг дор буцаах нь удаан болдог. Pagination нэмж тодорхой тооны task-уудыг хуудас болгон буцаана.

```javascript
// task.routes.js
// GET /api/tasks?page=1&limit=10
router.get('/', protect, TaskController.getAllTasks);

// task.model.js
async findAllByUser(userId, page = 1, limit = 10) {
  const offset = (page - 1) * limit;
  // LIMIT: хэдэн мөр авах, OFFSET: хаанаас эхлэх
  const [rows] = await db.execute(
    `SELECT * FROM tasks WHERE user_id = ?
     ORDER BY created_at DESC
     LIMIT ? OFFSET ?`,
    [userId, limit, offset]
  );

  // Нийт тоог авна (нийт хуудасны тоог тооцоолоход)
  const [[{ total }]] = await db.execute(
    'SELECT COUNT(*) as total FROM tasks WHERE user_id = ?',
    [userId]
  );

  return {
    tasks: rows,
    pagination: {
      total,
      page,
      limit,
      totalPages: Math.ceil(total / limit),
      hasNext: page < Math.ceil(total / limit),
      hasPrev: page > 1
    }
  };
},

// task.controller.js
async getAllTasks(req, res) {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const result = await TaskModel.findAllByUser(req.user.id, page, limit);
  res.json({ success: true, ...result });
}

// Хэрэглэх: GET /api/tasks?page=2&limit=5
```

---

### Refresh Token нэмэх

Одоогийн системд access token 7 хоногийн дараа дуусна. Хэрэглэгч дахин нэвтрэх шаардлагатай болдог. Refresh token нь access token сунгах боломж олгодог.

**Санаа:**
```
Access Token:   Богино хугацаатай (15 минут ~ 1 цаг)
Refresh Token:  Урт хугацаатай (7 ~ 30 хоног), database-д хадгалагдана

Урсгал:
1. Login → Access Token (15 мин) + Refresh Token (30 хоног)
2. Access Token дуусвал → POST /api/auth/refresh + Refresh Token
3. Сервер: Refresh Token шалгана → Шинэ Access Token үүснэ
4. Refresh Token ч дуусвал → Дахин Login шаардлагатай
```

```javascript
// Энгийн refresh token хэрэгжүүлэлт
// users хүснэгтэд refresh_token багана нэмэх:
// ALTER TABLE users ADD COLUMN refresh_token VARCHAR(500);

// login дотор:
const refreshToken = jwt.sign(
  { id: user.id },
  process.env.JWT_REFRESH_SECRET,
  { expiresIn: '30d' }
);
await db.execute('UPDATE users SET refresh_token = ? WHERE id = ?', [refreshToken, user.id]);
res.cookie('refreshToken', refreshToken, { httpOnly: true, maxAge: 30 * 24 * 60 * 60 * 1000 });

// POST /api/auth/refresh route:
async refreshToken(req, res) {
  const token = req.cookies.refreshToken;
  if (!token) return res.status(401).json({ message: 'Refresh token олдсонгүй' });

  const decoded = jwt.verify(token, process.env.JWT_REFRESH_SECRET);
  const [[user]] = await db.execute(
    'SELECT * FROM users WHERE id = ? AND refresh_token = ?',
    [decoded.id, token]
  );
  if (!user) return res.status(401).json({ message: 'Хүчингүй refresh token' });

  const newAccessToken = jwt.sign({ id: user.id, email: user.email }, process.env.JWT_SECRET, { expiresIn: '15m' });
  res.json({ success: true, token: newAccessToken });
}
```

---

### Role-based Authorization нэмэх

Өөр өөр эрхтэй хэрэглэгчид (Admin, User, Moderator) байвал role-based auth шаардлагатай.

```javascript
// users хүснэгтэд role багана нэмэх:
// ALTER TABLE users ADD COLUMN role ENUM('user', 'admin') DEFAULT 'user';

// middleware/authorize.js — Эрх шалгах middleware
const authorize = (...roles) => {
  // roles = ['admin'] эсвэл ['admin', 'moderator']
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: 'Энэ үйлдлийг хийх эрх байхгүй'
      });
    }
    next();
  };
};
module.exports = { authorize };

// Ашиглах жишээ:
const { protect } = require('../middleware/auth.middleware');
const { authorize } = require('../middleware/authorize');

// Зөвхөн admin л хандаж чадах route
router.delete('/users/:id', protect, authorize('admin'), UserController.deleteUser);

// Admin болон moderator хандаж чадах route
router.put('/tasks/:id/moderate', protect, authorize('admin', 'moderator'), TaskController.moderate);
```

---

### Deployment Зөвлөгөө

#### Орчин тохируулах

```bash
# Production-д NODE_ENV тохируулна
NODE_ENV=production

# Process manager — PM2 суулгах
npm install -g pm2

# Сервер эхлүүлэх (автоматаар дахин эхэлдэг)
pm2 start server.js --name "todo-api"
pm2 save           # Тохиргоо хадгалах
pm2 startup        # Server restart хийхэд автоматаар эхэлнэ
```

#### Нийтлэг Hosting сонголтууд

| Платформ | Давуу тал | Хэрэглэх байдал |
|---|---|---|
| **Railway** | Хялбар deploy, free tier | Node.js + MySQL хамт |
| **Render** | Free tier, GitHub-тай холбогдоно | Backend API |
| **DigitalOcean** | Хямд ($4/сар), full control | VPS — PM2 ажиллуулна |
| **AWS EC2** | Хамгийн их боломжтой | Enterprise түвшин |
| **Heroku** | Хялбар ч үнэтэй | Жижиг проект |

#### Railway дээр deploy хийх

```bash
# Railway CLI суулгах
npm install -g @railway/cli

# Нэвтрэх
railway login

# Шинэ проект үүсгэж deploy хийх
railway init
railway up

# MySQL service нэмэх (dashboard-д)
# Railway dashboard → Add Service → MySQL

# Environment variables тохируулах
# Railway dashboard → Variables:
# DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, JWT_SECRET, ...
```

#### HTTPS ба Reverse Proxy

Production-д `nginx` reverse proxy ашиглах зөвлөмжтэй:

```nginx
# /etc/nginx/sites-available/todo-api
server {
  listen 80;
  server_name tanii-domain.com;

  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_cache_bypass $http_upgrade;
  }
}
```

```bash
# SSL certificate (HTTPS) - Let's Encrypt ашиглан үнэгүй авна
sudo certbot --nginx -d tanii-domain.com
```

---

## Бүрэн Жагсаалт — Суралцсан Ойлголтууд

Энэ гарын авлагыг дуусгасан бол та дараах зүйлсийг сурсан байна:

| Ойлголт | Тайлбар |
|---|---|
| **MVC Architecture** | Код 3 хэсэгт хуваах загвар |
| **Express Server** | express(), app.listen() |
| **Middleware** | Request/Response хооронд дайрдаг функц |
| **express.json()** | JSON body уншина |
| **express.urlencoded()** | Form data уншина |
| **express.Router()** | Route бүлэглэгч |
| **req.body/params/query** | Client-ийн илгээсэн өгөгдөл |
| **res.json()/status()** | JSON хариу илгээх |
| **MySQL2 Pool** | Олон холболтыг удирдах |
| **async/await** | Асинхрон код бичих |
| **try/catch** | Алдаа барих |
| **bcryptjs** | Нууц үг hash хийх |
| **JWT** | Token-д суурилсан authentication |
| **Auth Middleware** | Route хамгаалах |
| **CRUD API** | Create, Read, Update, Delete |
| **REST API** | HTTP method + URL стандарт |
| **Validation** | Input шалгах |
| **HTTP Status Code** | 200, 201, 400, 401, 403, 404, 500 |
| **SQL Injection** | Placeholder-ийн аюулгүй байдал |
| **Security Best Practices** | httpOnly cookie, .env, bcrypt |

---

*Гарын авлага бэлтгэгдсэн: Node.js + Express.js + MySQL2 MVC Backend*  
*Хэл: Монгол | Зориулалт: Beginner → Intermediate*
