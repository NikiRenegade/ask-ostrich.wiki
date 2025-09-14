# Domain Model UML
<img width="927" height="1116" alt="Ask Ostrich" src="https://github.com/user-attachments/assets/46c887c4-b084-4441-80e7-30bfe4dc2cf7" />


# Полное описание доменной модели

## SecurityService

### User
Хранит информацию о пользователе.

**Поля:**
- `Id: UUID` — PK, уникальный идентификатор
- `UserName: string` — обязательное, до 256 символов
- `Email: string` — обязательное, до 256 символов
- `PhoneNumber: string` — необязательное
- `FirstName: string` — обязательное, 1–150 символов
- `LastName: string` — обязательное, 1–150 символов

**Назначение:** участвует в опросах, может быть составителем опроса, хранит свои результаты.

### UserRole
Связывает пользователя с его ролями.

- **PK:** `(UserId, Role)`
- **FK:** `UserId → User.Id`

**Роли:**
- **Составитель опроса** — создаёт, редактирует и публикует опросы; добавляет вопросы и варианты; просматривает результаты своих опросов.
- **Участник опроса** — отвечает на вопросы; не имеет доступа к редактированию вопросов и просмотру чужих результатов.

---

## WorkspaceService

### Workspace
Рабочее пространство для организации опросов.

**Поля:** `Id`, `Name`, `CreatedAt`, `CreatedBy`, `UpdatedAt`, `UpdatedBy`, `DeletedAt`  
**FK:** `CreatedBy/UpdatedBy → User.Id`

### Workspace
Связь пользователя с Workspace.

- **PK:** `(WorkspaceId, UserId)`
- **FK:** `WorkspaceId → Workspace.Id`, `UserId → User.Id`

### WorkspaceSurveyAccess
Управляет, какие участники Workspace могут видеть конкретные Survey.

- **Поля:**  
  - `WorkspaceId: UUID` — FK на Workspace  
  - `SurveyId: UUID` — FK на Survey  
  - `UserId: UUID` — FK на User  
- **PK:** `(WorkspaceId, SurveyId, UserId)`  
- **Назначение:** при запросе списка опросов система проверяет наличие записи, чтобы показать участнику только доступные опросы.  
- **Примечание:** SRP соблюдается — отвечает только за доступ, не за ответы или результаты.

---

## SurveyService

### Survey
Опрос или тест, может быть личным (`WorkspaceId=null`) или в Workspace.

**Поля:** `Id`, `WorkspaceId?`, `Title`, `Description`, `IsPublished`, `CreatedAt`, `CreatedBy`, `UpdatedAt`, `UpdatedBy`, `DeletedAt`  
**FK:** `WorkspaceId → Workspace.Id`, `CreatedBy/UpdatedBy → User.Id`

### SurveyLink
Генерируемая ссылка/QR для участия в опросе.

**Поля:** `Id`, `SurveyId`, `ShortUrl`, `QrCodeUrl`, `CreatedAt`  
**FK:** `SurveyId → Survey.Id`

---

## QuestionService

### Question
Вопрос опроса/теста.

**Поля:** `Id`, `SurveyId`, `Text`, `Order`, `Type: QuestionType`, `CreatedAt`, `CreatedBy`, `UpdatedAt`, `UpdatedBy`, `DeletedAt`  
**FK:** `SurveyId → Survey.Id`, `CreatedBy/UpdatedBy → User.Id`

### QuestionOption
Вариант ответа.

**Поля:** `Id`, `QuestionId`, `Text`, `Value`, `Order`, `ImageUrl`, `IsCorrect (nullable)`  
**FK:** `QuestionId → Question.Id`

> **Примечание:** SRP соблюдается — `IsCorrect` хранится только для тестов; для обычных опросов = `null`.

### QuestionType (enum)
- SingleChoice  
- MultipleChoice  
- Dropdown  
- FreeText

---

## ResponseService

### SurveyResponse
Попытка пользователя пройти опрос.

**Поля:**  
- `Id: UUID` — PK  
- `SurveyId: UUID` — FK на Survey  
- `ParticipantId: UUID?` — FK на User  
- `Status: enum { InProgress, Submitted, Expired }` — текущий статус попытки  
- `SubmittedAt: datetime?` — дата и время завершения опроса

**Назначение:**  
- Статус позволяет фронтенду показывать, прошёл ли участник опрос, начал ли, или время истекло.  
- При запросе списка доступных опросов проверяется `Status` и, при необходимости, `Survey.StartAt/EndAt`.

### Answer
Ответ пользователя на вопрос.

**Поля:** `Id`, `SurveyResponseId`, `QuestionId`, `QuestionOptionId?`, `ValueText`  
**FK:** `SurveyResponseId → SurveyResponse.Id`, `QuestionId → Question.Id`, `QuestionOptionId → QuestionOption.Id`

> **Примечание:** не хранит правильность — определяется через `QuestionOption` при необходимости.

---

## Взаимодействие ролей

| Роль               | Создание опроса | Ответы на вопросы | Просмотр статистики| Просмотр своих пройденных опросов| Управление Workspace |
|-------------------|----------------|-----------------|--------------------|--------------------|--------------------|
| Составитель опроса | ✅              | ❌               | ✅                  |❌               | ✅                 |
| Участник опроса    | ❌              | ✅               | ❌                  |✅               | ❌                 |

