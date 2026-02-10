# 📚 Учебное задание: Laravel 12 — CRUD с ролями и правами доступа

---

## 📖 Теоретическая часть

### 1. **Миграции в Laravel**

Миграции — это система контроля версий базы данных. Они позволяют команде разработчиков изменять схему базы данных приложения и делиться этими изменениями.

**Основные команды:**
```bash
php artisan make:migration название_миграции
php artisan migrate
php artisan migrate:rollback
php artisan migrate:refresh
```

**Типы полей:**
- `foreignId()` — внешний ключ
- `enum()` — перечисление значений
- `index()` — индекс для ускорения поиска
- `constrained()` — автоматическое создание внешнего ключа

---

### 2. **Laravel UI**

Пакет `laravel/ui` предоставляет базовую аутентификацию (регистрация, вход, выход) и шаблоны интерфейса на Bootstrap.

**Установка:**
```bash
composer require laravel/ui
php artisan ui bootstrap --auth
npm install && npm run dev
```

---

### 3. **CRUD (Create, Read, Update, Delete)**

CRUD — это четыре основные операции с данными:

| Операция | Метод | Route | Описание |
|----------|-------|-------|----------|
| Create | POST | `/posts` | Создание новой записи |
| Read | GET | `/posts` | Просмотр списка |
| Read | GET | `/posts/{id}` | Просмотр одной записи |
| Update | PUT/PATCH | `/posts/{id}` | Обновление записи |
| Delete | DELETE | `/posts/{id}` | Удаление записи |

---

### 4. **Роли и права доступа (Gates & Policies)**

**Gates** — это замыкания, которые определяют, может ли пользователь выполнять определённое действие.

**Основные методы:**
- `Gate::define('name', closure)` — определение гейта
- `Gate::allows('name')` — проверка разрешения
- `Gate::denies('name')` — проверка запрета
- `Gate::authorize('name', $model)` — авторизация с исключением
- `@can('name', $model)` — директива Blade

**Blade директивы:**
```blade
@can('update-post', $post)
    <!-- Показать кнопку редактирования -->
@elsecan('view-post', $post)
    <!-- Показать только просмотр -->
@else
    <!-- Нет доступа -->
@endcan
```

---

## 🎯 Практическое задание

### Задача

Реализовать систему управления постами с ограничением доступа на основе ролей пользователей.

### Требования

1. ✅ Добавить поле `user_id` в таблицу `posts`
2. ✅ Добавить поле `role` в таблицу `users`
3. ✅ Установить пакет `laravel/ui` для аутентификации
4. ✅ Реализовать полноценный CRUD для модели `Post`
5. ✅ Ограничить доступ через роли и гейты:
   - **Обычный пользователь** — может просматривать и управлять только своими постами
   - **Администратор** — может управлять всеми постами

---

## 🛠 Пошаговая реализация

### Шаг 1: Создание миграций

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

#### Миграция для поля `user_id` в таблице `posts`

```bash
php artisan make:migration add_user_id_to_posts_table --table=posts
```

**database/migrations/YYYY_MM_DD_add_user_id_to_posts_table.php:**
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->index('user_id');
        });
    }

    public function down(): void
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->dropForeign(['user_id']);
            $table->dropIndex(['user_id']);
            $table->dropColumn('user_id');
        });
    }
};
```

#### Миграция для поля `role` в таблице `users`

```bash
php artisan make:migration add_role_to_users_table --table=users
```

**database/migrations/YYYY_MM_DD_add_role_to_users_table.php:**
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->enum('role', ['user', 'admin'])->default('user');
            $table->index('role');
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropIndex(['role']);
            $table->dropColumn('role');
        });
    }
};
```

**Выполнить миграции:**
```bash
php artisan migrate
```

</details>

---

### Шаг 2: Установка пакета Laravel UI

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

```bash
composer require laravel/ui
```

**Настройка аутентификации:**
```bash
php artisan ui bootstrap --auth
npm install && npm run dev
```

**После установки будут созданы:**
- Маршруты аутентификации
- Контроллеры (`LoginController`, `RegisterController`)
- Представления (`login.blade.php`, `register.blade.php`)

</details>

---

### Шаг 3: Создание модели и контроллера

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

#### Создание модели с контроллером и миграцией

```bash
php artisan make:model Post -mc
```

#### Модель `Post`

**app/Models/Post.php:**
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    protected $fillable = ['title', 'content', 'user_id'];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

#### Контроллер `PostController`

**app/Http/Controllers/PostController.php:**
```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    public function __construct()
    {
        $this->middleware('auth');
    }

    public function index()
    {
        $posts = Gate::allows('admin') 
            ? Post::with('user')->latest()->paginate(10)
            : Post::where('user_id', auth()->id())->with('user')->latest()->paginate(10);
        
        return view('home', compact('posts'));
    }

    public function create()
    {
        return view('posts.create');
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string',
        ]);

        Post::create([
            'title' => $validated['title'],
            'content' => $validated['content'],
            'user_id' => auth()->id(),
        ]);

        return redirect()->route('home')->with('success', 'Post created successfully');
    }

    public function show(Post $post)
    {
        Gate::authorize('view-post', $post);
        return view('posts.show', compact('post'));
    }

    public function edit(Post $post)
    {
        Gate::authorize('update-post', $post);
        return view('posts.edit', compact('post'));
    }

    public function update(Request $request, Post $post)
    {
        Gate::authorize('update-post', $post);
        
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string',
        ]);

        $post->update($validated);

        return redirect()->route('home')->with('success', 'Post updated successfully');
    }

    public function destroy(Post $post)
    {
        Gate::authorize('delete-post', $post);
        
        $post->delete();
        return redirect()->route('home')->with('success', 'Post deleted successfully');
    }
}
```

</details>

---

### Шаг 4: Настройка маршрутов

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

**routes/web.php:**
```php
<?php

use App\Http\Controllers\PostController;
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});

Auth::routes();

Route::middleware(['auth'])->group(function () {
    Route::get('/home', [PostController::class, 'index'])->name('home');
    Route::resource('posts', PostController::class)->except(['index', 'show']);
    Route::get('/posts/{post}', [PostController::class, 'show'])->name('posts.show');
});
```

**Пояснение:**
- `Auth::routes()` — стандартные маршруты аутентификации
- `Route::resource()` — автоматическое создание CRUD маршрутов
- `except(['index', 'show'])` — исключение маршрутов, которые уже определены отдельно

</details>

---

### Шаг 5: Создание гейтов (прав доступа)

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

**app/Providers/AuthServiceProvider.php:**
```php
<?php

namespace App\Providers;

use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Gate;

class AuthServiceProvider extends ServiceProvider
{
    protected $policies = [];

    public function boot(): void
    {
        $this->registerPolicies();

        // Проверка роли администратора
        Gate::define('admin', function (User $user) {
            return $user->role === 'admin';
        });

        // Просмотр поста
        Gate::define('view-post', function (User $user, Post $post) {
            return $user->role === 'admin' || $post->user_id === $user->id;
        });

        // Создание поста (доступно всем авторизованным)
        Gate::define('create-post', function (User $user) {
            return true;
        });

        // Обновление поста
        Gate::define('update-post', function (User $user, Post $post) {
            return $user->role === 'admin' || $post->user_id === $user->id;
        });

        // Удаление поста
        Gate::define('delete-post', function (User $user, Post $post) {
            return $user->role === 'admin' || $post->user_id === $user->id;
        });
    }
}
```

**Важные моменты:**
- Гейты определяются в методе `boot()` провайдера
- Для проверки роли используется `$user->role === 'admin'`
- Для проверки владения постом — `$post->user_id === $user->id`
- Администратор имеет доступ ко всем операциям

</details>

---

### Шаг 6: Создание представлений

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

#### Главная страница с постами

**resources/views/home.blade.php:**
```blade
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">
                    Posts
                    @can('create-post')
                        <a href="{{ route('posts.create') }}" class="btn btn-primary float-end">Create New Post</a>
                    @endcan
                </div>

                <div class="card-body">
                    @if(session('success'))
                        <div class="alert alert-success">
                            {{ session('success') }}
                        </div>
                    @endif

                    @if($posts->count() > 0)
                        <div class="list-group">
                            @foreach($posts as $post)
                                <div class="list-group-item">
                                    <h5 class="mb-1">
                                        <a href="{{ route('posts.show', $post) }}" class="text-decoration-none">
                                            {{ $post->title }}
                                        </a>
                                        @if($post->user_id !== auth()->id())
                                            <span class="badge bg-secondary">by {{ $post->user->name }}</span>
                                        @endif
                                    </h5>
                                    <p class="mb-1">{{ Str::limit($post->content, 100) }}</p>
                                    <small class="text-muted">{{ $post->created_at->diffForHumans() }}</small>
                                    
                                    <div class="float-end">
                                        @can('update-post', $post)
                                            <a href="{{ route('posts.edit', $post) }}" class="btn btn-sm btn-primary">Edit</a>
                                        @endcan
                                        @can('delete-post', $post)
                                            <form action="{{ route('posts.destroy', $post) }}" method="POST" class="d-inline">
                                                @csrf
                                                @method('DELETE')
                                                <button type="submit" class="btn btn-sm btn-danger" 
                                                        onclick="return confirm('Are you sure you want to delete this post?')">Delete</button>
                                            </form>
                                        @endcan
                                    </div>
                                </div>
                            @endforeach
                        </div>

                        <div class="mt-3">
                            {{ $posts->links() }}
                        </div>
                    @else
                        <p class="text-muted">No posts found.</p>
                    @endif
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```

#### Форма создания поста

**resources/views/posts/create.blade.php:**
```blade
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">Create New Post</div>

                <div class="card-body">
                    <form method="POST" action="{{ route('posts.store') }}">
                        @csrf
                        
                        <div class="mb-3">
                            <label for="title" class="form-label">Title</label>
                            <input type="text" class="form-control @error('title') is-invalid @enderror" 
                                   id="title" name="title" value="{{ old('title') }}" required>
                            @error('title')
                                <span class="invalid-feedback" role="alert">
                                    <strong>{{ $message }}</strong>
                                </span>
                            @enderror
                        </div>

                        <div class="mb-3">
                            <label for="content" class="form-label">Content</label>
                            <textarea class="form-control @error('content') is-invalid @enderror" 
                                      id="content" name="content" rows="5" required>{{ old('content') }}</textarea>
                            @error('content')
                                <span class="invalid-feedback" role="alert">
                                    <strong>{{ $message }}</strong>
                                </span>
                            @enderror
                        </div>

                        <button type="submit" class="btn btn-primary">Create Post</button>
                        <a href="{{ route('home') }}" class="btn btn-secondary">Cancel</a>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```

#### Форма редактирования поста

**resources/views/posts/edit.blade.php:**
```blade
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">Edit Post</div>

                <div class="card-body">
                    <form method="POST" action="{{ route('posts.update', $post) }}">
                        @csrf
                        @method('PUT')
                        
                        <div class="mb-3">
                            <label for="title" class="form-label">Title</label>
                            <input type="text" class="form-control @error('title') is-invalid @enderror" 
                                   id="title" name="title" value="{{ old('title', $post->title) }}" required>
                            @error('title')
                                <span class="invalid-feedback" role="alert">
                                    <strong>{{ $message }}</strong>
                                </span>
                            @enderror
                        </div>

                        <div class="mb-3">
                            <label for="content" class="form-label">Content</label>
                            <textarea class="form-control @error('content') is-invalid @enderror" 
                                      id="content" name="content" rows="5" required>{{ old('content', $post->content) }}</textarea>
                            @error('content')
                                <span class="invalid-feedback" role="alert">
                                    <strong>{{ $message }}</strong>
                                </span>
                            @enderror
                        </div>

                        <button type="submit" class="btn btn-primary">Update Post</button>
                        <a href="{{ route('home') }}" class="btn btn-secondary">Cancel</a>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```

#### Просмотр одного поста

**resources/views/posts/show.blade.php:**
```blade
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">
                    {{ $post->title }}
                    <div class="float-end">
                        @can('update-post', $post)
                            <a href="{{ route('posts.edit', $post) }}" class="btn btn-sm btn-primary">Edit</a>
                        @endcan
                        @can('delete-post', $post)
                            <form action="{{ route('posts.destroy', $post) }}" method="POST" class="d-inline">
                                @csrf
                                @method('DELETE')
                                <button type="submit" class="btn btn-sm btn-danger" 
                                        onclick="return confirm('Are you sure you want to delete this post?')">Delete</button>
                            </form>
                        @endcan
                    </div>
                </div>

                <div class="card-body">
                    <p>{{ $post->content }}</p>
                    <hr>
                    <small>Created by: {{ $post->user->name }} on {{ $post->created_at->format('M d, Y') }}</small>
                </div>
            </div>
            
            <a href="{{ route('home') }}" class="btn btn-secondary mt-3">Back to Posts</a>
        </div>
    </div>
</div>
@endsection
```

</details>

---

### Шаг 7: Создание сидов для тестирования

<details>
<summary><b>▶️ Посмотреть решение</b></summary>

**database/seeders/DatabaseSeeder.php:**
```php
<?php

namespace Database\Seeders;

use App\Models\Post;
use App\Models\User;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // Создание администратора
        User::create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'role' => 'admin',
        ]);

        // Создание обычных пользователей
        $users = User::factory(5)->create(['role' => 'user']);

        // Создание постов для каждого пользователя
        foreach ($users as $user) {
            Post::factory(3)->create(['user_id' => $user->id]);
        }
    }
}
```

**Запуск сидов:**
```bash
php artisan db:seed
```

</details>

---

## 📝 Проверка выполнения задания

### Тестирование функционала

1. **Регистрация и вход**
   - Зарегистрируйте нового пользователя
   - Войдите в систему

2. **Создание поста**
   - Перейдите на страницу `/home`
   - Нажмите "Create New Post"
   - Заполните форму и сохраните

3. **Проверка прав доступа**
   
   **Для обычного пользователя:**
   - ✅ Видит только свои посты
   - ✅ Может редактировать и удалять только свои посты
   - ✅ Не видит чужие посты (если не админ)

   **Для администратора** (admin@example.com / password):
   - ✅ Видит все посты всех пользователей
   - ✅ Может редактировать и удалять любые посты
   - ✅ Видит информацию о владельце поста

4. **Проверка гейтов**
   - Попробуйте вручную изменить URL на чужой пост (например, `/posts/999`)
   - Должна появиться ошибка 403 (запрет доступа)

---

## 🎓 Вопросы для самопроверки

1. Что такое миграции и зачем они нужны?
2. В чём разница между `foreignId()` и обычным `unsignedBigInteger()`?
3. Что делает метод `constrained()` при создании внешнего ключа?
4. Как работает директива `@can` в Blade?
5. В чём разница между `Gate::allows()` и `Gate::authorize()`?
6. Почему в методе `index()` используется условие `Gate::allows('admin')`?
7. Что произойдёт, если попытаться открыть страницу редактирования чужого поста?
8. Как работает авторизация на уровне модели (`Post $post`) в маршрутах?

---

## 📚 Полезные ссылки

- [Документация Laravel: Миграции](https://laravel.com/docs/migrations)
- [Документация Laravel: Gates](https://laravel.com/docs/authorization#gates)
- [Документация Laravel: Blade](https://laravel.com/docs/blade)
- [Laravel UI на GitHub](https://github.com/laravel/ui)

---

## 🏆 Итог

Вы реализовали полноценную систему управления постами с:
- ✅ Аутентификацией пользователей
- ✅ Связью "один ко многим" (пользователь → посты)
- ✅ Правами доступа на основе ролей
- ✅ Полноценным CRUD интерфейсом
- ✅ Защитой от несанкционированного доступа

Это задание охватывает ключевые концепции Laravel: **Eloquent ORM**, **маршрутизацию**, **контроллеры**, **представления**, **аутентификацию** и **авторизацию**.
