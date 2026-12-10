# Лабораторна робота №11
**Тема:** Застосування інтерфейсів, трейтів та обробки винятків у PHP. Рефакторинг проєкту «Менеджер завдань»: виділення контракту сховища `TaskStorageInterface`, інтеграція трейта `TimestampableTrait` для аудиту часу створення та зміни завдань, розробка спеціалізованої ієрархії винятків (`TaskNotFoundException`, `ValidationException`) та організація стійкої обробки помилок за допомогою блоків `try...catch...finally`.  
**Виконала:** Петренко Кіра, група КН-25

---

## 1. Кодова база

### Файл `TaskStorageInterface.php`

```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/Task.php';

interface TaskStorageInterface
{
    public function findAll(): array;

    public function findById(int $id): ?Task;

    public function add(string $title, ?string $deadline = null): Task;

    public function complete(int $id): bool;

    public function delete(int $id): bool;

    public function countCompleted(): int;

    public function countOverdue(): int;
}
```

### Файл `TimestampableTrait.php`

```php
<?php
declare(strict_types=1);

trait TimestampableTrait
{
    private string $createdAt;
    private ?string $updatedAt = null;

    public function initTimestamps(?string $createdAt = null, ?string $updatedAt = null): void
    {
        $this->createdAt = $createdAt ?? date('Y-m-d H:i:s');
        $this->updatedAt = $updatedAt;
    }

    public function touch(): void
    {
        $this->updatedAt = date('Y-m-d H:i:s');
    }

    public function getCreatedAt(): string
    {
        return $this->createdAt;
    }

    public function getUpdatedAt(): ?string
    {
        return $this->updatedAt;
    }
}
```

### Файл `Exceptions.php`

```php
<?php
declare(strict_types=1);

class TaskManagerException extends RuntimeException
{
}

class TaskNotFoundException extends TaskManagerException
{
    public function __construct(int $taskId)
    {
        parent::__construct("Завдання з ідентифікатором #{$taskId} не знайдено.", 404);
    }
}

class ValidationException extends TaskManagerException
{
    private array $errors;

    public function __construct(array $errors)
    {
        $this->errors = $errors;
        parent::__construct('Помилка валідації даних форми: ' . implode(', ', $errors), 422);
    }

    public function getErrors(): array
    {
        return $this->errors;
    }
}
```

### Оновлений клас `Task` (`Task.php`)

```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/TimestampableTrait.php';

class Task
{
    use TimestampableTrait;

    public function __construct(
        public readonly int $id,
        private string $title,
        private bool $isCompleted = false,
        private ?string $deadline = null,
        ?string $createdAt = null,
        ?string $updatedAt = null,
    ) {
        $this->initTimestamps($createdAt, $updatedAt);
    }

    public function getId(): int
    {
        return $this->id;
    }

    public function getTitle(): string
    {
        return $this->title;
    }

    public function isCompleted(): bool
    {
        return $this->isCompleted;
    }

    public function getDeadline(): ?string
    {
        return $this->deadline;
    }

    public function isOverdue(): bool
    {
        if ($this->isCompleted || $this->deadline === null) {
            return false;
        }
        return strtotime($this->deadline) < time();
    }

    public function complete(): void
    {
        $this->isCompleted = true;
        $this->touch();
    }

    public function getStatusLabel(): string
    {
        if ($this->isCompleted) {
            return 'Виконано';
        }
        if ($this->isOverdue()) {
            return 'Прострочено';
        }
        return 'В процесі';
    }

    public function toArray(): array
    {
        return [
            'id'          => $this->id,
            'title'       => $this->title,
            'isCompleted' => $this->isCompleted,
            'deadline'    => $this->deadline,
            'createdAt'   => $this->getCreatedAt(),
            'updatedAt'   => $this->getUpdatedAt(),
        ];
    }

    public static function fromArray(array $data): self
    {
        return new self(
            id:          (int) $data['id'],
            title:       (string) $data['title'],
            isCompleted: (bool) ($data['isCompleted'] ?? false),
            deadline:    $data['deadline'] ?? null,
            createdAt:   $data['createdAt'] ?? null,
            updatedAt:   $data['updatedAt'] ?? null,
        );
    }
}
```

### Оновлений клас `TaskRepository` (`TaskRepository.php`)

```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/Task.php';
require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/Exceptions.php';

class TaskRepository implements TaskStorageInterface
{
    private array $tasks = [];

    public function __construct(private string $storageFile)
    {
        $this->load();
    }

    public function findAll(): array
    {
        return $this->tasks;
    }

    public function findById(int $id): ?Task
    {
        foreach ($this->tasks as $task) {
            if ($task->getId() === $id) {
                return $task;
            }
        }
        return null;
    }

    public function add(string $title, ?string $deadline = null): Task
    {
        $errors = [];
        $cleanTitle = trim($title);

        if ($cleanTitle === '') {
            $errors[] = 'Назва завдання є обов\'язковою для заповнення.';
        } elseif (mb_strlen($cleanTitle) < 3) {
            $errors[] = 'Назва завдання повинна містити щонайменше 3 символи.';
        }

        if ($deadline !== null && $deadline !== '') {
            $timestamp = strtotime($deadline);
            if ($timestamp === false) {
                $errors[] = 'Вказано некоректну дату дедлайну.';
            }
        } else {
            $deadline = null;
        }

        if (!empty($errors)) {
            throw new ValidationException($errors);
        }

        $task = new Task(
            id:          $this->generateNextId(),
            title:       $cleanTitle,
            isCompleted: false,
            deadline:    $deadline,
        );

        $this->tasks[] = $task;
        $this->save();

        return $task;
    }

    public function complete(int $id): bool
    {
        $task = $this->findById($id);
        if ($task === null) {
            throw new TaskNotFoundException($id);
        }

        $task->complete();
        $this->save();
        return true;
    }

    public function delete(int $id): bool
    {
        foreach ($this->tasks as $key => $task) {
            if ($task->getId() === $id) {
                unset($this->tasks[$key]);
                $this->tasks = array_values($this->tasks);
                $this->save();
                return true;
            }
        }

        throw new TaskNotFoundException($id);
    }

    public function countCompleted(): int
    {
        return count(array_filter($this->tasks, fn(Task $t) => $t->isCompleted()));
    }

    public function countOverdue(): int
    {
        return count(array_filter($this->tasks, fn(Task $t) => $t->isOverdue()));
    }

    private function generateNextId(): int
    {
        if (empty($this->tasks)) {
            return 1;
        }
        return max(array_map(fn(Task $t) => $t->getId(), $this->tasks)) + 1;
    }

    private function load(): void
    {
        if (!file_exists($this->storageFile)) {
            $this->tasks = [];
            return;
        }

        $json = file_get_contents($this->storageFile);
        $data = json_decode($json, true) ?? [];
        $this->tasks = array_map(fn(array $item) => Task::fromArray($item), $data);
    }

    private function save(): void
    {
        $data = array_map(fn(Task $t) => $t->toArray(), $this->tasks);
        file_put_contents(
            $this->storageFile,
            json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE)
        );
    }
}
```

### Контролер та обробка винятків (`lab11.php`)

```php
<?php
declare(strict_types=1);

session_start();

require_once __DIR__ . '/Task.php';
require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/TaskRepository.php';
require_once __DIR__ . '/Exceptions.php';

$repo = new TaskRepository(__DIR__ . '/tasks_lab11.json');

$formErrors = [];
$feedbackMessage = $_SESSION['feedback'] ?? null;
unset($_SESSION['feedback']);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action = $_POST['action'] ?? '';

    try {
        if ($action === 'add') {
            $title    = $_POST['title'] ?? '';
            $deadline = trim($_POST['deadline'] ?? '') ?: null;

            $repo->add($title, $deadline);
            $_SESSION['feedback'] = 'Завдання успішно додано!';
            header('Location: lab11.php');
            exit;
        }

        if ($action === 'complete') {
            $id = (int) ($_POST['id'] ?? 0);
            $repo->complete($id);
            $_SESSION['feedback'] = 'Статус завдання оновлено!';
            header('Location: lab11.php');
            exit;
        }

        if ($action === 'delete') {
            $id = (int) ($_POST['id'] ?? 0);
            $repo->delete($id);
            $_SESSION['feedback'] = 'Завдання видалено!';
            header('Location: lab11.php');
            exit;
        }
    } catch (ValidationException $e) {
        $formErrors = $e->getErrors();
    } catch (TaskNotFoundException $e) {
        $formErrors = [$e->getMessage()];
    } catch (TaskManagerException $e) {
        $formErrors = ['Помилка програми: ' . $e->getMessage()];
    } catch (Throwable $e) {
        $formErrors = ['Критичний збій обробки запиту. Зверніться до техпідтримки.'];
    } finally {
    }
}

$tasks = $repo->findAll();
?>
```

---

## 2. Графічне підтвердження результатів

**Перехоплення помилки валідації (`ValidationException`):**

![Помилка валідації](lab11_error.png)

**Створення завдань із міткою часу та оновлення через `touch()`:**

![Аудит часу створення та оновлення](lab11_timestamps.png)

---

## 3. Аналіз сховища даних (`tasks_lab11.json`)

![Вміст файлу tasks_lab11.json](lab11_json.png)

```json
[
    {
        "id": 1,
        "title": "Реалізувати інтерфейс TaskStorageInterface",
        "isCompleted": true,
        "deadline": null,
        "createdAt": "2026-12-10 07:41:48",
        "updatedAt": "2026-12-10 07:42:17"
    },
    {
        "id": 2,
        "title": "Перевірити роботу трейта TimestampableTrait",
        "isCompleted": false,
        "deadline": null,
        "createdAt": "2026-12-10 07:42:04",
        "updatedAt": null
    }
]
```

---

## 4. Посилання на коміт у GitHub

https://github.com/petrenkokira379-create/lab11-prog/commit/c2a14cbff82694b0c5e7c90645dad9176910cf56

---

## 5. Відповіді на контрольні запитання

1. **Різниця між інтерфейсом та абстрактним класом — у чому полягає відмінність між `interface` та `abstract class`, і чому для сховища `TaskStorageInterface` обрано саме інтерфейс?**  
   Інтерфейс (`interface`) задає виключно публічний контракт — список сигнатур методів без реалізації та без стану (властивостей), причому один клас може реалізовувати одночасно кілька інтерфейсів (`implements`). Абстрактний клас (`abstract class`) може містити як абстрактні методи, так і вже реалізовані методи та властивості, але PHP підтримує лише одиночне спадкування (`extends`). Для сховища обрано саме інтерфейс `TaskStorageInterface`, оскільки різні способи збереження даних (JSON-файл, реляційна БД через PDO, сесія чи пам'ять) мають зовсім різну внутрішню будову та не потребують спільного базового стану — нам важливо лише гарантувати однаковий набір публічних операцій (`add`, `findAll`, `complete`, `delete`).

2. **Переваги слабого зв’язку (Loose Coupling) — як саме підключення репозиторію через контракт `TaskStorageInterface` полегшить майбутній перехід від JSON-файлів до бази даних MySQL за допомогою PDO?**  
   Завдяки контракту `TaskStorageInterface` контролер (`index.php` / `lab11.php`) взаємодіє лише з абстрактними методами інтерфейсу і нічого не знає про те, де фізично зберігаються дані. Щоб перейти на MySQL, достатньо створити новий клас `MysqlTaskRepository implements TaskStorageInterface`, реалізувати в ньому ті самі методи за допомогою SQL-запитів і PDO, та замінити один рядок створення об'єкта сховища у точці входу — весь інший код обробки запитів, винятків і HTML-шаблону залишиться без змін.

3. **Горизонтальне перевикористання через трейти — яку проблему розв’язує `TimestampableTrait` в умовах відсутності множинного наслідування класів у PHP?**  
   У PHP клас може успадковувати лише один батьківський клас. Якби логіку роботи з часом створення (`createdAt`) та оновлення (`updatedAt`) довелося виносити у базовий клас, ми не змогли б повторно використати її в інших сутностях (наприклад, `User`, `Category`, `Comment`), якщо вони вже успадковують інші класи. Трейт `TimestampableTrait` дозволяє «підмішати» готові властивості та методи аудиту часу (`initTimestamps()`, `touch()`, геттери) у будь-яку кількість незалежних класів без дублювання коду та без побудови складної ієрархії спадкування.

4. **Черговість перехоплення у блоках `catch` — чому блок `catch (ValidationException $e)` обов’язково повинен розміщуватися перед `catch (TaskManagerException $e)` та `catch (Throwable $e)`?**  
   PHP перевіряє блоки `catch` послідовно зверху вниз і виконує перший блок, тип якого збігається з класом винятку або є його батьківським класом. Оскільки `ValidationException` успадковує `TaskManagerException`, а той, своєю чергою, успадковує `RuntimeException` та інтерфейс `Throwable`, розміщення загального блоку `catch (Throwable $e)` або `catch (TaskManagerException $e)` на початку призвело б до того, що він перехопив би абсолютно всі помилки, і спеціалізований блок `catch (ValidationException $e)` (де викликається специфічний метод `$e->getErrors()`) ніколи б не виконався.

5. **Призначення секції `finally` — за яких обставин виконується код всередині блоку `finally`, і які завдання з вивільнення системних ресурсів доцільно в ньому розташовувати?**  
   Код у секції `finally` виконується завжди — незалежно від того, чи виник виняток у блоці `try`, чи був він перехоплений у `catch`, чи скрипт завершився успішно (навіть якщо всередині `try` або `catch` викликається `return`). У блоці `finally` доцільно розташовувати обов'язкове прибирання та вивільнення ресурсів: закриття файлових дескрипторів (`fclose()`), розрив мережевих з'єднань або транзакцій БД, зняття блокувань файлів (`flock`), а також запис фінального повідомлення в системний журнал аудиту.
