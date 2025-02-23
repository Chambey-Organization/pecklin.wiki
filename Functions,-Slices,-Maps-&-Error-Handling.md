
Time to level up your Go skills! Let's explore these essential concepts with practical examples.

---

## 🧩 Part 1: Functions (Your Code Superpowers!)

### Basic Function Structure
```go
// Simple function
func greet(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

// Function with return value
func add(a int, b int) int {
    return a + b
}

// Multiple return values (Go's special sauce!)
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### Cool Function Features
```go
// Named return values
func calculate(x, y int) (sum int, product int) {
    sum = x + y     // No need to declare
    product = x * y
    return          // "Naked" return
}

// Variadic functions (accept any number of args)
func average(nums ...float64) float64 {
    total := 0.0
    for _, num := range nums {
        total += num
    }
    return total / float64(len(nums))
}

// First-class functions (assign to variables)
func main() {
    shout := func(s string) {
        fmt.Println(strings.ToUpper(s))
    }
    shout("i'm functional!")
}
```

---

## 🍕 Part 2: Slices (Dynamic Arrays)

### Slice Basics
```go
// Create a slice
fruits := []string{"🍎", "🍌", "🥭"}
fmt.Println(len(fruits)) // 3

// Append elements
fruits = append(fruits, "🍍")

// Slice operations
firstTwo := fruits[:2]  // ["🍎", "🍌"]
lastThree := fruits[1:] // ["🍌", "🥭", "🍍"]
```

### Common Slice Patterns
```go
// Create with make
numbers := make([]int, 3) // [0, 0, 0]

// Iterate with range
for index, fruit := range fruits {
    fmt.Printf("%d: %s\n", index, fruit)
}

// Copy slices (careful with references!)
original := []int{1, 2, 3}
copy := make([]int, len(original))
copy(copy, original)
```

---

## 🗺️ Part 3: Maps (Key-Value Stores)

### Map Magic
```go
// Create map
user := map[string]interface{}{
    "name": "Alice",
    "age":  30,
    "tags": []string{"admin", "developer"},
}

// Access values
fmt.Println(user["name"]) // Alice

// Check existence
if age, exists := user["age"]; exists {
    fmt.Println("Age:", age)
}

// Delete key
delete(user, "tags")
```

### Map Iteration
```go
colors := map[string]string{
    "red":   "#FF0000",
    "green": "#00FF00",
    "blue":  "#0000FF",
}

for key, value := range colors {
    fmt.Printf("%s: %s\n", key, value)
}
```

---

## 🚨 Part 4: Error Handling (Go Style)

### The Error Dance
```go
func readFile(filename string) (string, error) {
    data, err := os.ReadFile(filename)
    if err != nil {
        return "", fmt.Errorf("failed to read file: %w", err)
    }
    return string(data), nil
}

// Usage
content, err := readFile("todo.txt")
if err != nil {
    log.Fatal(err)  // Handle error properly
}
fmt.Println(content)
```

### Custom Errors
```go
type TemperatureError struct {
    Temp  float64
    Msg   string
}

func (e *TemperatureError) Error() string {
    return fmt.Sprintf("%s: %.1f°C", e.Msg, e.Temp)
}

func checkTemp(temp float64) error {
    if temp > 40 {
        return &TemperatureError{Temp: temp, Msg: "Dangerously hot"}
    }
    return nil
}
```

---

## 💡 Pro Tips & Gotchas

1. **Slice Capacity**: Underlying array might be bigger than length
2. **Map Zero Values**: Accessing non-existent keys returns zero value
3. **Error Wrapping**: Use `fmt.Errorf("... %w ...", err)` to preserve error context
4. **Defer**: Use `defer` for cleanup actions (closes files automatically!)
5. **Panic/Recover**: Only for truly exceptional errors (like Rust's panic!)

---

## 🏋️♀️ Practice Projects

1. **Contact Book**: Use maps to store contacts (name → phone number)
2. **Temperature Monitor**: Create slice of readings and calculate stats
3. **File Processor**: Read multiple files and handle errors gracefully
4. **Quiz Game**: Use functions to create a CLI trivia game

---

## 🌱 What's Next?

Ready for advanced topics?
- **Interfaces**: Go's version of polymorphism
- **Goroutines**: Concurrency made easy!
- **Channels**: Communicate between goroutines
- **Structs**: Create custom data types
- **Package Management**: Share your code with others

You're becoming a Go pro! 🎉 Remember, the best way to learn is to build. Start a small project and watch your skills grow. Happy coding! 💻✨