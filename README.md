# Golang Project

This project demonstrates how to structure a simple Go application using packages. It includes a main program and a custom package called `mathutils` for mathematical operations.

## Project Structure

```
Golang-project/
│
├── main.go
├── mathutils/
│   └── mathutils.go
```

- **main.go**: The entry point of the application. It imports and uses functions from the `mathutils` package.
- **mathutils/mathutils.go**: Contains utility functions for mathematical operations (e.g., addition).

## How It Works

- The `main.go` file calls the `Add` function from the `mathutils` package to add two numbers and prints the result.
- The `mathutils` package is imported using its relative path.

### Example (`main.go`):

```go
package main
import (
    "fmt"
    "Golang-project/mathutils"
)

func main() {
    sum := mathutils.Add(3, 5)
    fmt.Println("Sum:", sum)
}
```

### Example (`mathutils/mathutils.go`):

```go
package mathutils

func Add(a, b int) int {
    return a + b
}
```

## How to Run

1. **Open a terminal** and navigate to the `Golang-project` directory:

   ```sh
   cd path/to/Golang-project
   ```

2. **Run the project** using:

   ```sh
   go run main.go
   ```

   You should see:

   ```
   Sum: 8
   ```

## How to Create a New Go Project

1. **Create a new folder** for your project:

   ```sh
   mkdir MyNewProject
   cd MyNewProject
   ```

2. **Initialize a Go module** (recommended):

   ```sh
   go mod init MyNewProject
   ```

3. **Create your main file** (`main.go`):

   ```go
   package main

   import "fmt"

   func main() {
       fmt.Println("Hello, Go Project!")
   }
   ```

4. **Add custom packages** by creating subfolders and files, then import them using the module path.

## Notes

- Make sure your package import paths match your folder structure.
- Use `go mod init <module-name>` for better dependency management.
- You can add more functions to `mathutils` or create new packages as needed.

---

Happy Coding!