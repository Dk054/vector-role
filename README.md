# Vector Role

Ansible роль для установки и настройки Vector.

## Переменные

| Переменная | Значение по умолчанию | Описание |
|------------|----------------------|----------|
| `vector_version` | "0.39.0" | Версия Vector для установки |

## Пример использования

```yaml
- hosts: vector
  roles:
    - role: vector_role
      vector_version: "0.40.0"
