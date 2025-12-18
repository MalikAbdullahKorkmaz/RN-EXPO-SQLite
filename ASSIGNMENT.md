# Mobile Device Programming Assignment

## Assignment: Implement modification to the sample project

**Name:** Abdullah Malik Korkmaz  
**NIM/CLASS:** 20230040342/TI23T

---

## Modifications Implemented

### 1. Added "finished_at" Column
- Added a new `finished_at` column to the SQLite database table
- The column stores the timestamp when a todo item is marked as done
- When a todo is marked as done, the `finished_at` timestamp is automatically set to the current time
- When a todo is marked as undone, the `finished_at` timestamp is cleared (set to NULL)

### 2. Added Status Filter Functionality
- Implemented filtering by status (All, Done, Undone)
- Added three filter buttons in the UI to switch between different views
- Active filter button is highlighted with a blue color
- Filtered results are displayed in the todo list

---

## Database Schema Changes

### Before Modification
```sql
CREATE TABLE IF NOT EXISTS todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  text TEXT NOT NULL,
  done INTEGER NOT NULL DEFAULT 0,
  created_at DATETIME DEFAULT (datetime('now'))
);
```

### After Modification
```sql
CREATE TABLE IF NOT EXISTS todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  text TEXT NOT NULL,
  done INTEGER NOT NULL DEFAULT 0,
  created_at DATETIME DEFAULT (datetime('now')),
  finished_at DATETIME
);
```

---

## API Changes

### New Function Added
```typescript
/** Get todos by status */
export async function getTodosByStatus(status: 'all' | 'done' | 'undone'): Promise<Todo[]> {
  const db = await getDB();
  
  let query = "SELECT * FROM todos";
  
  if (status === 'done') {
    query += " WHERE done = 1";
  } else if (status === 'undone') {
    query += " WHERE done = 0";
  }
  
  query += " ORDER BY id DESC;";
  
  const rows = await db.getAllAsync<Todo>(query);
  return rows;
}
```

### Updated Function
```typescript
/** Update todo */
export async function updateTodo(
  id: number,
  fields: { text?: string; done?: number }
): Promise<void> {
  const db = await getDB();

  const sets: string[] = [];
  const params: any[] = [];

  if (fields.text !== undefined) {
    sets.push("text = ?");
    params.push(fields.text);
  }

  if (fields.done !== undefined) {
    sets.push("done = ?");
    params.push(fields.done);
    
    // Set finished_at timestamp when marking as done
    if (fields.done === 1) {
      sets.push("finished_at = datetime('now')");
    } else {
      sets.push("finished_at = NULL");
    }
  }

  if (sets.length === 0) return;

  params.push(id);

  await db.runAsync(
    `UPDATE todos SET ${sets.join(", ")} WHERE id = ?;`,
    params
  );
}
```

---

## UI Changes

### Filter Buttons
- Added three filter buttons: "All", "Done", "Undone"
- Buttons are displayed below the title and above the input field
- Active filter button is highlighted with blue color
- Clicking a button updates the todo list to show only items matching that status

### Todo Item Display
- Todo items are displayed with their text
- Completed items show strikethrough text
- The finished_at timestamp is stored in the database (can be displayed if needed)

---

## How to Use

1. **Add a Todo**: Type text in the input field and press "Tambah" (Add)
2. **Toggle Status**: Click on a todo item to mark it as done/undone
3. **Edit Todo**: Click "Edit" button to modify the todo text
4. **Delete Todo**: Click "Del" button to remove the todo
5. **Filter Todos**: Use the filter buttons to view all, done, or undone todos

---

## Files Modified

1. `app/services/todoService.ts`
   - Added `finished_at` field to Todo type
   - Added `finished_at` column to database table creation
   - Updated `updateTodo` function to handle finished_at timestamp
   - Added `getTodosByStatus` function for filtering

2. `app/components/TodoList.tsx`
   - Added filter status state
   - Updated `reload` function to use filter status
   - Added filter buttons UI
   - Added filterRow style

---

## Technologies Used

- React Native (Expo)
- SQLite (expo-sqlite)
- TypeScript
- React Native Safe Area Context

---

## Installation

```bash
# Install dependencies
npm install

# Start the development server
npx expo start
```

---

## Project Repository

Original project: https://github.com/deni-stwn/RN-EXPO-SQLite  
Modified by: Abdullah Malik Korkmaz  
Date: December 18, 2025
