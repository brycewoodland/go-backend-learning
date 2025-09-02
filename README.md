# Starting a Server
```go
http.HandleFunc("/hello", hello)   // Map route to handler
http.ListenAndServe(":8080", nil) // Start server at 8080
```
- ```ListenAndServe``` starts the server
- ```HandleFunc``` maps the URL paths to handler functions

# Handler Functions
```go
func hello(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodGet {
        http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
        return
    }

    name := r.URL.Query().Get("name")   // Query parameter
    if name == "" {
        name = "stranger"
    }

    resp := map[string]string{"message": fmt.Sprintf("Hello %s", name)}
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}
```
- ```w http.ResponseWriter``` -> interface to write response
- ```r *http.Request``` -> pointer to request struct
- Query params ```r.URL.Query().Get("name")```
- Sending JSON: ```json.NewEncoder(w).Encode(resp)```

# Key Go Concepts in REST APIs
| Concept             | Explanation                                                                                           |
|--------------------|-------------------------------------------------------------------------------------------------------|
| Pointer vs Value    | *http.Request is a pointer (large struct, avoid copying), http.ResponseWriter is an interface (already behaves like a reference). |
| Map                 | map[string]string is used to hold key-value pairs for JSON responses. Example: {"message": "Hello Bryce"} |
| Short variable in if| if name := r.URL.Query().Get("name"); name != "" { ... } declares a variable scoped to the if block and checks a condition. |
| Query parameters    | Small optional info in the URL (/hello?name=Bryce). Alternatives: path params or JSON body.          |
| JSON responses      | Standard way to send structured data: {"message": "Hello Bryce"}                                      |

# Advantages of Go for REST APIs
- **Explicit and simple** — everything is visible, no hidden magic.
- **Statically typed** — catches type errors at compile time.
- **Single binary** — easy deployment.
- **Fast and concurrent** — handles multiple requests efficiently.
- **Clean project structure** — MVC is easy to implement with packages.
