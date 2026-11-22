Это приложение основано на официальном руководстве Flask, ниже его адрес, все взято от туда и протестировано.
Дело в том, что официальное руководство Flask (раздел Tutorial) предлагает создать **блог под названием Flaskr**: пользователи могут регистрироваться, входить, публиковать записи, а авторы — редактировать и удалять свои посты. В конце учебник ещё показывает, как упаковать проект и протестировать его. Ниже — всё то же самое, но в виде понятной пошаговой инструкции с готовым кодом. [```[2](https://flask.palletsprojects.com/en/stable/tutorial/)```](https://flask.palletsprojects.com/en/stable/tutorial/)

## Подготовка проекта

Создайте папку и виртуальное окружение:

```bash
mkdir flask-tutorial
cd flask-tutorial
python3 -m venv .venv
.venv/bin/activate          # Windows: .venv\Scripts\activate
pip install Flask
```

Итоговая структура проекта будет такой: [```[11](https://flask.palletsprojects.com/en/stable/tutorial/layout/)```](https://flask.palletsprojects.com/en/stable/tutorial/layout/)

```
flask-tutorial/
├── flaskr/                # пакет с кодом приложения
│   ├── __init__.py
│   ├── db.py
│   ├── schema.sql
│   ├── auth.py
│   ├── blog.py
│   ├── templates/
│   │   ├── base.html
│   │   ├── auth/  (register.html, login.html)
│   │   └── blog/  (index.html, create.html, update.html)
│   └── static/
│       └── style.css
└── .venv/
```

Создайте папки:

```bash
mkdir flaskr flaskr/templates flaskr/templates/auth flaskr/templates/blog flaskr/static
```

## Шаг 1. Фабрика приложения — `flaskr/__init__.py`

Flask использует «фабрику» — функцию, которая создаёт и настраивает приложение. Это удобнее, чем глобальный объект `app`, когда проект растёт. [```[12](https://flask.palletsprojects.com/en/stable/tutorial/factory/)```](https://flask.palletsprojects.com/en/stable/tutorial/factory/)

```python
import os
from flask import Flask


def create_app(test_config=None):
    # создаём и настраиваем приложение
    app = Flask(__name__, instance_relative_config=True)
    app.config.from_mapping(
        SECRET_KEY='dev',
        DATABASE=os.path.join(app.instance_path, 'flaskr.sqlite'),
    )

    if test_config is None:
        # загружаем config.py из папки instance, если он есть
        app.config.from_pyfile('config.py', silent=True)
    else:
        app.config.from_mapping(test_config)

    # гарантируем, что папка instance существует
    os.makedirs(app.instance_path, exist_ok=True)

    # простой тестовый маршрут
    @app.route('/hello')
    def hello():
        return 'Hello, World!'

    return app
```

Запустите и проверьте:

```bash
flask --app flaskr run --debug
```

Откройте `http://127.0.0.1:5000/hello` — должно появиться «Hello, World!». Оставьте сервер запущенным, дальше он будет сам перезагружаться при правках кода.

## Шаг 2. База данных — `flaskr/db.py` и `flaskr/schema.sql`

Приложение хранит пользователей и посты в SQLite — встроенном в Python движке, сервер не нужен. [```[13](https://flask.palletsprojects.com/en/stable/tutorial/database/)```](https://flask.palletsprojects.com/en/stable/tutorial/database/)

**`flaskr/schema.sql`** — схема таблиц:

```sql
DROP TABLE IF EXISTS user;
DROP TABLE IF EXISTS post;

CREATE TABLE user (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL
);

CREATE TABLE post (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  author_id INTEGER NOT NULL,
  created TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  FOREIGN KEY (author_id) REFERENCES user (id)
);
```

**`flaskr/db.py`** — подключение к базе и команда `init-db`:

```python
import sqlite3
from datetime import datetime

import click
from flask import current_app, g


def get_db():
    if 'db' not in g:
        g.db = sqlite3.connect(
            current_app.config['DATABASE'],
            detect_types=sqlite3.PARSE_DECLTYPES,
        )
        g.db.row_factory = sqlite3.Row
    return g.db


def close_db(e=None):
    db = g.pop('db', None)
    if db is not None:
        db.close()


def init_db():
    db = get_db()
    with current_app.open_resource('schema.sql') as f:
        db.executescript(f.read().decode('utf8'))


@click.command('init-db')
def init_db_command():
    """Очистить данные и создать таблицы заново."""
    init_db()
    click.echo('Initialized the database.')


sqlite3.register_converter(
    'timestamp', lambda v: datetime.fromisoformat(v.decode())
)


def init_app(app):
    app.teardown_appcontext(close_db)
    app.cli.add_command(init_db_command)
```

Логика здесь такая: `get_db()` возвращает соединение, привязанное к текущему запросу через объект `g`, а `close_db` закрывает его после ответа. `init_app` регистрирует всё это в приложении — её нужно вызвать в фабрике. Добавьте в конец `create_app` перед `return app`:

```python
    from . import db
    db.init_app(app)

    return app
```

Теперь создайте базу:

```bash
flask --app flaskr init-db
```

В папке `instance` появится файл `flaskr.sqlite`.

## Шаг 3. Авторизация — `flaskr/auth.py`

Blueprint — способ сгруппировать связанные маршруты в отдельном модуле. Auth-блюпринт отвечает за регистрацию, вход и выход. [```[14](https://flask.palletsprojects.com/en/stable/tutorial/views/)```](https://flask.palletsprojects.com/en/stable/tutorial/views/)

**`flaskr/auth.py`** (полностью):

```python
import functools

from flask import (
    Blueprint, flash, g, redirect, render_template, request, session, url_for
)
from werkzeug.security import check_password_hash, generate_password_hash

from flaskr.db import get_db

bp = Blueprint('auth', __name__, url_prefix='/auth')


@bp.route('/register', methods=('GET', 'POST'))
def register():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        db = get_db()
        error = None

        if not username:
            error = 'Username is required.'
        elif not password:
            error = 'Password is required.'

        if error is None:
            try:
                db.execute(
                    "INSERT INTO user (username, password) VALUES (?, ?)",
                    (username, generate_password_hash(password)),
                )
                db.commit()
            except db.IntegrityError:
                error = f"User {username} is already registered."
            else:
                return redirect(url_for("auth.login"))

        flash(error)

    return render_template('auth/register.html')


@bp.route('/login', methods=('GET', 'POST'))
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        db = get_db()
        error = None
        user = db.execute(
            'SELECT * FROM user WHERE username = ?', (username,)
        ).fetchone()

        if user is None:
            error = 'Incorrect username.'
        elif not check_password_hash(user['password'], password):
            error = 'Incorrect password.'

        if error is None:
            session.clear()
            session['user_id'] = user['id']
            return redirect(url_for('index'))

        flash(error)

    return render_template('auth/login.html')


@bp.before_app_request
def load_logged_in_user():
    user_id = session.get('user_id')

    if user_id is None:
        g.user = None
    else:
        g.user = get_db().execute(
            'SELECT * FROM user WHERE id = ?', (user_id,)
        ).fetchone()


@bp.route('/logout')
def logout():
    session.clear()
    return redirect(url_for('index'))


def login_required(view):
    @functools.wraps(view)
    def wrapped_view(**kwargs):
        if g.user is None:
            return redirect(url_for('auth.login'))
        return view(**kwargs)

    return wrapped_view
```

Важные моменты: пароли **не хранятся открыто** — только хеш через `generate_password_hash()`; сессия с `user_id` живёт в подписанной cookie; `load_logged_in_user` перед каждым запросом кладёт данные пользователя в `g.user`; декоратор `login_required` будет защищать блоговые страницы.

Зарегистрируйте блюпринт в фабрике — в конец `create_app` перед `return app`:

```python
    from . import auth
    app.register_blueprint(auth.bp)

    return app
```

## Шаг 4. Шаблоны

Файлы шаблонов лежат в `flaskr/templates/`. Jinja подставляет в них данные, а автозащита от XSS включена по умолчанию. [```[16](https://flask.palletsprojects.com/en/stable/tutorial/templates/)```](https://flask.palletsprojects.com/en/stable/tutorial/templates/)

**`flaskr/templates/base.html`** — общий каркас всех страниц:

```html
<!doctype html>
<title>{% block title %}{% endblock %} - Flaskr</title>
<link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
<nav>
  <h1>Flaskr</h1>
  <ul>
    {% if g.user %}
      <li><span>{{ g.user['username'] }}</span>
      <li><a href="{{ url_for('auth.logout') }}">Log Out</a>
    {% else %}
      <li><a href="{{ url_for('auth.register') }}">Register</a>
      <li><a href="{{ url_for('auth.login') }}">Log In</a>
    {% endif %}
  </ul>
</nav>
<section class="content">
  <header>
    {% block header %}{% endblock %}
  </header>
  {% for message in get_flashed_messages() %}
    <div class="flash">{{ message }}</div>
  {% endfor %}
  {% block content %}{% endblock %}
</section>
```

**`flaskr/templates/auth/register.html`**:

```html
{% extends 'base.html' %}

{% block header %}
  <h1>{% block title %}Register{% endblock %}</h1>
{% endblock %}

{% block content %}
  <form method="post">
    <label for="username">Username</label>
    <input name="username" id="username" required>
    <label for="password">Password</label>
    <input type="password" name="password" id="password" required>
    <input type="submit" value="Register">
  </form>
{% endblock %}
```

**`flaskr/templates/auth/login.html`** — то же самое, но заголовок `Log In` и кнопка `Log In`:

```html
{% extends 'base.html' %}

{% block header %}
  <h1>{% block title %}Log In{% endblock %}</h1>
{% endblock %}

{% block content %}
  <form method="post">
    <label for="username">Username</label>
    <input name="username" id="username" required>
    <label for="password">Password</label>
    <input type="password" name="password" id="password" required>
    <input type="submit" value="Log In">
  </form>
{% endblock %}
```

Проверьте: откройте `http://127.0.0.1:5000/auth/register`, зарегистрируйте пользователя — вас должно перебросить на страницу входа. Пока главная страница ещё не написана, после входа вы увидите ошибку — это нормально, идём дальше.

## Шаг 5. Стили — `flaskr/static/style.css`

Чтобы блог выглядел прилично, вставьте официальный стиль из туториала в `flaskr/static/style.css`:

```css
html { font-family: sans-serif; background: #eee; padding: 1rem; }
body { max-width: 960px; margin: 0 auto; background: white; }
h1 { font-family: serif; color: #377ba8; margin: 1rem 0; }
a { color: #377ba8; }
hr { border: none; border-top: 1px solid lightgray; }
nav { background: lightgray; display: flex; align-items: center; padding: 0 1rem; }
nav h1 { flex: auto; margin: 0; }
nav h1 a { text-decoration: none; padding: 0.25rem 0; }
nav ul { display: flex; list-style: none; margin: 0; padding: 0; }
nav ul li a, nav ul li span, header .action {
  display: block; padding: 0.5rem 1rem; color: #377ba8;
  border-bottom: medium none; text-decoration: none;
}
nav ul li a.active { background: #377ba8; color: white; }
nav ul li a:hover { background: #377ba8; color: white; }
.content { padding: 0 1rem 1rem; }
.content > header { border-bottom: 1px solid lightgray; display: flex; align-items: flex-end; }
.content > header h1 { flex: auto; margin: 1rem 0 0.25rem; }
.content > header .action { padding: 0 1rem; }
.post { margin: 1rem 0; }
.post > header { display: flex; align-items: flex-end; font-size: 0.85rem; }
.post > header > div > :first-child { flex: 1; }
.post > header > div > :last-child { margin-left: auto; }
.post > header .about { color: #888; }
.post .body { padding-top: 0.5rem; white-space: pre-line; }
.content:last-child { margin-bottom: 0; }
.content form { margin: 1em 0; display: flex; flex-direction: column; }
.content label { font-weight: bold; margin-bottom: 0.5rem; }
.content input, .content textarea { margin-bottom: 1rem; }
.content form input[type=submit] { align-self: start; min-width: 10em; }
.flash { background: #d1eaf9; border: 1px solid #7db3d7; padding: 0.5rem; margin: 1rem 0; }
.error { background: #f9d1d4; border: 1px solid #d7727d; padding: 0.5rem; margin: 1rem 0; }
```

## Шаг 6. Блог — `flaskr/blog.py` и шаблоны

Главная часть приложения: список постов, создание, редактирование и удаление. [```[15](https://flask.palletsprojects.com/en/stable/tutorial/blog/)```](https://flask.palletsprojects.com/en/stable/tutorial/blog/)

**`flaskr/blog.py`** (полностью):

```python
from flask import (
    Blueprint, flash, g, redirect, render_template, request, url_for
)
from werkzeug.exceptions import abort

from flaskr.auth import login_required
from flaskr.db import get_db

bp = Blueprint('blog', __name__)


@bp.route('/')
def index():
    db = get_db()
    posts = db.execute(
        'SELECT p.id, title, body, created, author_id, username'
        ' FROM post p JOIN user u ON p.author_id = u.id'
        ' ORDER BY created DESC'
    ).fetchall()
    return render_template('blog/index.html', posts=posts)


@bp.route('/create', methods=('GET', 'POST'))
@login_required
def create():
    if request.method == 'POST':
        title = request.form['title']
        body = request.form['body']
        error = None

        if not title:
            error = 'Title is required.'

        if error is not None:
            flash(error)
        else:
            db = get_db()
            db.execute(
                'INSERT INTO post (title, body, author_id)'
                ' VALUES (?, ?, ?)',
                (title, body, g.user['id'])
            )
            db.commit()
            return redirect(url_for('blog.index'))

    return render_template('blog/create.html')


def get_post(id, check_author=True):
    post = get_db().execute(
        'SELECT p.id, title, body, created, author_id, username'
        ' FROM post p JOIN user u ON p.author_id = u.id'
        ' WHERE p.id = ?',
        (id,)
    ).fetchone()

    if post is None:
        abort(404, f"Post id {id} doesn't exist.")
    if check_author and post['author_id'] != g.user['id']:
        abort(403)

    return post


@bp.route('/<int:id>/update', methods=('GET', 'POST'))
@login_required
def update(id):
    post = get_post(id)

    if request.method == 'POST':
        title = request.form['title']
        body = request.form['body']
        error = None

        if not title:
            error = 'Title is required.'

        if error is not None:
            flash(error)
        else:
            db = get_db()
            db.execute(
                'UPDATE post SET title = ?, body = ? WHERE id = ?',
                (title, body, id)
            )
            db.commit()
            return redirect(url_for('blog.index'))

    return render_template('blog/update.html', post=post)


@bp.route('/<int:id>/delete', methods=('POST',))
@login_required
def delete(id):
    get_post(id)
    db = get_db()
    db.execute('DELETE FROM post WHERE id = ?', (id,))
    db.commit()
    return redirect(url_for('blog.index'))
```

Обратите внимание на `get_post`: она не просто достаёт пост, а проверяет, что автор — текущий пользователь, иначе возвращает 403. Маршрут `<int:id>/update` принимает номер поста прямо из URL.

Зарегистрируйте второй блюпринт — в конце `create_app` перед `return app`:

```python
    from . import blog
    app.register_blueprint(blog.bp)
    # делаем blog.index главной страницей "/"
    app.add_url_rule('/', endpoint='index')

    return app
```

Шаблоны блога.

**`flaskr/templates/blog/index.html`** — список постов:

```html
{% extends 'base.html' %}

{% block header %}
  <h1>{% block title %}Posts{% endblock %}</h1>
  {% if g.user %}
    <a class="action" href="{{ url_for('blog.create') }}">New</a>
  {% endif %}
{% endblock %}

{% block content %}
  {% for post in posts %}
    <article class="post">
      <header>
        <div>
          <h1>{{ post['title'] }}</h1>
          <div class="about">by {{ post['username'] }} on {{ post['created'].strftime('%Y-%m-%d') }}</div>
        </div>
        {% if g.user['id'] == post['author_id'] %}
          <a class="action" href="{{ url_for('blog.update', id=post['id']) }}">Edit</a>
        {% endif %}
      </header>
      <p class="body">{{ post['body'] }}</p>
    </article>
    {% if not loop.last %}
      <hr>
    {% endif %}
  {% endfor %}
{% endblock %}
```

**`flaskr/templates/blog/create.html`** — форма новой записи:

```html
{% extends 'base.html' %}

{% block header %}
  <h1>{% block title %}New Post{% endblock %}</h1>
{% endblock %}

{% block content %}
  <form method="post">
    <label for="title">Title</label>
    <input name="title" id="title" value="{{ request.form['title'] }}" required>
    <label for="body">Body</label>
    <textarea name="body" id="body">{{ request.form['body'] }}</textarea>
    <input type="submit" value="Save">
  </form>
{% endblock %}
```

**`flaskr/templates/blog/update.html`** — редактирование с кнопкой удаления:

```html
{% extends 'base.html' %}

{% block header %}
  <h1>{% block title %}Edit "{{ post['title'] }}"{% endblock %}</h1>
{% endblock %}

{% block content %}
  <form method="post">
    <label for="title">Title</label>
    <input name="title" id="title" value="{{ request.form['title'] or post['title'] }}" required>
    <label for="body">Body</label>
    <textarea name="body" id="body">{{ request.form['body'] or post['body'] }}</textarea>
    <input type="submit" value="Save">
  </form>

  <hr>

  <form action="{{ url_for('blog.delete', id=post['id']) }}" method="post">
    <input class="danger" type="submit" value="Delete"
           onclick="return confirm('Are you sure?');">
  </form>
{% endblock %}
```

## Шаг 7. Итоговая проверка

Перезапустите сервер (или он сам перезагрузится) и пройдите полный цикл:

1. Откройте `http://127.0.0.1:5000/` — пустая главная.
2. Зарегистрируйтесь, войдите, нажмите **New**, создайте пару постов.
3. Убедитесь, что кнопка **Edit** и удаление видны только на ваших постах.
4. Выйдите — ссылки Register/Log In вернутся, а «New» исчезнет.

Если что-то не запускается — чаще всего причина в опечатке в имени файла (должен быть именно `flaskr` в нижнем регистре), забытой команде `flask init-db` или в том, что вы запускаете команду не из корневой папки.
