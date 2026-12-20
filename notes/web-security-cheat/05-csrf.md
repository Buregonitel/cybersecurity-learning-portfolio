# Cross-Site Request Forgery (CSRF) — Шпаргалка

## Когда срабатывает

- Запрос меняет состояние (POST/PUT/DELETE или GET с побочным эффектом)
- Аутентификация через cookie
- Нет (или слабый) anti-CSRF токен
- Нет нормальной проверки Origin / Referer
- Нет ограничения SameSite у cookie

## Базовая форма атаки

```html
<form action="https://target.com/change-email" method="POST">
  <input type="hidden" name="email" value="attacker@evil.com">
</form>
<script>document.forms[0].submit();</script>
```

## Типичные обходы

| Защита | Идея обхода |
|--------|-------------|
| Токен только в теле POST | Перейти на GET (если метод не проверяется) |
| Токен проверяется не для всех методов | Сменить метод |
| Проверка Referer | Убрать Referer / data: URI / open redirect |
| Токен связан с cookie | Токен не сверяется с сессией |
| SameSite=Lax | GET или top-level навигация (старые браузеры) |

## Чеклист тестирования

1. Найти state-changing запрос
2. Убрать или изменить CSRF-токен → всё ещё работает?
3. Сменить метод (POST ↔ GET)
4. Отправить с внешнего origin
5. Проверить обработку Origin / Referer
6. Посмотреть атрибут SameSite у cookie

## Защита

- Synchronizer token pattern (или double-submit cookie)
- SameSite=Strict или Lax
- Проверка Origin / Referer как дополнительный слой
- Для API — кастомные заголовки (вызывают preflight)
- Повторная аутентификация для критичных действий
