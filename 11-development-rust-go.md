# 11 — Rust & Go Development

> **Level:** Intermediate | **Termux**

## Rust Installation

```bash
# Rust install
pkg install rust

# Version ကြည့်ရန်
rustc --version
cargo --version

# rustup (alternative)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Rust Basics

### Hello World
```rust
// main.rs
fn main() {
    println!("Hello from Termux!");
}
```

### Compile & Run
```bash
rustc main.rs              # Compile
./main                     # Run

# With Cargo
cargo new hello_world
cd hello_world
cargo run
```

## Cargo (Rust Package Manager)

### Basic Commands
```bash
cargo new project_name     # New project
cargo build                # Build
cargo run                  # Build & run
cargo test                 # Run tests
cargo check                # Check without building
cargo clean                # Clean build
cargo update               # Update dependencies
cargo doc --open           # Generate docs
```

### Cargo.toml
```toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
reqwest = { version = "0.11", features = ["json"] }

[dev-dependencies]
criterion = "0.4"
```

### Adding Dependencies
```bash
cargo add serde             # Add dependency
cargo add tokio --features full  # With features
cargo add --dev criterion   # Dev dependency
```

## Common Rust Crates

### Web Development
```bash
# Web frameworks
cargo add actix-web         # Actix Web
cargo add axum              # Axum
cargo add rocket            # Rocket

# HTTP client
cargo add reqwest           # HTTP client

# Serialization
cargo add serde --features derive
cargo add serde_json
```

### CLI Tools
```bash
cargo add clap --features derive    # CLI parser
cargo add colored                   # Terminal colors
cargo add indicatif                 # Progress bars
cargo add dialoguer                 # Interactive prompts
```

### Async Runtime
```bash
cargo add tokio --features full     # Async runtime
cargo add async-std                 # Alternative
```

## Rust Project Structure

```
my_project/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs
│   ├── lib.rs
│   └── modules/
│       ├── mod.rs
│       └── helper.rs
├── tests/
│   └── integration_test.rs
└── examples/
    └── example.rs
```

## Rust Features

### Structs & Enums
```rust
struct User {
    name: String,
    age: u32,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### Pattern Matching
```rust
match value {
    1 => println!("one"),
    2..=5 => println!("two to five"),
    _ => println!("other"),
}
```

### Error Handling
```rust
fn read_file() -> Result<String, std::io::Error> {
    std::fs::read_to_string("file.txt")
}
```

### Ownership & Borrowing
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = &s1;           // Borrow
    println!("{}", s2);
    // s1 is still valid
}
```

---

## Go Installation

```bash
# Go install
pkg install golang

# Version ကြည့်ရန်
go version

# GOPATH setup
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```

## Go Basics

### Hello World
```go
// main.go
package main

import "fmt"

func main() {
    fmt.Println("Hello from Termux!")
}
```

### Run & Build
```bash
go run main.go              # Run directly
go build -o app main.go     # Build binary
./app                       # Run binary
```

## Go Modules

### Module Management
```bash
go mod init myproject       # Initialize module
go mod tidy                 # Clean up dependencies
go mod download             # Download dependencies
go mod graph                # Dependency graph
```

### go.mod
```
module myproject

go 1.21

require (
    github.com/gin-gonic/gin v1.9.1
    github.com/go-sql-driver/mysql v1.7.1
)
```

### Adding Dependencies
```bash
go get github.com/gin-gonic/gin    # Add dependency
go get -u ./...                     # Update all
```

## Common Go Packages

### Web Frameworks
```bash
go get github.com/gin-gonic/gin     # Gin
go get github.com/labstack/echo     # Echo
go get github.com/gofiber/fiber     # Fiber
```

### CLI
```bash
go get github.com/spf13/cobra       # CLI framework
go get github.com/spf13/viper       # Configuration
```

### Database
```bash
go get gorm.io/gorm                 # ORM
go get github.com/go-sql-driver/mysql
go get github.com/lib/pq            # PostgreSQL
```

### Utilities
```bash
go get github.com/sirupsen/logrus   # Logging
go get github.com/stretchr/testify  # Testing
```

## Go Project Structure

```
myproject/
├── go.mod
├── go.sum
├── main.go
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── handler/
│   ├── model/
│   └── service/
├── pkg/
│   └── utils/
└── api/
    └── openapi.yaml
```

## Go Features

### Goroutines
```go
func main() {
    go func() {
        fmt.Println("Running in goroutine")
    }()
    time.Sleep(time.Second)
}
```

### Channels
```go
func main() {
    ch := make(chan string)
    go func() {
        ch <- "Hello"
    }()
    msg := <-ch
    fmt.Println(msg)
}
```

### Interfaces
```go
type Writer interface {
    Write([]byte) (int, error)
}
```

### Error Handling
```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

## Cross-Compilation

### Go
```bash
# ARM64 (Android)
GOARCH=arm64 GOOS=android go build -o app

# Linux
GOARCH=amd64 GOOS=linux go build -o app
```

### Rust
```bash
# Install target
rustup target add aarch64-linux-android

# Build
cargo build --target aarch64-linux-android
```

## Comparison

| Feature | Rust | Go |
|---------|------|-----|
| Speed | Very fast | Fast |
| Memory safety | Ownership | GC |
| Concurrency | async/await | Goroutines |
| Learning curve | Steep | Gentle |
| Build speed | Slow | Fast |
| Use case | Systems, CLI | Web, services |

## Tips

1. **Rust** — `cargo clippy` ဖြင့် lint, `cargo fmt` ဖြင့် format
2. **Go** — `go fmt` ဖြင့် format, `go vet` ဖြင့် lint
3. **Both** — Cross-compilation support ကောင်းပါတယ်
4. **Termux** — ARM builds အတွက် target specify ပါ

## Next
→ [12 — Remote Access](12-remote-access.md)
