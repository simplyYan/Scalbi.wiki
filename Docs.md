![Scalbi by Wesley Yan Soares Brehmer](https://raw.githubusercontent.com/simplyYan/Scalbi/main/scalbi.logo.header.png)
------
## Starting with Scalbi
First of all, you need to have HTML files.
If you do, you'll need to get the name of each one, as you'll need to pass this on to Scalbi's settings. Scalbi is compatible with any and all Go frameworks, and your application won't change much in different frameworks, but in this example we're going to use Fiber. Here's how to get started:
```golang
    app := fiber.New() //New instance

    // New route
    app.Get("/", func(c *fiber.Ctx) error {
        //Render settings (your HTML files)
        data := map[string]string{
            "home": "index.html", //Example html file, put yours here
            "log":  "login.html", //Example html file, put yours here
            "dash": "board.html", //Example html file, put yours here
        }
	s := scalbi.newScal()
        return s.Server(c, data)
    })

    // Init server
    app.Listen(":3030")
```
Now it's ready. You can now access the files/directories using the names you passed in. For example, in the example above, we created a directory called "home" which carries "index.html", so we could use our localhost, which in this case is "http://localhost:3030" and access this "index.html" with "http://localhost:3030/#home".

## Sending requests
By adding Scalbi's JavaScript API to your HTML, you can create requests more easily, securely and quickly. Here's an example:
```javascript
// Create a Scalbi instance with the defined server URL
const sca = new Scalbi('http://localhost:8080/api/endpoint');

// Configure targets based on hashes
sca.set({
  home: 'index.html',
  log: 'login.html',
  dash: 'board.html',
});

// Send data to the server using the "send" function (if the server URL is set)
if (sca.send) {
  const dados = {
    campo: 'Valor de exemplo', // Your details here
  };
  sca.send('POST', dados);
}

```
## Reading values from forms/requests
Here's a well-explained example of getting data from requests or forms (POST):

```golang
    scal := NewScalbi()

    app := fiber.New()

    app.Post("/", func(c *fiber.Ctx) error {
        name := c.FormValue("name")
        pwd := c.FormValue("pwd")

        // Render values using Scalbi
        nome := scal.Render("nome", name)
        password := scal.Render("senha", pwd)

        // Defines the values in the context to be used in the HTML template
        c.Locals("Nome", nome)
        c.Locals("Senha", password)

        // Render the HTML model
        return c.Render("template.html", fiber.Map{})
    })

    // Route to render the HTML model
    app.Get("/view", func(c *fiber.Ctx) error {
        return c.Render("template.html", fiber.Map{})
    })

    app.Static("/", "./public") // Pasta "public" contém o arquivo template.html

    // Starts the server on port 3030
    app.Listen(":3030")
```

## Obtaining URL/Server information
To obtain information such as Connection Time to a URL, Network Ping, and Network Availability, you first need to create an instance of the Scaltrack type using the New() function. After that, you can use the methods associated with the Scaltrack fields.

Here are some examples:
```golang
package main

import (
	"fmt"
)

func main() {
	// Create a new instance of Scaltrack
	s := Scaltrack.New()

	// Uses the Time method of the URL field to measure the response time of a URL
	duration := s.url.Time("http://example.com")
	fmt.Printf("Response time: %v\n", duration)

	// Uses the Ping method of the Net field to check internet connectivity
	pingStatus := s.net.Ping()
	fmt.Printf("Ping Status: %s\n", pingStatus)

	// Uses the Status method of the URL field to check the status of a URL
	urlStatus := s.url.Status("http://example.com")
	fmt.Printf("URL Status: %s\n", urlStatus)
}
```