JustUI provides additional widgets for specific tasks.

For now we don`t have a big count, but we will be adding new ones.

# Base app

```go
package main

import (
	"gioui.org/app"
	"gioui.org/layout"
	"gioui.org/unit"
	"gioui.org/widget"
	"gioui.org/widget/material"
	"github.com/justsoftwares/justui"
	"github.com/justsoftwares/justui/widgets/form"
)

func main() {
	w := app.NewWindow(
		app.Title("MyUI"),
		app.Size(unit.Dp(400), unit.Dp(400)),
		app.MinSize(unit.Dp(400), unit.Dp(400)),
	)
	t := material.NewTheme()
	// variables
	u := justui.NewUI(w, t, func(gtx layout.Context) {
		layout.Flex{Axis: layout.Vertical}.Layout(gtx,
			// layout
		)
	})
	// events
	u.Run(true)
}
```

# Explorer

## Variables

```go
var exp *explorer.Explorer
	exp = explorer.NewExplorer(t, func(_ layout.Context, _ event.Event) {
		log.Println(exp.Files)
	})
	showExpBtn := &widget.Clickable{}
```

## Layout

```go
			layout.Rigid(material.Button(t, showExpBtn, "Select Files").Layout),
```

## Events

```go
	u.AddFrameEventHandlers(justui.EventHandler{
		Event: showExpBtn.Clicked,
		Handler: func(gtx layout.Context, e event.Event) {
			exp.Run()
		},
	})
```

# Form

## Variables

```go
	nameEditor := &widget.Editor{}
	surnameEditor := &widget.Editor{}
	submitClickable := &widget.Clickable{}
	f := form.NewForm(t, "Registration", material.Button(t, submitClickable, "Submit").Layout)
	f.AddField("Name", material.Editor(t, nameEditor, "John").Layout)
	f.AddField("Surname", material.Editor(t, surnameEditor, "Smith").Layout)
```
NewForm arguments:

`theme *material.Theme, title string, submitButton layout.Widget, fields ...*Field`



## Layout

```go
			layout.Rigid(f.Layout),
```

## Events

```go
	u.AddFrameEventHandlers(justui.EventHandler{
		Event: submitClickable.Clicked,
		Handler: func(gtx layout.Context, e event.Event) {
			log.Println("Name:", nameEditor.Text(), "Surname:", surnameEditor.Text())
		},
	})
```