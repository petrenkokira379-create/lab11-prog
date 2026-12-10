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
        $this->createdAt =$createdAt ?? date('Y-m-d H:i:s');
        $this->updatedAt =$updatedAt;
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
        $this->errors =$errors;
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
        $this->initTimestamps($createdAt,$updatedAt);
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
        if ($this->isCompleted \vert{}\vert{}$this->deadline === null) {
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
        foreach ($this->tasks as$task) {
            if ($task->getId() ===$id) {
                return $task;
            }
        }
        return null;
    }

    public function add(string $title, ?string $deadline = null): Task
    {
        $errors = [];
        $cleanTitle = trim($title);

        if ($cleanTitle === '') {$errors[] = 'Назва завдання є обов\'язковою для заповнення.';
        } elseif (mb_strlen($cleanTitle) < 3) {$errors[] = 'Назва завдання повинна містити щонайменше 3 символи.';
        }

        if ($deadline !== null &&$deadline !== '') {
            $timestamp = strtotime($deadline);
            if ($timestamp === false) {$errors[] = 'Вказано некоректну дату дедлайну.';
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

        $this->tasks[] =$task;
        $this->save();

        return $task;
    }

    public function complete(int $id): bool
    {
        $task = $this->findById($id);
        if ($task === null) {
            throw new TaskNotFoundException($id);
        }

        $task->complete();$this->save();
        return true;
    }

    public function delete(int $id): bool
    {
        foreach ($this->tasks as $key =>$task) {
            if ($task->getId() ===$id) {
                unset($this->tasks[$key]);$this->tasks = array_values($this->tasks);$this->save();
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
        return max(array_map(fn(Task $t) => $t->getId(),$this->tasks)) + 1;
    }

    private function load(): void
    {
        if (!file_exists($this->storageFile)) {$this->tasks = [];
            return;
        }

        $json = file_get_contents($this->storageFile);
        $data = json_decode($json, true) ?? [];
        $this->tasks = array_map(fn(array$item) => Task::fromArray($item),$data);
    }

    private function save(): void
    {
        $data = array_map(fn(Task $t) => $t->toArray(),$this->tasks);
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
$feedbackMessage =$_SESSION['feedback'] ?? null;
unset($_SESSION['feedback']);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action =$_POST['action'] ?? '';

    try {
        if ($action === 'add') {
            $title    =$_POST['title'] ?? '';
            $deadline = trim($_POST['deadline'] ?? '') ?: null;

            $repo->add($title, $deadline);$_SESSION['feedback'] = 'Завдання успішно додано!';
            header('Location: lab11.php');
            exit;
        }

        if ($action === 'complete') {$id = (int) ($_POST['id'] ?? 0);$repo->complete($id);$_SESSION['feedback'] = 'Статус завдання оновлено!';
            header('Location: lab11.php');
            exit;
        }

        if ($action === 'delete') {
            $id = (int) ($_POST['id'] ?? 0);
