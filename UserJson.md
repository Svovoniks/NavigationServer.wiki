Класс UserJSON может быть использован для структурированного представления данных о пользователе в приложении, а Pydantic обеспечивает автоматическую валидацию и стандартизацию формата данных.

```

> class UserJSON(BaseModel):
>      authenticated: bool = True
>      name: str = ''
>      email: str = ''
>      session_key: str = ''

```