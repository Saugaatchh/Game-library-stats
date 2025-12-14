# UML Diagrams - Task Tracker System

## Class Diagram

```mermaid
classDiagram
    class TaskItem {
        +int Id
        +string Title
        +string Description
        +DateTime DueDate
        +Priority Priority
        +Status Status
        +string Assignee
        +TaskItem()
        +ToString() string
        +ToDetailedString() string
    }

    class Priority {
        <<enumeration>>
        Low
        Medium
        High
    }

    class Status {
        <<enumeration>>
        ToDo
        InProgress
        Done
    }

    class IFileService {
        <<interface>>
        +ReadFromFile~T~(string) T?
        +WriteToFile~T~(string, T) void
        +FileExists(string) bool
    }

    class FileService {
        -JsonSerializerOptions _jsonOptions
        +FileService()
        +ReadFromFile~T~(string) T?
        +WriteToFile~T~(string, T) void
        +FileExists(string) bool
    }

    class Logger {
        <<Singleton>>
        -Logger _instance
        -object _lock
        -string _logFilePath
        -Logger()
        +Instance Logger
        +Log(string) void
        +LogException(string, Exception) void
    }

    class TaskManager {
        -List~TaskItem~ _tasks
        -IFileService _fileService
        -string _dataFilePath
        -int _nextId
        +TaskManager(IFileService)
        +LoadTasks() void
        +SaveTasks() void
        +AddTask(TaskItem) void
        +UpdateTask(int, TaskItem) bool
        +DeleteTask(int) bool
        +GetTaskById(int) TaskItem?
        +GetAllTasks() List~TaskItem~
        +SearchByTitle(string) List~TaskItem~
        +SearchByAssignee(string) List~TaskItem~
        +SortByPriority() List~TaskItem~
        +SortByDueDate() List~TaskItem~
        +GetOverdueTasks() List~TaskItem~
        +GetTasksByStatus(Status) List~TaskItem~
        +GenerateReport() string
    }

    class InputValidator {
        <<static>>
        +ReadNonEmptyString(string) string
        +ReadInt(string, int, int) int
        +ReadDate(string) DateTime
        +ReadPriority(string) Priority
        +ReadStatus(string) Status
        +ReadConfirmation(string) bool
    }

    class ConsoleUI {
        -TaskManager _taskManager
        +ConsoleUI(TaskManager)
        +Run() void
        -DisplayMainMenu() void
        -AddNewTask() void
        -ViewAllTasks() void
        -UpdateTask() void
        -DeleteTask() void
        -SearchTasks() void
        -SortTasks() void
        -ViewOverdueTasks() void
        -ViewTasksByStatus() void
        -ViewDetailedTask() void
        -GenerateReport() void
    }

    class Program {
        +Main(string[]) void
    }

    TaskItem --> Priority : uses
    TaskItem --> Status : uses
    FileService ..|> IFileService : implements
    TaskManager --> IFileService : depends on
    TaskManager --> TaskItem : manages
    TaskManager --> Logger : uses
    ConsoleUI --> TaskManager : uses
    ConsoleUI --> InputValidator : uses
    Program --> ConsoleUI : creates
    Program --> TaskManager : creates
    Program --> FileService : creates
    Program --> Logger : uses
```

---

## Sequence Diagram 1: Adding a New Task

```mermaid
sequenceDiagram
    actor User
    participant UI as ConsoleUI
    participant IV as InputValidator
    participant TM as TaskManager
    participant FS as FileService
    participant Logger

    User->>UI: Select "Add New Task"
    UI->>IV: ReadNonEmptyString("title")
    IV->>User: Prompt for title
    User->>IV: Enter title
    IV-->>UI: Return title
    
    UI->>IV: ReadNonEmptyString("description")
    IV->>User: Prompt for description
    User->>IV: Enter description
    IV-->>UI: Return description
    
    UI->>IV: ReadDate("due date")
    IV->>User: Prompt for due date
    User->>IV: Enter date
    IV-->>UI: Return date
    
    UI->>IV: ReadPriority()
    IV->>User: Show priority options
    User->>IV: Select priority
    IV-->>UI: Return Priority enum
    
    UI->>IV: ReadNonEmptyString("assignee")
    IV->>User: Prompt for assignee
    User->>IV: Enter assignee
    IV-->>UI: Return assignee
    
    UI->>UI: Create TaskItem object
    UI->>TM: AddTask(taskItem)
    TM->>TM: Assign ID (nextId++)
    TM->>TM: Add to _tasks list
    TM->>FS: WriteToFile(tasks.json, _tasks)
    FS->>FS: Serialize to JSON
    FS->>FS: Write to file
    FS-->>TM: Success
    TM->>Logger: Log("Added task...")
    Logger->>Logger: Write to application.txt
    TM-->>UI: Task added
    UI->>User: Display success message
```

---

## Sequence Diagram 2: Searching Tasks

```mermaid
sequenceDiagram
    actor User
    participant UI as ConsoleUI
    participant IV as InputValidator
    participant TM as TaskManager
    participant Logger

    User->>UI: Select "Search Tasks"
    UI->>User: Show search options
    User->>UI: Choose "Search by Title"
    
    UI->>IV: ReadNonEmptyString("search term")
    IV->>User: Prompt for search term
    User->>IV: Enter "Important"
    IV-->>UI: Return "Important"
    
    UI->>TM: SearchByTitle("Important")
    TM->>TM: Initialize results list
    
    loop For each task in _tasks
        TM->>TM: Check if title contains "Important"
        alt Match found
            TM->>TM: Add to results
        end
    end
    
    TM->>Logger: Log("Search for 'Important' found X results")
    Logger->>Logger: Write to application.txt
    TM-->>UI: Return results list
    
    UI->>User: Display matching tasks
```
