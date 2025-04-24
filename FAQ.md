1. Появляется ошибка CORS (Cross-Origin Resource Sharing)  
- Симптом: в консоли браузера вы видите `Access to fetch at 'http://localhost:8000/...' from origin 'http://localhost:3000' has been blocked by CORS policy...`  
- Решение:  
  - Убедитесь, что в `main.py` FastAPI разрешены ваши домены:
    ```python
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["http://localhost:3000", "https://ваш-домен.ru"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    ```
  - Перезапустите сервер и очистите кэш браузера.

---

2. Ошибка авторизации (401 Unauthorized / Incorrect username or password)
- Симптом: при вводе логина/пароля на `/token` возвращается 400 или 401.  
- Причины и решения:
  1. Неверные учётные данные
     – Проверьте `username` и `password`. При регистрации пароль хэшируется — вводите исходный.  
  2. Токен истёк  
     – JWT по умолчанию действует 60 минут. После этого нужно снова залогиниться.  
  3. Неправильный формат запроса 
     – Убедитесь, что фронтенд отправляет форму `application/x-www-form-urlencoded`, а не JSON:

       ```ts
       import { OAuth2PasswordRequestForm } from 'fastapi';
       // axios.post('/token', new URLSearchParams({
       //   username, password, grant_type: '', scope: '', client_id: '', client_secret: ''
       // }));
       ```

---

3. Нет доступа к `/history` или `/sleep` (403 / 422)
- Симптом: вызов защищённых эндпоинтов без заголовка `Authorization: Bearer <token>`.  
- Решение: 
  – Убедитесь, что после логина вы сохраняете `access_token` и передаёте его в каждом запросе:

  ```ts
  axios.get('/history/', { headers: { Authorization: `Bearer ${token}` } });