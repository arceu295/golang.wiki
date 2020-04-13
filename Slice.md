# Slice

Insert element to a slice:
```go
   a := []string{"a", "b", "c"}
   a = append(a[:1], append([]string{"d"}, a[1:]...)...)
```