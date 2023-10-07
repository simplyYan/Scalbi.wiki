![Scalbi by Wesley Yan Soares Brehmer](https://raw.githubusercontent.com/simplyYan/Scalbi/main/scalbi.logo.header.png)
------
## Starting with Scalbi
First of all, you need to have HTML files.
If you do, you'll need to get the name of each one, as you'll need to pass this on to Scalbi's settings. Scalbi is compatible with any and all Go frameworks, and your application won't change much in different frameworks, but in this example we're going to use `net/http`. Here's how to get started:
```golang
package main

import (
	"net/http"

	scalbi "github.com/simplyYan/Scalbi" // substitua pelo caminho correto do seu pacote
)

func main() {
	http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("static"))))

	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		data := map[string]string{
			"home": "static/test.html",
		}
		s := scalbi.NewScal()
		s.Server(w, data)
	})

	http.ListenAndServe(":8080", nil)
}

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
## Examples with other frameworks
Scalbi is compatible with any framework, that is, it is universal. Scalbi is built with just pure Go and its native libraries, without using external libraries, and this makes it even faster, in addition to being based only on one file. Scalbi works flawlessly with any Go framework, and most of the time, it is faster than the framework itself, so it is a solid option for working with any Go framework. See some examples with Gin, Echo, Fiber, Chi, Beego, Revel, Iris, Buffalo, Gorilla Mux, and Martini:
- **GIN:**
```golang
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	scalbi "github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	r := gin.Default()

	// Serve static files from the "static" directory
	r.Static("/static", "./static")

	// Route to render the HTML file
	r.GET("/", func(c *gin.Context) {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		c.HTML(http.StatusOK, "index.html", gin.H{
			"Content": s.Server(data),
		})
	})

	r.Run(":8080")
}

```
- **ECHO:**
```golang
package main

import (
	"net/http"

	"github.com/labstack/echo/v4"
	"github.com/labstack/echo/v4/middleware"
	scalbi "github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	e := echo.New()

	// Middleware to serve static files from the "static" directory
	e.Use(middleware.Static("/static"))

	// Route to render the HTML file
	e.GET("/", func(c echo.Context) error {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		return c.HTML(http.StatusOK, s.Server(data))
	})

	// Start the server on port 8080
	e.Start(":8080")
}

```
- **FIBER:**
```golang
package main

import (
	"github.com/gofiber/fiber/v2"
	"net/http"
	"github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	app := fiber.New()

	// Serve static files from the "static" directory
	app.Static("/static", "./static")

	// Route to render the HTML file
	app.Get("/", func(c *fiber.Ctx) error {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		return c.SendString(s.Server(data))
	})

	// Start the server on port 8080
	app.Listen(":8080")
}

```
- **CHI:**
```golang
package main

import (
	"net/http"

	"github.com/go-chi/chi"
	"github.com/go-chi/chi/middleware"
	scalbi "github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	r := chi.NewRouter()

	// Use middleware to serve static files from the "static" directory
	r.Use(middleware.Static("/static"))

	// Route to render the HTML file
	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		w.Header().Set("Content-Type", "text/html")
		w.Write([]byte(s.Server(data)))
	})

	http.ListenAndServe(":8080", r)
}

```
- **BEEGO:**
```golang
package main

import (
	"github.com/astaxie/beego"
	"net/http"
	"github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	beego.BConfig.WebConfig.StaticDir["/static"] = "static"

	beego.Router("/", &MainController{})

	beego.Run(":8080")
}

type MainController struct {
	beego.Controller
}

func (c *MainController) Get() {
	data := map[string]string{
		"home":  "static/test.html",
		"about": "static/about.html",
	}
	s := scalbi.NewScal()
	c.Ctx.Output.Header("Content-Type", "text/html")
	c.Ctx.Output.Body([]byte(s.Server(data)))
}

```
- **REVEL:**
```golang
package controllers

import (
	"github.com/revel/revel"
	"net/http"
	"github.com/simplyYan/Scalbi" // Certifique-se de importar o pacote "scalbi" corretamente
)

type App struct {
	*revel.Controller
}

func (c App) Index() revel.Result {
	data := map[string]string{
		"home":  "static/test.html",
		"about": "static/about.html",
	}
	s := scalbi.NewScal()
	return c.Render(s.Server(data))
}

```
- **IRIS:**
```golang
package main

import (
	"net/http"

	"github.com/kataras/iris/v12"
	"github.com/kataras/iris/v12/core/router"
	scalbi "github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	app := iris.New()

	// Serve static files from the "static" directory
	app.HandleDir("/static", "./static")

	// Route to render the HTML file
	app.Get("/", func(ctx iris.Context) {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		ctx.ContentType("text/html")
		ctx.WriteString(s.Server(data))
	})

	// Start the server on port 8080
	app.Run(iris.Addr(":8080"))
}

```
- **BUFFALO:**
```golang
package main

import (
	"log"

	"github.com/gobuffalo/buffalo"
	"github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	app := buffalo.New(buffalo.Options{
		Env:         "development", // Set the environment
		SessionName: "_myapp_session",
	})

	// Register a route to serve static files
	app.ServeFiles("/static", http.Dir("static"))

	// Route to render the HTML file
	app.GET("/", func(c buffalo.Context) error {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		return c.Render(200, r.HTML(s.Server(data)))
	})

	if err := app.Serve(); err != nil {
		log.Fatal(err)
	}
}
```
- **GORILLA MUX:**
```golang
package main

import (
	"net/http"

	"github.com/gorilla/mux"
	scalbi "github.com/simplyYan/Scalbi" // Make sure to import the "scalbi" package correctly
)

func main() {
	r := mux.NewRouter()

	// Route to serve static files
	r.PathPrefix("/static/").Handler(http.StripPrefix("/static/", http.FileServer(http.Dir("static"))))

	// Route to render the HTML file
	r.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		data := map[string]string{
			"home":  "static/test.html",
			"about": "static/about.html",
		}
		s := scalbi.NewScal()
		w.Header().Set("Content-Type", "text/html")
		w.Write([]byte(s.Server(data)))
	})

	http.Handle("/", r)

	// Start the server on port 8080
	http.ListenAndServe(":8080", nil)
}
```