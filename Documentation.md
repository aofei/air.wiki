# Catalog

* [Quick Start](#quick-start)

## Quick Start

### 1. Installation

```bash
$ go get github.com/sheng/air
```

### 2. Create file `hello.go`

```go
package main

import "github.com/sheng/air"

func main() {
	a := air.New()
	a.GET("/", func(req *air.Request, res *air.Response) error {
		return res.String("Hello, 世界")
	})
	a.Serve()
}
```

### 3. Run

```bash
$ go run hello.go
```

### 4. Browse results

Visit `http://localhost:2333`.

### 5. Learn more

Can go to this step, you have been mastered the basic use of this framework, at least you have been able to use it to develop a normal operation of the Web application. Then, by reading the documentation we prepared for you, we believe you can learn more about Air's simplicity and strength.