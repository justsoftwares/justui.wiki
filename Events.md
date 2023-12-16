# How it work

`FrameEventHandlers` executing in gioui loop after `case system.FrameEvent` before `u.Layout(gtx)`.

Each event is handled like this:
```go
	for _, eh := range u.FrameEventHandlers {
		if eh.Event(gtx) {
			eh.Handler(gtx, e)
		}
	}
```

# EventHandler

```go
type Handler func(gtx layout.Context, e event.Event)

type EventHandler struct {
	Event   func(gtx layout.Context) bool
	Handler Handler
}
```

# How to add and remove

You can add new handlers to your UI using the following method: 

`AddFrameEventHandlers(handler ...EventHandler)`

and remove: `RemoveFrameEventHandlers(handler ...EventHandler)`

# Example

Let`s take our _Hello, World!_ app:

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

After `t := material.NewTheme()` write the following code:
```go
	clickMeBtn := &widget.Clickable{}
```

Here we create a widget, the events of which we will handle. 

After `layout.Rigid(material.H1(t, "Hello, World!").Layout)` write the following code:

```go
			layout.Rigid(material.Button(t, clickMeBtn, "Click me!")),
```

Here we add a button to the layer.

So far it's all from gioui. Next, let's see how to add an event:

