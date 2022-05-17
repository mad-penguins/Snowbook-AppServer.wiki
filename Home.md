Welcome to the Snowbook-AppServer wiki!


## API


* ### `GET /`
  Возвращает строку 'Hello, World!'.



* ### `GET /register`
  Регистрация пользователя.

  Параметры:
  
  Name | Value
  -----|------
  `username` | имя пользователя
  `password` | пароль

  Ответ (JSON):

  Name | Value
  -----|------
  `register` | 'OK'



* ### `GET /login`
  Возвращает сгенерированный токен для пользователя.

  Параметры:
  
  Name | Value
  -----|------
  `username` | имя пользователя
  `password` | пароль

  Ответ (JSON):

  Name | Value
  -----|------
  `login` | 'OK'
  `token` | токен



* ### `GET /notes/{token}`
  Возвращает список, состоящий из `note_id` заметок.

  Ответ (JSON):

  Name | Value
  -----|------
  `getAllNotes` | 'OK'
  `notes` | список `note_id`



* ### `GET /notes/{note_id}/{token}`
  Возвращает заметку.

  Ответ (JSON):

  Name | Value
  -----|------
  `getNote` | 'OK'
  `note` | заметка

  Заметка (JSON):

  Name | Value
  -----|------
  `id` | идентификатор
  `title` | название заметки
  `text` | текст заметки



* ### `GET /notes/new/{token}`
  Создает заметку и возвращает присвоенный ей `note_id`.

  Параметры:
  
  Name | Value
  -----|------
  `title` | название заметки
  `text` | текст заметки

  Ответ (JSON):

  Name | Value
  -----|------
  `createNewNote` | 'OK'
  `note_id` | идентификатор



* ### `GET /notes/{note_id}/update/{token}`
  Обновляет заметку с идентификатором `note_id`.

  Параметры:
  
  Name | Value
  -----|------
  `title` | название заметки
  `text` | текст заметки

  Ответ (JSON):

  Name | Value
  -----|------
  `updateNote` | 'OK'


* ### `GET/notes/{note_id}/delete/{token}`
  Удаляет заметку с идентификатором `note_id`.

  Ответ (JSON):

  Name | Value
  -----|------
  `deleteNote` | 'OK'

