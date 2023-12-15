# Install

`go get https://github.com/justsoftwares/justui`

See [gioui installation guide](https://gioui.org/doc/install)

# Hello, World

## Creating a new package

`go mod init myui`

If you are unfamiliar with Go, then more help can be found at [go.dev/learn](https://go.dev/learn/).

First step in creating a Go program requires setting up the module.

We’ll use `myui` as our module name, however, it’s recommended to use a repository name when you want to upload it. The module name can be later changed.

## Creating the program

Let’s create main.go with the following code:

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

Let’s then update all the dependencies with:

`go mod tidy`

Once that succeeds, the program should start up with:

`go run .`
