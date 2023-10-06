# Для быстрого и удобного просмотра схемы советую воспользоваться swagger online

Необходжимо копировать `yml` код ниже, и вставить его в [swagger online](https://editor.swagger.io/)


```yml
openapi: 3.0.3
info:
  title: attendance
  version: 1.0.0
  description: 'Все запросы отправляются с хэдером `Authorization: Bearer *access_token*`, кромер блока auth '
tags:
  - name: Users/Пользователь
    description: Действия с пользователями
  - name: Groups/Группы
    description: Действия с группами
  - name: Sessions/Сессия(пара)
    description: Действия с сессиями
  - name: Attendings/Посещаемость(отметка о посещении)
    description: Действия с посещаемостью
  - name: Auth/Аутентификация
    description: Авторизация и регистрация пользователя

paths:
  /users:
    get:
      tags:
        - Users/Пользователь
      summary: Получение всех пользователей
      responses:
        '200':
          description: Успешное выполнение
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      format: uuid
                    first_name:
                      type: string
                      example: 'Иван'
                    last_name:
                      type: string
                      example: 'Иванович'
                    middle_name:
                      type: string
                      example: 'Иванов'
                    email:
                      type: string
                      example: 'myemail'
                    role:
                      type: string
                      example: 'Студент'
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /user:
    post:
      tags:
        - Users/Пользователь
      summary: 'Создание пользователя'
      requestBody:
        content:
          application/json:
            schema:
              properties:
                first_name:
                  type: string
                  example: 'Иван'
                last_name:
                  type: string
                  example: 'Иванович'
                middle_name:
                  type: string
                  example: 'Иванов'
                email:
                  type: string
                  example: 'myemail'
                password:
                  type: string
                  example: '123'
        required: true
      responses:
        '201':
          description: Created
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /user/{userID}:
    get:
      tags:
        - Users/Пользователь
      summary: Получение пользователя по идентификатору
      parameters:
        - name: userID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  first_name:
                    type: string
                    example: 'Иван'
                  last_name:
                    type: string
                    example: 'Иванович'
                  middle_name:
                    type: string
                    example: 'Иванов'
                  email:
                    type: string
                    example: 'myemail'
                  role:
                    type: string
                    example: 'Студент'
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    put:
      tags:
        - Users/Пользователь
      summary: Изменение пользователя
      parameters:
        - name: userID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: отправляются только те поля которые были изменены
        content:
          application/json:
            schema:
              type: object
              properties:
                first_name:
                  type: string
                  example: 'Иван'
                last_name:
                  type: string
                  example: 'Иванович'
                middle_name:
                  type: string
                  example: 'Иванов'
                email:
                  type: string
                  example: 'myemail'
                role:
                  type: string
                  example: 'Студент'
      responses:
        '200':
          description: successful operation
        '409':
          description: Name is already in use
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Name is already in use
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    delete:
      tags:
        - Users/Пользователь
      summary: Удаление пользователя
      parameters:
        - name: userID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: successful operation
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /groups:
    get:
      tags:
        - Groups/Группы
      summary: Получение всех групп
      responses:
        '200':
          description: Успешное выполнение
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      format: uuid
                    title:
                      type: string
                      example: 'K0711-21/2'
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /group:
    post:
      tags:
        - Groups/Группы
      summary: 'Создание группы'
      requestBody:
        content:
          application/json:
            schema:
              properties:
                title:
                  type: string
                  example: 'K0711-21/2'
        required: true
      responses:
        '201':
          description: Created
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /group/{groupID}:
    get:
      tags:
        - Groups/Группы
      summary: Получение группы по идентификатору
      parameters:
        - name: groupID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  title:
                    type: string
                    example: 'K0711-21/2'
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    put:
      tags:
        - Groups/Группы
      summary: Изменение группы
      parameters:
        - name: groupID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: отправляются только те поля которые были изменены
        content:
          application/json:
            schema:
              type: object
              properties:
                title:
                  type: string
                  example: 'K0711-21/2'
      responses:
        '200':
          description: successful operation
        '409':
          description: Name is already in use
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Name is already in use
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    delete:
      tags:
        - Groups/Группы
      summary: Удаление группы
      parameters:
        - name: groupID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: successful operation
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /sessions:
    get:
      tags:
        - Sessions/Сессия(пара)
      summary: Получение всех сессий
      responses:
        '200':
          description: Успешное выполнение
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      format: uuid
                    title:
                      type: string
                      example: 'Программирование'
                    timeFrom:
                      type: string
                      format: date-time
                    timeTo:
                      type: string
                      format: date-time
                    author:
                      type: string
                      format: uuid
                    groupsID:
                      type: array
                      items:
                        type: string
                        format: uuid

        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /session:
    post:
      tags:
        - Sessions/Сессия(пара)
      summary: 'Создание сессии'
      requestBody:
        content:
          application/json:
            schema:
              properties:
                title:
                  type: string
                  example: 'Программирование'
                timeFrom:
                  type: string
                  format: date-time
                timeTo:
                  type: string
                  format: date-time
                authorID:
                  type: string
                  format: uuid
                groupsID:
                  type: array
                  items:
                    type: string
                    format: uuid
        required: true
      responses:
        '201':
          description: Created
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /session/QRCode:
    get:
      tags:
        - Sessions/Сессия(пара)
      summary: Получение сессии по идентификатору
      parameters:
        - name: url
          in: header
          description: ссылка для генерации
          schema:
            type: string
          required: true
          
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  title:
                    type: string
                    example: 'Программирование'
                  timeFrom:
                    type: string
                    format: date-time
                  timeTo:
                    type: string
                    format: date-time
                  author:
                    type: string
                    format: uuid
                  groupsID:
                    type: array
                    items:
                      type: string
                      format: uuid
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    
    
  
  /session/{sessionID}:
    get:
      tags:
        - Sessions/Сессия(пара)
      summary: Получение сессии по идентификатору
      parameters:
        - name: sessionID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  title:
                    type: string
                    example: 'Программирование'
                  timeFrom:
                    type: string
                    format: date-time
                  timeTo:
                    type: string
                    format: date-time
                  author:
                    type: string
                    format: uuid
                  groupsID:
                    type: array
                    items:
                      type: string
                      format: uuid
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    put:
      tags:
        - Sessions/Сессия(пара)
      summary: Изменение сессии
      parameters:
        - name: sessionID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: отправляются только те поля которые были изменены
        content:
          application/json:
            schema:
              type: object
              properties:
                title:
                  type: string
                  example: 'Программирование'
                timeFrom:
                  type: string
                  format: date-time
                timeTo:
                  type: string
                  format: date-time
                author:
                  type: string
                  format: uuid
                groupsID:
                  type: array
                  items:
                    type: string
                    format: uuid
      responses:
        '200':
          description: successful operation
        '409':
          description: Name is already in use
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Name is already in use
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    delete:
      tags:
        - Sessions/Сессия(пара)
      summary: Удаление сессии
      parameters:
        - name: sessionID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: successful operation
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /attendings:
    get:
      tags:
        - Attendings/Посещаемость(отметка о посещении)
      summary: Получение всех сессий
      responses:
        '200':
          description: Успешное выполнение
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      format: uuid
                    sessionID:
                      type: string
                      format: uuid
                    studentID:
                      type: string
                      format: uuid
                    createdAt:
                      type: string
                      format: date-time
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /attending:
    post:
      tags:
        - Attendings/Посещаемость(отметка о посещении)
      summary: 'Создание сессии'
      requestBody:
        content:
          application/json:
            schema:
              properties:
                sessionID:
                  type: string
                  format: uuid
                studentID:
                  type: string
                  format: uuid
        required: true
      responses:
        '201':
          description: Created
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /attending/{attendingID}:
    get:
      tags:
        - Attendings/Посещаемость(отметка о посещении)
      summary: Получение сессии по идентификатору
      parameters:
        - name: attendingID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  sessionID:
                    type: string
                    format: uuid
                  studentID:
                    type: string
                    format: uuid
                  createdAt:
                    type: string
                    format: date-time
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    put:
      tags:
        - Attendings/Посещаемость(отметка о посещении)
      summary: Изменение сессии
      parameters:
        - name: attendingID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: отправляются только те поля которые были изменены
        content:
          application/json:
            schema:
              type: object
              properties:
                sessionID:
                  type: string
                  format: uuid
                studentID:
                  type: string
                  format: uuid
      responses:
        '200':
          description: successful operation
        '409':
          description: Name is already in use
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Name is already in use
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
    delete:
      tags:
        - Attendings/Посещаемость(отметка о посещении)
      summary: Удаление сессии
      parameters:
        - name: attendingID
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: successful operation
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized

  /auth/login:
    post:
      tags:
        - Auth/Аутентификация
      summary: log in
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                  example: my email
                password:
                  type: string
                  example: my password
      responses:
        '200':
          description: Успешное выполнение, iat указывается в днях
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    newAccessToken:
                      type: string
                      example: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c'
                    newRefreshToken:
                      type: string
                      example: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c'
                    accessExpiresIn:
                      type: string
                      example: '1d'
                    refreshExpiresIn:
                      type: string
                      example: '7d'
        '401':
          description: Неавторизованный доступ
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Unauthorized
  
  /auth/registration:
    post:
      tags:
        - Auth/Аутентификация
      summary: sign in
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                  example: my email
                lastname:
                  type: string
                  example: Амантаев
                firstname:
                  type: string
                  example: Артур
                middlename:
                  type: string
                  example: Махмудович
                password:
                  type: string
                  example: my password
      responses:
        '200':
          description: Успешное выполнение, iat указывается в днях
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    newAccessToken:
                      type: string
                      example: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c'
                    newRefreshToken:
                      type: string
                      example: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c'
                    accessExpiresIn:
                      type: string
                      example: '1d'
                    refreshExpiresIn:
                      type: string
                      example: '7d'
        '409':
          description: Пользователь с таким email уже зарегистрирован
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Conflict

  /auth/refresh:
    post:
      tags:
        - Auth/Аутентификация
      summary: Обновление токена
      parameters:
        - name: refreshToken
          in: header
          description: refreshToken
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Успешное выполнение
          content:
            application/json:
              schema:
                type: object
                properties:
                  newAccessToken:
                    type: string
                    example: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c'
        '400':
          description: невалидные данные

```