# Указатель свидетельств

Источники — предоставленные учебные файлы в текстовом виде. Номер указывает раздел исходного пакета. В таблице приведены только сведения, необходимые для повторения анализа. [Вернуться к отчёту](report.md)

| Код | Файл | Опорный факт | Связь с отчётом |
|---|---|---|---|
| E1 | 01-system.md | Сессия устанавливается до обработчика. Проверка объекта на этом этапе не выполняется. Назначение 301 ограничено G1. | §§ 2–3, R1–R2 |
| E2.1 | 02-access.md | Нет user_id — ответ 401. Выход удаляет сессию на сервере. | R11 |
| E2.2 | 02-access.md | После findReportById объект целиком передаётся в ответ 200. | R1, R7 |
| E2.3 | 02-access.md | Перед setGrade проверяется только роль teacher. | R2 |
| E3.1 | 03-input-output.md | Значение title входит в текст запроса до вызова query. | R3 |
| E3.2 | 03-input-output.md | Заголовок студента попадает в innerHTML. | R4 |
| E3.3 | 03-input-output.md | Лимит 5 MiB, внутреннее имя, обработчик выдачи. | R9 |
| E4.1 | 04-api-csrf.md | POST смены контакта использует cookie. Проверяются сессия и формат. | R5 |
| E4.2 | 04-api-csrf.md | Контракт допускает display_name, функция записывает все поля. | R6 |
| E4.3 | 04-api-csrf.md | В модели ответа шесть полей, включая контакт и заметку. | R7 |
| E4.4 | 04-api-csrf.md | Заявлено ограничение частоты без параметров. | R10 |
| E5.1 | 05-operations.md | Шаблон сохраняет токен и тело запроса целиком. | R8 |
| E5.2 | 05-operations.md | Контролируются форма и доля 5xx. Копирование раз в сутки. | R12 |
| E5.3 | 05-operations.md | CI проверяет синтаксис и свою загрузку. Двух проверок запрета нет. | R1, R6, § 7 |

### Рекомендации OWASP

Эти материалы объясняют меры защиты. Факты об учебном приложении устанавливаются по материалам кейса.

- [Проверка полномочий](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Параметризованные запросы](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Контексты вывода и XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Защита от CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Разрешённые поля модели](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- [Безопасность REST](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [Журналирование](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

