
Now that you've tasted Go's magic ✨, let's explore its core building blocks. Don't worry – we'll keep it fun and practical!

---

## 🧱 Part 1: Variables & Constants

### Basic Declaration
```go
// Explicit type declaration
var name string = "Goofy Gopher"

// Type inference (Go guesses the type!)
var age = 3 

// Shorthand (inside functions only!)
isAwesome := true
```

### Zero Values
Variables get default values if not initialized:
```go
var count int     // 0
var price float64 // 0.0
var name string   // ""
var isReady bool  // false
```

### Constants
```go
const Pi = 3.14159
const Greeting = "Hola, mundo!"
```

---

## 🚦 Part 2: Control Statements

### If-Else (with optional initialization)
```go
temperature := 25

if temp := getTemperature(); temp > 30 {
    fmt.Println("🔥 Heat warning!")
} else if temp < 0 {
    fmt.Println("❄️ Cold alert!")
} else {
    fmt.Println("😎 Perfect weather!")
}
```

### Switch (Super Flexible!)
```go
day := "Tuesday"

switch day {
case "Monday":
    fmt.Println("Ugh, Monday...")
case "Friday":
    fmt.Println("TGIF! 🎉")
default:
    fmt.Println("Regular day")
}

// Expression-less switch (clean alternative to if-else chains)
switch {
case temperature > 30:
    fmt.Println("Beach day!")
case temperature < 10:
    fmt.Println("Netflix day!")
}
```

---

## 🔄 Part 3: Loops (Only `for` but Versatile!)

### Classic For Loop
```go
for i := 0; i < 5; i++ {
    fmt.Println("Count:", i) // 0,1,2,3,4
}
```

### While-like Loop
```go
count := 3
for count > 0 {
    fmt.Println(count) // 3,2,1
    count--
}
```

### Infinite Loop
```go
for {
    fmt.Println("Looping forever!")
    break // 😅 Always include an exit condition!
}
```

### Range Loop (For Collections)
```go
fruits := []string{"🍎", "🍌", "🥭"}

for index, fruit := range fruits {
    fmt.Printf("Index %d: %s\n", index, fruit)
}

// Just values
for _, fruit := range fruits {
    fmt.Println(fruit)
}
```

---

## 💡 Pro Tips & Gotchas

1. **Short Variable Scope**: `x := 5` only works inside functions
2. **Type Matters**: Go is strictly typed (`var a int = "hello"` ❌)
3. **Loop Variables**: Are reused in each iteration (watch closures!)
4. **Switch Breaks**: Not needed – Go automatically breaks cases

---

## 🏋️♀️ Practice Time!

Try these challenges:
1. Make a FizzBuzz program (print numbers 1-100, multiples of 3 = "Fizz", 5 = "Buzz", both = "FizzBuzz")
2. Create a temperature converter (Celsius ↔ Fahrenheit)
3. Build a simple number guessing game

---

## 🌱 Next Steps

Ready for more? Dive into:
- Functions (`func greet() { ... }`)
- Slices and Maps (Go's superpower data structures)
- Error handling (`err != nil` pattern)

You're doing amazing! Remember, every expert was once a beginner. Keep coding! 💻✨
