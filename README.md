# Task & Project Tracker System

A console-based task management system built in C# as part of the CET2007 Assignment.
## Features

- ✅ **Task Management**: Create, read, update, and delete tasks
- 🔍 **Search Functionality**: Find tasks by title or assignee (Linear Search)
- 📊 **Sorting Algorithms**: Sort by priority (Bubble Sort) or due date (Built-in Sort)
- 💾 **Data Persistence**: JSON file storage for tasks
- 📝 **Logging**: Comprehensive logging system with timestamps
- ⚠️ **Error Handling**: Robust exception handling throughout the application
- 🎯 **Filter & Reports**: View overdue tasks, filter by status, generate summary reports

## Design Patterns Used

1. **Singleton Pattern**: `Logger` class ensures a single logging instance across the application
2. **Repository Pattern**: `FileService` abstracts data access operations
3. **Interface Segregation**: `IFileService` interface for flexible file operations

## Project Structure

```
TaskTracker/
├── TaskTracker.App/           # Main Console Application
│   ├── Models/
│   │   ├── TaskItem.cs        # Core task model
│   │   ├── Priority.cs        # Priority enum
│   │   └── Status.cs          # Status enum
│   ├── Services/
│   │   ├── FileService.cs     # JSON persistence (Repository Pattern)
│   │   ├── Logger.cs          # Singleton logger
│   │   └── TaskManager.cs     # Business logic & algorithms
│   ├── Helpers/
│   │   └── InputValidator.cs  # Input validation utilities
│   ├── ConsoleUI.cs           # User interface
│   └── Program.cs             # Entry point
└── TaskTracker.Tests/         # Unit Tests (xUnit)
    └── TaskManagerTests.cs    # Comprehensive test suite
```

## How to Run

### Prerequisites
- .NET 8.0 SDK or later

### Running the Application

1. **Build the solution**:
   ```bash
   dotnet build
   ```

2. **Run the application**:
   ```bash
   dotnet run --project TaskTracker.App
   ```

3. **Run unit tests**:
   ```bash
   dotnet test
   ```

## Usage

Upon starting the application, you'll see a menu with the following options:

1. **Add New Task**: Create a new task with title, description, due date, priority, and assignee
2. **View All Tasks**: Display all tasks in the system
3. **Update Task**: Modify an existing task's properties
4. **Delete Task**: Remove a task from the system
5. **Search Tasks**: Find tasks by title or assignee
6. **Sort Tasks**: Sort by priority (custom Bubble Sort) or due date (built-in)
7. **View Overdue Tasks**: Show tasks past their due date
8. **View Tasks by Status**: Filter tasks by To Do, In Progress, or Done
9. **View Task Details**: See detailed information about a specific task
10. **Generate Report**: View summary statistics
11. **Exit**: Close the application

## Algorithms Implemented

### Search Algorithms
- **Linear Search**: Implemented in `SearchByTitle()` and `SearchByAssignee()` methods
  - Time Complexity: O(n)
  - Searches through tasks sequentially for matches

### Sorting Algorithms
- **Bubble Sort**: Implemented in `SortByPriority()` 
  - Time Complexity: O(n²)
  - Sorts tasks by priority (High → Medium → Low)
- **Built-in Sort**: Used in `SortByDueDate()` for comparison
  - Time Complexity: O(n log n)
  - Demonstrates understanding of algorithm efficiency

## Data Persistence

- **Tasks**: Saved to `tasks.json` in the application directory
- **Logs**: Written to `application.txt` with timestamps

## Exception Handling

The application includes comprehensive error handling:
- File I/O errors (missing files, malformed JSON)
- Invalid user input validation
- Safe type conversions
- Graceful degradation when errors occur

## Object-Oriented Design

### Key OOP Principles Applied:
- **Encapsulation**: Models encapsulate their data with properties
- **Abstraction**: `IFileService` interface abstracts file operations
- **Modularity**: Logic separated into appropriate classes and namespaces
- **Single Responsibility**: Each class has a clear, focused purpose

## Testing

The project includes comprehensive unit tests covering:
- Task CRUD operations
- Search functionality
- Sorting algorithms
- Update operations
- Edge cases (overdue tasks, filtering)

**Test Results**: 8/8 tests passing ✅

## Design Decisions

1. **Minimal Program.cs**: Kept the entry point clean by moving all logic into dedicated classes
2. **User-Friendly UI**: Clear menu system with input validation
3. **Data Integrity**: All operations save immediately to ensure no data loss
4. **Comprehensive Logging**: Every significant action is logged for auditing

