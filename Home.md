# Install

`go get https://github.com/justsoftwares/justui`

See [gioui installation guide](https://gioui.org/doc/install)

### Problem with `go-text/typesetting`

Now with the latest version of gioui (v0.4.1) I have error with latest version of `github.com/go-text/typesetting` (v0.0.0-20231214135816-4b4ad9cda3a4)

If you have errors like me, in go.mod replace:

`github.com/go-text/typesetting {any version}` on `github.com/go-text/typesetting v0.0.0-20230803102845-24e03d8b5372`

And `go mod tidy`

# Hello, World

## Creating a new package

`go mod init myui`

If you are unfamiliar with Go, then more help can be found at [go.dev/learn](https://go.dev/learn/).

First step in creating a Go program requires setting up the module.

We’ll use `myui` as our module name, however, it’s recommended to use a repository name when you want to upload it. The module name can be later changed.

## Creating the program

Let`s create main.go with the following code in main():

### Imports

```go
package main

import (
	"gioui.org/app"
	"gioui.org/layout"
	"gioui.org/unit"
	"gioui.org/widget/material"
	"github.com/justsoftwares/justui"
)
```


### Create window and theme

```go
	w := app.NewWindow(
		app.Title("MyUI"),
		app.Size(unit.Dp(400), unit.Dp(400)),
		app.MinSize(unit.Dp(400), unit.Dp(400)),
	)
	t := material.NewTheme()
```

Window and theme is from gioui (see: [window](https://gioui.org/doc/architecture/window), [theme](https://gioui.org/doc/architecture/theme)). I`m going to write documentation about parameters for it.

### Create justui object

```go 
	u := justui.NewUI(w, t, func(gtx layout.Context) {
		layout.Flex{Axis: layout.Vertical}.Layout(gtx,
			layout.Rigid(material.H1(t, "Hello, World!").Layout),
		)
	})
```

NewUI takes the following arguments:

`window *app.Window, theme *material.Theme, layoutFunc func(gtx layout.Context)`

`window` and `theme` from previous step. layoutFunc executing in gioui loop after `case system.FrameEvent`.

### Run

```go
	u.Run(true)
```

Run takes the following arguments:

`isMain bool`

If `isMain`, then the entire program shuts down when the window is destroyed, else the window simply closes.

Let’s then update all the dependencies with:

`go mod tidy`

Once that succeeds, the program should start up with:

`go run .`

## Full code

```go
package main

import (
	"gioui.org/app"
	"gioui.org/layout"
	"gioui.org/unit"
	"gioui.org/widget/material"
	"github.com/justsoftwares/justui"
)

func main() {
	w := app.NewWindow(
		app.Title("MyUI"),
		app.Size(unit.Dp(400), unit.Dp(400)),
		app.MinSize(unit.Dp(400), unit.Dp(400)),
	)
	t := material.NewTheme()
	u := justui.NewUI(w, t, func(gtx layout.Context) {
		layout.Flex{Axis: layout.Vertical}.Layout(gtx,
			layout.Rigid(material.H1(t, "Hello, World!").Layout),
		)
	})
	u.Run(true)
}
```

## What could it look like on gioui

```go
package main

import (
	"image/color"
	"log"
	"os"

	"gioui.org/app"
	"gioui.org/io/system"
	"gioui.org/layout"
	"gioui.org/op"
	"gioui.org/text"
	"gioui.org/widget/material"
)

func main() {
	go func() {
		w := app.NewWindow()
		err := run(w)
		if err != nil {
			log.Fatal(err)
		}
		os.Exit(0)
	}()
	app.Main()
}

func run(w *app.Window) error {
	th := material.NewTheme()
	var ops op.Ops
	for {
		e := <-w.Events()
		switch e := e.(type) {
		case system.DestroyEvent:
			return e.Err
		case system.FrameEvent:
			gtx := layout.NewContext(&ops, e)

			title := material.H1(th, "Hello, World!")
			title.Layout(gtx)

			e.Frame(gtx.Ops)
		}
	}
}
```

## Build

Use default `go build` command.
