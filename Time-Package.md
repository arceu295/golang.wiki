# Time package
```go
    import "time"

    timeChan := make(chan int)
    timer := time.AfterFunc(5*time.Second, func() {
	fmt.Println("5 seconds passed")
	timeChan <- 5
    })

    time.AfterFunc(3*time.Second, func() {
	fmt.Println("3 seconds passed")
	timer.Stop()
	timeChan <- 3
    })

    for {
	select {
	case rs := <-timeChan:
	    fmt.Println(rs, "Finish!")
	    return
	default:
	    fmt.Println("Wait!")
	    time.Sleep(1 * time.Second)
	}
    }
```
