# Broken Access Control / IDOR — Шпаргалка

## На что смотреть

| Паттерн | Пример |
|---------|--------|
| Предсказуемые ID | `/basket/1`, `/user/12`, `/order?id=5` |
| Роль в запросе | `role=user`, `roleid=1`, `isAdmin=false` |
| Скрытые параметры | `UserId`, `accountId`, `BasketId` |
| Контроль по методу | POST запрещён, GET разрешён (или наоборот) |
| Проверки только на клиенте | Админ-ссылка спрятана в JS, но endpoint открыт |

## Типичные атаки

### Horizontal IDOR
```
/api/user/123  →  /api/user/124
BasketId=5     →  BasketId=6
```

### Vertical privilege escalation
```
roleid=1  →  roleid=2
isAdmin=false  →  isAdmin=true
```

### Mass assignment
```json
{"email":"victim@x.com", "author":"admin@juice-sh.op"}
{"username":"test", "role":"admin"}
```

### Смена HTTP-метода
```
POST /admin/delete  →  403
GET  /admin/delete  →  200
```

### Forced browsing
```
/administrator-panel
/admin
/robots.txt → Disallow: /secret
```

## Чеклист тестирования

1. Собрать все endpoint'ы, принимающие ID или роли
2. Подставить ID другого пользователя
3. Попробовать forced browsing админ-путей
4. Сменить HTTP-метод
5. Добавить / убрать / изменить параметры роли
6. Смотреть утечки данных в ответах (redirect, ошибки)

## Защита

- Авторизация на **сервере** для каждого запроса
- Никогда не доверять роли / владельцу из клиента
- Косвенные ссылки (случайные токены) вместо последовательных ID
- Deny by default
