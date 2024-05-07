# Create a http_server directory/folder in vscode.

## Type go mod init hellogohttp/m/v2 cmd inside the directory. Use cd and navigate to http_server directory.
Now create a main.go file inside the same directory.

## Include the following code for starting the server and logging in.

### package main
import (
	`"fmt"`
	`"log"`
	`"net/http"`
)


func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Viknesh SR")
	})

	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212CB158")
	})

	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSBS")
	})

	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Color")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

## Run the following code by go run main.go

This following code gets down a http package and creates a server by starting down a local host on a port no:8080 in a local browser.

Now run the following http link in a local browser by adding end point like http://localhost:8080/name and click enter.

![image](https://github.com/Kuralamudhan74/7376212CB125-GoLang-1Credit/assets/126690978/657636cc-b12f-46ca-9887-c209eb0a8ed0)
