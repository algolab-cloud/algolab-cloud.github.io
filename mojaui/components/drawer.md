# Drawer

A sheet that slides in from an edge of the screen, can be dragged away, rests at the heights you choose, and keeps its content live while it is open.

```elixir
defmodule MyAppWeb.DrawerDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, target_count: 60)}

  def handle_event("step", %{"by" => by}, socket),
    do: {:noreply, update(socket, :target_count, &(&1 + String.to_integer(by)))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-demo">
        <.drawer_trigger for="drawer-demo" variant="outline">
          Set a target
        </.drawer_trigger>
        <.drawer_content for="drawer-demo">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-demo">Calls a day</.drawer_title>
              <.drawer_description for="drawer-demo">
                How many calls should the team answer?
              </.drawer_description>
            </.drawer_header>
            <div class="flex items-center justify-center gap-6 p-4">
              <.button
                variant="outline"
                size="icon"
                label="Fewer"
                disabled={@target_count <= 10}
                phx-click="step"
                phx-value-by="-10"
                phx-target={@myself}
              ><.icon name="minus" /></.button>
              <p class="w-24 text-center text-5xl font-semibold tabular-nums" role="status">
                {@target_count}
              </p>
              <.button
                variant="outline"
                size="icon"
                label="More"
                disabled={@target_count >= 200}
                phx-click="step"
                phx-value-by="10"
                phx-target={@myself}
              ><.icon name="plus" /></.button>
            </div>
            <.drawer_footer>
              <.drawer_close for="drawer-demo">
                <.button>Save target</.button>
              </.drawer_close>
              <.drawer_close for="drawer-demo" id="drawer-demo-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerDemo() Example { return &drawerDemo{targetCount: 60} }

type drawerDemo struct {
	targetCount int
}

func (d *drawerDemo) handle(e *Event) {
	if e.Name == "step" {
		d.targetCount += e.int("by")
	}
}

templ (d *drawerDemo) view() {
	<div id="example" class="p-6">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-demo"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-demo", Variant: "outline"}) {
				Set a target
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-demo"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-demo"}) {
							Calls a day
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-demo"}) {
							How many calls should the team answer?
						}
					}
					<div class="flex items-center justify-center gap-6 p-4">
						@ui.Button(ui.ButtonProps{
							Variant:  "outline",
							Size:     "icon",
							Label:    "Fewer",
							Disabled: d.targetCount <= 10,
							Attrs:    moja.Attrs(moja.OnClick(moja.Post("step")), templ.Attributes{"phx-value-by": "-10"}),
						}) {
							@ui.Icon(ui.IconProps{Name: "minus"})
						}
						<p class="w-24 text-center text-5xl font-semibold tabular-nums" role="status">
							{ strconv.Itoa(d.targetCount) }
						</p>
						@ui.Button(ui.ButtonProps{
							Variant:  "outline",
							Size:     "icon",
							Label:    "More",
							Disabled: d.targetCount >= 200,
							Attrs:    moja.Attrs(moja.OnClick(moja.Post("step")), templ.Attributes{"phx-value-by": "10"}),
						}) {
							@ui.Icon(ui.IconProps{Name: "plus"})
						}
					</div>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-demo"}) {
							@ui.Button(ui.ButtonProps{}) {
								Save target
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-demo", ID: "drawer-demo-close-2"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add drawer
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.drawer id="goal">
  <.drawer_trigger for="goal" variant="outline">Set a target</.drawer_trigger>
  <.drawer_content for="goal">
    <.drawer_header>
      <.drawer_title for="goal">Daily target</.drawer_title>
      <.drawer_description for="goal">How many calls a day?</.drawer_description>
    </.drawer_header>
  </.drawer_content>
</.drawer>
```

## Composition

```text
drawer
├─ drawer_trigger
└─ drawer_content
   ├─ drawer_header
   │  ├─ drawer_title
   │  └─ drawer_description
   └─ drawer_footer
      └─ drawer_close
```

## Resting heights

```heex
<.drawer id="places" snap_points={[0.4, 0.7, 1]} on_snap_change="height">
  <.drawer_trigger for="places">Show places</.drawer_trigger>
  <.drawer_content for="places" size="full" handle="button">…</.drawer_content>
</.drawer>
```

## Accessibility

Dragging is never the only way: Escape and a `drawer_close` close it too, and with `handle="button"` the resting height is changed by a press or the arrow keys.

## Drawer or dialog

A drawer suits a phone and a thumb. A dialog suits a wide screen. `desktop="dialog"` gives you both from one piece of markup, and keeps what was typed when the window changes its width.

## Examples

### Move goal

A sheet from the bottom that can be dragged down to close.

```elixir
defmodule MyAppWeb.DrawerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @step 10

  def mount(socket), do: {:ok, assign(socket, tick: 0, goal: 350)}

  def handle_event("less", _params, socket),
    do: {:noreply, assign(socket, :goal, max(200, socket.assigns.goal - @step))}

  def handle_event("more", _params, socket),
    do: {:noreply, assign(socket, :goal, min(400, socket.assigns.goal + @step))}

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.drawer id="drawer-basic">
        <.drawer_trigger for="drawer-basic" variant="outline">
          Open drawer
        </.drawer_trigger>
        <.drawer_content for="drawer-basic">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-basic">Move goal</.drawer_title>
              <.drawer_description for="drawer-basic">
                Set your daily activity goal.
              </.drawer_description>
            </.drawer_header>
            <div class="p-4 pb-0">
              <div class="flex items-center justify-center gap-2">
                <.button
                  id="drawer-basic-less"
                  variant="outline"
                  size="icon"
                  class="size-8 shrink-0 rounded-full"
                  label="Decrease"
                  disabled={@goal <= 200}
                  phx-click="less"
                  phx-target={@myself}
                >
                  <.icon name="minus" />
                </.button>
                <div class="flex-1 text-center">
                  <div id="drawer-basic-goal" class="text-7xl font-bold tracking-tighter">
                    {@goal}
                  </div>
                  <div class="text-[0.70rem] text-muted-foreground uppercase">
                    Calories a day
                  </div>
                </div>
                <.button
                  id="drawer-basic-more"
                  variant="outline"
                  size="icon"
                  class="size-8 shrink-0 rounded-full"
                  label="Increase"
                  disabled={@goal >= 400}
                  phx-click="more"
                  phx-target={@myself}
                >
                  <.icon name="plus" />
                </.button>
              </div>
            </div>
            <.drawer_footer>
              <.drawer_close for="drawer-basic" id="drawer-basic-submit">
                <.button class="w-full">Submit</.button>
              </.drawer_close>
              <.drawer_close for="drawer-basic">
                <.button variant="outline" class="w-full">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerBasic() Example { return &drawerBasic{goal: 350} }

type drawerBasic struct {
	goal int
}

func (d *drawerBasic) handle(e *Event) {
	switch e.Name {
	case "less":
		d.goal = max(200, d.goal-10)
	case "more":
		d.goal = min(400, d.goal+10)
	}
}

templ (d *drawerBasic) view() {
	<div id="example">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-basic"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-basic", Variant: "outline"}) {
				Open drawer
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-basic"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-basic"}) {
							Move goal
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-basic"}) {
							Set your daily activity goal.
						}
					}
					<div class="p-4 pb-0">
						<div class="flex items-center justify-center gap-2">
							@ui.Button(ui.ButtonProps{
								ID:       "drawer-basic-less",
								Variant:  "outline",
								Size:     "icon",
								Class:    "size-8 shrink-0 rounded-full",
								Label:    "Decrease",
								Disabled: d.goal <= 200,
								Attrs:    moja.OnClick(moja.Post("less")),
							}) {
								@ui.Icon(ui.IconProps{Name: "minus"})
							}
							<div class="flex-1 text-center">
								<div id="drawer-basic-goal" class="text-7xl font-bold tracking-tighter">
									{ strconv.Itoa(d.goal) }
								</div>
								<div class="text-[0.70rem] text-muted-foreground uppercase">
									Calories a day
								</div>
							</div>
							@ui.Button(ui.ButtonProps{
								ID:       "drawer-basic-more",
								Variant:  "outline",
								Size:     "icon",
								Class:    "size-8 shrink-0 rounded-full",
								Label:    "Increase",
								Disabled: d.goal >= 400,
								Attrs:    moja.OnClick(moja.Post("more")),
							}) {
								@ui.Icon(ui.IconProps{Name: "plus"})
							}
						</div>
					</div>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-basic", ID: "drawer-basic-submit"}) {
							@ui.Button(ui.ButtonProps{Class: "w-full"}) {
								Submit
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-basic"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

### A live form

A form in a drawer, saved on the server.

```elixir
defmodule MyAppWeb.DrawerForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       open: false,
       saved: nil,
       params: %{"name" => "", "email" => ""},
       errors: %{}
     )}
  end

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"profile" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"profile" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: params["name"], errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    name = String.trim(params["name"] || "")
    email = String.trim(params["email"] || "")

    %{}
    |> then(fn e ->
      if String.length(name) < 2,
        do: Map.put(e, "name", "Name must be at least 2 characters."),
        else: e
    end)
    |> then(fn e ->
      if email != "" and not String.contains?(email, "@"),
        do: Map.put(e, "email", "Enter a valid email address."),
        else: e
    end)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.drawer id="drawer-form" open={@open} on_open_change="open-change" target={@myself}>
        <.drawer_trigger for="drawer-form" variant="outline">
          Invite a member
        </.drawer_trigger>
        <.drawer_content for="drawer-form">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-form">
                Invite a member
              </.drawer_title>
              <.drawer_description for="drawer-form">
                The form is checked as you type.
              </.drawer_description>
            </.drawer_header>
            <form
              id="drawer-form-form"
              class="grid gap-4 px-4"
              phx-change="validate"
              phx-submit="save"
              phx-target={@myself}
            >
              <.field
                :let={c}
                id="drawer-form-name"
                name="profile[name]"
                value={@params["name"]}
                label="Name"
                errors={List.wrap(@errors["name"])}
              >
                <.input {c} autocomplete="off" />
              </.field>
              <.field
                :let={c}
                id="drawer-form-email"
                name="profile[email]"
                value={@params["email"]}
                label="Email"
                errors={List.wrap(@errors["email"])}
              >
                <.input {c} type="email" autocomplete="off" />
              </.field>
              <p id="drawer-form-tick" class="text-xs text-muted-foreground">
                {gettext("Server updates: %{count}", count: @tick)}
              </p>
            </form>
            <.drawer_footer>
              <.button type="submit" form="drawer-form-form">Send invite</.button>
              <.drawer_close for="drawer-form">
                <.button variant="outline" class="w-full">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
      <p id="drawer-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the drawer open.",
          else: "The server sees the drawer closed."}
      </p>
      <p :if={@saved} id="drawer-form-saved" class="text-sm">
        {gettext("Invited %{name}.", name: @saved)}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"net/url"
	"strings"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerForm() Example { return &drawerForm{} }

type drawerForm struct {
	open        bool
	name, email string
	saved       string
	form        url.Values
	count       int
}

func (d *drawerForm) tick(n int) { d.count = n }

func (d *drawerForm) handle(e *Event) {
	switch e.Name {
	case "open-change":
		d.open = e.get("open") == "true"
	case "validate":
		d.name, d.email, d.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
	case "save":
		d.name, d.email, d.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
		if len(d.errors(e.ctx, true)) == 0 {
			d.open, d.saved, d.form = false, d.name, nil
		}
	}
}

func (d *drawerForm) errors(ctx context.Context, force bool) map[string][]string {
	errs := map[string][]string{}
	name, email := strings.TrimSpace(d.name), strings.TrimSpace(d.email)
	if (force || moja.Used(d.form, "profile[name]")) && utf8.RuneCountInString(name) < 2 {
		errs["name"] = []string{"Name must be at least 2 characters."}
	}
	if (force || moja.Used(d.form, "profile[email]")) && email != "" && !strings.Contains(email, "@") {
		errs["email"] = []string{"Enter a valid email address."}
	}
	return errs
}

templ (d *drawerForm) view() {
	{{ errs := d.errors(ctx, false) }}
	{{ name := ui.FieldProps{ID: "drawer-form-name", Name: "profile[name]", Value: d.name, Label: "Name", Errors: errs["name"]} }}
	{{ email := ui.FieldProps{ID: "drawer-form-email", Name: "profile[email]", Value: d.email, Label: "Email", Errors: errs["email"]} }}
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-form", Open: d.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-form", Variant: "outline"}) {
				Invite a member
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-form"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-form"}) {
							Invite a member
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-form"}) {
							The form is checked as you type.
						}
					}
					<form
						id="drawer-form-form"
						class="grid gap-4 px-4"
						{ moja.On("change", moja.Post("validate"))... }
						{ moja.On("submit", moja.Post("save"))... }
					>
						@ui.Field(name) {
							@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
						}
						@ui.Field(email) {
							@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "off"}})
						}
						<p id="drawer-form-tick" class="text-xs text-muted-foreground">
							{ fmt.Sprintf("Server updates: %v", d.count) }
						</p>
					</form>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{Type: "submit", Attrs: templ.Attributes{"form": "drawer-form-form"}}) {
							Send invite
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-form"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
		<p id="drawer-form-state" class="text-sm text-muted-foreground">
			if d.open {
				The server sees the drawer open.
			} else {
				The server sees the drawer closed.
			}
		</p>
		if d.saved != "" {
			<p id="drawer-form-saved" class="text-sm">
				{ fmt.Sprintf("Invited %v.", d.saved) }
			</p>
		}
	</div>
}
```

### Sides

The same drawer from each edge. Drag it back towards its edge to close it.

```elixir
defmodule MyAppWeb.DrawerSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :sides, [
        {"top", "Top"},
        {"end", "End"},
        {"bottom", "Bottom"},
        {"start", "Start"}
      ])

    ~H"""
    <div id={@id} class="flex flex-wrap justify-center gap-2 p-6">
      <.drawer :for={{side, label} <- @sides} id={"drawer-side-#{side}"} side={side}>
        <.drawer_trigger for={"drawer-side-#{side}"} variant="outline">{label}</.drawer_trigger>
        <.drawer_content for={"drawer-side-#{side}"}>
          <.drawer_header>
            <.drawer_title for={"drawer-side-#{side}"}>
              Opening hours
            </.drawer_title>
            <.drawer_description for={"drawer-side-#{side}"}>
              When someone answers the phone.
            </.drawer_description>
          </.drawer_header>
          <dl class="grid gap-3 overflow-y-auto p-4 text-sm">
            <div :for={{days, hours} <- hours()} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{days}</dt>
              <dd class="tabular-nums">{hours}</dd>
            </div>
          </dl>
          <.drawer_footer>
            <.drawer_close for={"drawer-side-#{side}"}>
              <.button variant="outline" class="w-full">Close</.button>
            </.drawer_close>
          </.drawer_footer>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end

  defp hours do
    [
      {"Monday to Friday", "08:00–18:00"},
      {"Saturday", "09:00–14:00"},
      {"Sunday", "Closed"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ drawerSides() {
	{{
		sides := []struct{ side, label string }{
			{"top", "Top"},
			{"end", "End"},
			{"bottom", "Bottom"},
			{"start", "Start"},
		}
		hours := []struct{ days, hours string }{
			{"Monday to Friday", "08:00–18:00"},
			{"Saturday", "09:00–14:00"},
			{"Sunday", "Closed"},
		}
	}}
	<div id="example" class="flex flex-wrap justify-center gap-2 p-6">
		for _, s := range sides {
			@ui.Drawer(ui.DrawerProps{ID: "drawer-side-" + s.side, Side: s.side}) {
				@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-side-" + s.side, Variant: "outline"}) {
					{ s.label }
				}
				@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-side-" + s.side}) {
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-side-" + s.side}) {
							Opening hours
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-side-" + s.side}) {
							When someone answers the phone.
						}
					}
					<dl class="grid gap-3 overflow-y-auto p-4 text-sm">
						for _, h := range hours {
							<div class="flex justify-between gap-4">
								<dt class="text-muted-foreground">{ h.days }</dt>
								<dd class="tabular-nums">{ h.hours }</dd>
							</div>
						}
					</dl>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-side-" + s.side}) {
							@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
								Close
							}
						}
					}
				}
			}
		}
	</div>
}
```

### Resting heights

It rests at 40%, 70% or the full height. Drag it, or press the handle.

```elixir
defmodule MyAppWeb.DrawerSnapPoints do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, height: "0.4")}

  @impl true
  def handle_event("height", %{"value" => height}, socket),
    do: {:noreply, assign(socket, :height, height)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex flex-col items-center gap-3 p-6">
      <.drawer
        id="drawer-snap"
        snap_points={[0.4, 0.7, 1]}
        snap_point={@height}
        on_snap_change="height"
        target={@myself}
      >
        <.drawer_trigger for="drawer-snap" variant="outline">
          Show branches
        </.drawer_trigger>
        <.drawer_content for="drawer-snap" size="full" handle="button">
          <div class="mx-auto flex min-h-0 w-full max-w-sm flex-1 flex-col">
            <.drawer_header class="pt-0">
              <.drawer_title for="drawer-snap">Branches</.drawer_title>
              <.drawer_description for="drawer-snap">
                Pull up to see more of them.
              </.drawer_description>
            </.drawer_header>
            <ul
              id="drawer-snap-list"
              tabindex="0"
              aria-label="Branches"
              class="min-h-0 flex-1 overflow-y-auto px-4 pb-4 text-sm outline-none focus-visible:ring-[1.5px] focus-visible:ring-inset focus-visible:ring-ring"
            >
              <li
                :for={{name, calls} <- branches()}
                class="flex items-center justify-between border-b py-3 last:border-b-0"
              >
                <span class="font-medium">{name}</span>
                <span class="text-muted-foreground tabular-nums">
                  {gettext("%{count} calls", count: calls)}
                </span>
              </li>
            </ul>
          </div>
        </.drawer_content>
      </.drawer>
      <div class="flex items-center gap-3">
        <p id="drawer-snap-height" class="text-sm text-muted-foreground tabular-nums">
          {gettext("Opens at %{percent}% of the screen",
            percent: round(String.to_float(@height <> dot(@height)) * 100)
          )}
        </p>
      </div>
    </div>
    """
  end

  # "1" is a whole number, which `String.to_float/1` does not take.
  defp dot(height), do: if(String.contains?(height, "."), do: "", else: ".0")

  defp branches do
    Enum.zip(
      ~w(Arusha Bukoba Dodoma Iringa Kigoma Lindi Mbeya Morogoro Moshi Mtwara Musoma Mwanza Njombe
         Singida Songea Tabora Tanga),
      Stream.map(1..17, &(420 - &1 * 21))
    )
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"math"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerSnapPoints() Example { return &drawerSnapPoints{height: "0.4"} }

type drawerSnapPoints struct {
	count  int
	height string
}

func (d *drawerSnapPoints) tick(n int) { d.count = n }

func (d *drawerSnapPoints) handle(e *Event) {
	if e.Name == "height" {
		d.height = e.get("value")
	}
}

templ (d *drawerSnapPoints) view() {
	<div id="example" data-tick={ strconv.Itoa(d.count) } class="flex flex-col items-center gap-3 p-6">
		@ui.Drawer(ui.DrawerProps{
			ID:           "drawer-snap",
			SnapPoints:   []string{"0.4", "0.7", "1"},
			SnapPoint:    d.height,
			OnSnapChange: moja.Post("height"),
		}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-snap", Variant: "outline"}) {
				Show branches
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-snap", Size: "full", Handle: "button"}) {
				<div class="mx-auto flex min-h-0 w-full max-w-sm flex-1 flex-col">
					@ui.DrawerHeader(ui.PartProps{Class: "pt-0"}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-snap"}) {
							Branches
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-snap"}) {
							Pull up to see more of them.
						}
					}
					<ul
						id="drawer-snap-list"
						tabindex="0"
						aria-label="Branches"
						class="min-h-0 flex-1 overflow-y-auto px-4 pb-4 text-sm outline-none focus-visible:ring-[1.5px] focus-visible:ring-inset focus-visible:ring-ring"
					>
						for i, name := range drawerSnapBranches {
							<li class="flex items-center justify-between border-b py-3 last:border-b-0">
								<span class="font-medium">{ name }</span>
								<span class="text-muted-foreground tabular-nums">
									{ fmt.Sprintf("%v calls", 420-(i+1)*21) }
								</span>
							</li>
						}
					</ul>
				</div>
			}
		}
		<div class="flex items-center gap-3">
			<p id="drawer-snap-height" class="text-sm text-muted-foreground tabular-nums">
				{ fmt.Sprintf("Opens at %v%% of the screen", drawerSnapPercent(d.height)) }
			</p>
		</div>
	</div>
}

func drawerSnapPercent(height string) int {
	f, _ := strconv.ParseFloat(height, 64)
	return int(math.Round(f * 100))
}

var drawerSnapBranches = []string{
	"Arusha", "Bukoba", "Dodoma", "Iringa", "Kigoma", "Lindi", "Mbeya", "Morogoro",
	"Moshi", "Mtwara", "Musoma", "Mwanza", "Njombe", "Singida", "Songea", "Tabora", "Tanga",
}
```

### One inside another

The first drawer steps back while the second is open. Escape closes one at a time.

```elixir
defmodule MyAppWeb.DrawerNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, name: "Amani")}

  @impl true
  def handle_event("rename", %{"name" => name}, socket),
    do: {:noreply, assign(socket, :name, name)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.drawer id="drawer-outer">
        <.drawer_trigger for="drawer-outer" variant="outline">
          Account
        </.drawer_trigger>
        <.drawer_content for="drawer-outer">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-outer">Account</.drawer_title>
              <.drawer_description for="drawer-outer">
                How others see you.
              </.drawer_description>
            </.drawer_header>
            <dl class="grid gap-3 p-4 text-sm">
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Name</dt>
                <dd id="drawer-outer-name">{@name}</dd>
              </div>
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Email</dt>
                <dd>{"amani@example.com"}</dd>
              </div>
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Language</dt>
                <dd>{"Kiswahili"}</dd>
              </div>
            </dl>
            <.drawer_footer>
              <.drawer id="drawer-inner">
                <.drawer_trigger for="drawer-inner">
                  Change the name
                </.drawer_trigger>
                <.drawer_content for="drawer-inner">
                  <div class="mx-auto w-full max-w-sm">
                    <.drawer_header>
                      <.drawer_title for="drawer-inner">
                        Change the name
                      </.drawer_title>
                    </.drawer_header>
                    <form
                      id="drawer-inner-form"
                      phx-change="rename"
                      phx-submit="rename"
                      phx-target={@myself}
                      class="p-4"
                    >
                      <.field
                        :let={c}
                        id="drawer-inner-name"
                        name="name"
                        value={@name}
                        label="Name"
                      >
                        <.input {c} autocomplete="off" />
                      </.field>
                    </form>
                    <.drawer_footer>
                      <.drawer_close for="drawer-inner">
                        <.button class="w-full">Close</.button>
                      </.drawer_close>
                    </.drawer_footer>
                  </div>
                </.drawer_content>
              </.drawer>
              <.drawer_close for="drawer-outer">
                <.button variant="outline" class="w-full">Close</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerNested() Example { return &drawerNested{name: "Amani"} }

type drawerNested struct {
	count int
	name  string
}

func (d *drawerNested) tick(n int) { d.count = n }

func (d *drawerNested) handle(e *Event) {
	if e.Name == "rename" {
		d.name = e.get("name")
	}
}

templ (d *drawerNested) view() {
	{{ nameField := ui.FieldProps{ID: "drawer-inner-name", Name: "name", Value: d.name, Label: "Name"} }}
	<div id="example" data-tick={ strconv.Itoa(d.count) } class="p-6">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-outer"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-outer", Variant: "outline"}) {
				Account
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-outer"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-outer"}) {
							Account
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-outer"}) {
							How others see you.
						}
					}
					<dl class="grid gap-3 p-4 text-sm">
						<div class="flex justify-between gap-4">
							<dt class="text-muted-foreground">Name</dt>
							<dd id="drawer-outer-name">{ d.name }</dd>
						</div>
						<div class="flex justify-between gap-4">
							<dt class="text-muted-foreground">Email</dt>
							<dd>amani@example.com</dd>
						</div>
						<div class="flex justify-between gap-4">
							<dt class="text-muted-foreground">Language</dt>
							<dd>Kiswahili</dd>
						</div>
					</dl>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.Drawer(ui.DrawerProps{ID: "drawer-inner"}) {
							@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-inner"}) {
								Change the name
							}
							@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-inner"}) {
								<div class="mx-auto w-full max-w-sm">
									@ui.DrawerHeader(ui.PartProps{}) {
										@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-inner"}) {
											Change the name
										}
									}
									<form
										id="drawer-inner-form"
										class="p-4"
										{ moja.On("change", moja.Post("rename"))... }
										{ moja.On("submit", moja.Post("rename"))... }
									>
										@ui.Field(nameField) {
											@ui.Input(ui.InputProps{Control: nameField.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
										}
									</form>
									@ui.DrawerFooter(ui.PartProps{}) {
										@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-inner"}) {
											@ui.Button(ui.ButtonProps{Class: "w-full"}) {
												Close
											}
										}
									}
								</div>
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-outer"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
								Close
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

### A dialog on a wide screen

A dialog in the middle from 768 px up, a drawer from the bottom on a phone.

```elixir
defmodule MyAppWeb.DrawerResponsive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, open: false, name: "Neema", email: "neema@example.com")}

  @impl true
  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  def handle_event("change", params, socket),
    do: {:noreply, assign(socket, name: params["name"], email: params["email"])}

  def handle_event("save", params, socket) do
    {:noreply, assign(socket, name: params["name"], email: params["email"], open: false)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.drawer
        id="drawer-responsive"
        desktop="dialog"
        open={@open}
        on_open_change="open"
        target={@myself}
      >
        <.drawer_trigger for="drawer-responsive" variant="outline">
          Edit profile
        </.drawer_trigger>
        <.drawer_content for="drawer-responsive" size="sm" class="max-h-[80vh]">
          <.drawer_header>
            <.drawer_title for="drawer-responsive">
              Edit profile
            </.drawer_title>
            <.drawer_description for="drawer-responsive">
              Change your details, then save them.
            </.drawer_description>
          </.drawer_header>
          <form
            id="drawer-responsive-form"
            phx-change="change"
            phx-submit="save"
            phx-target={@myself}
            class="grid gap-4 overflow-y-auto p-4"
          >
            <.field
              :let={c}
              id="drawer-responsive-name"
              name="name"
              value={@name}
              label="Name"
            >
              <.input {c} autocomplete="off" />
            </.field>
            <.field
              :let={c}
              id="drawer-responsive-email"
              name="email"
              value={@email}
              label="Email"
            >
              <.input {c} type="email" autocomplete="off" />
            </.field>
          </form>
          <.drawer_footer>
            <.button type="submit" form="drawer-responsive-form">
              Save changes
            </.button>
            <.drawer_close for="drawer-responsive">
              <.button variant="outline" class="w-full md:order-first md:w-auto">Cancel</.button>
            </.drawer_close>
          </.drawer_footer>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerResponsive() Example {
	return &drawerResponsive{name: "Neema", email: "neema@example.com"}
}

type drawerResponsive struct {
	count       int
	open        bool
	name, email string
}

func (d *drawerResponsive) tick(n int) { d.count = n }

func (d *drawerResponsive) handle(e *Event) {
	switch e.Name {
	case "open":
		d.open = e.get("open") == "true"
	case "change":
		d.name, d.email = e.get("name"), e.get("email")
	case "save":
		d.name, d.email, d.open = e.get("name"), e.get("email"), false
	}
}

templ (d *drawerResponsive) view() {
	{{ name := ui.FieldProps{ID: "drawer-responsive-name", Name: "name", Value: d.name, Label: "Name"} }}
	{{ email := ui.FieldProps{ID: "drawer-responsive-email", Name: "email", Value: d.email, Label: "Email"} }}
	<div id="example" data-tick={ strconv.Itoa(d.count) } class="p-6">
		@ui.Drawer(ui.DrawerProps{
			ID:           "drawer-responsive",
			Desktop:      "dialog",
			Open:         d.open,
			OnOpenChange: moja.Post("open"),
		}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-responsive", Variant: "outline"}) {
				Edit profile
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-responsive", Size: "sm", Class: "max-h-[80vh]"}) {
				@ui.DrawerHeader(ui.PartProps{}) {
					@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-responsive"}) {
						Edit profile
					}
					@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-responsive"}) {
						Change your details, then save them.
					}
				}
				<form
					id="drawer-responsive-form"
					class="grid gap-4 overflow-y-auto p-4"
					{ moja.On("change", moja.Post("change"))... }
					{ moja.On("submit", moja.Post("save"))... }
				>
					@ui.Field(name) {
						@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
					}
					@ui.Field(email) {
						@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "off"}})
					}
				</form>
				@ui.DrawerFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Type: "submit", Attrs: templ.Attributes{"form": "drawer-responsive-form"}}) {
						Save changes
					}
					@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-responsive"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full md:order-first md:w-auto"}) {
							Cancel
						}
					}
				}
			}
		}
	</div>
}
```

### Scrollable content

A long list scrolls between a fixed header and footer.

```elixir
defmodule MyAppWeb.DrawerScrollable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-scrollable">
        <.drawer_trigger for="drawer-scrollable" variant="outline">
          Pick a branch
        </.drawer_trigger>
        <.drawer_content for="drawer-scrollable">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-scrollable">
                Branches
              </.drawer_title>
              <.drawer_description for="drawer-scrollable">
                Choose where the call goes.
              </.drawer_description>
            </.drawer_header>
            <ul
              class="max-h-48 overflow-y-auto px-4 text-sm"
              tabindex="0"
              aria-label="Branches"
            >
              <li :for={n <- 1..20} class="border-b py-2 last:border-b-0">
                {gettext("Branch %{n}", n: n)}
              </li>
            </ul>
            <.drawer_footer>
              <.drawer_close for="drawer-scrollable">
                <.button>Choose</.button>
              </.drawer_close>
              <.drawer_close for="drawer-scrollable" id="drawer-scrollable-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ drawerScrollable() {
	<div id="example" class="p-6">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-scrollable"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-scrollable", Variant: "outline"}) {
				Pick a branch
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-scrollable"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-scrollable"}) {
							Branches
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-scrollable"}) {
							Choose where the call goes.
						}
					}
					<ul
						class="max-h-48 overflow-y-auto px-4 text-sm"
						tabindex="0"
						aria-label="Branches"
					>
						for n := 1; n <= 20; n++ {
							<li class="border-b py-2 last:border-b-0">
								{ fmt.Sprintf("Branch %v", n) }
							</li>
						}
					</ul>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-scrollable"}) {
							@ui.Button(ui.ButtonProps{}) {
								Choose
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-scrollable", ID: "drawer-scrollable-close-2"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

### Taller

The height limit is a class on the content.

```elixir
defmodule MyAppWeb.DrawerTall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Textarea

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-tall">
        <.drawer_trigger for="drawer-tall" variant="outline">
          Open tall drawer
        </.drawer_trigger>
        <.drawer_content for="drawer-tall" class="max-h-[95vh]">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-tall">Notes</.drawer_title>
              <.drawer_description for="drawer-tall">
                Room for a long note.
              </.drawer_description>
            </.drawer_header>
            <div class="px-4"><.textarea aria-label="Note" rows="10" /></div>
            <.drawer_footer>
              <.drawer_close for="drawer-tall">
                <.button>Save</.button>
              </.drawer_close>
              <.drawer_close for="drawer-tall" id="drawer-tall-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ drawerTall() {
	<div id="example" class="p-6">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-tall"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-tall", Variant: "outline"}) {
				Open tall drawer
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-tall", Class: "max-h-[95vh]"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-tall"}) {
							Notes
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-tall"}) {
							Room for a long note.
						}
					}
					<div class="px-4">
						@ui.Textarea(ui.TextareaProps{
							Attrs: templ.Attributes{
								"aria-label": "Note",
								"rows":       "10",
							},
						})
					</div>
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-tall"}) {
							@ui.Button(ui.ButtonProps{}) {
								Save
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-tall", ID: "drawer-tall-close-2"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

### Opened by the server

The server opens and closes it with open.

```elixir
defmodule MyAppWeb.DrawerServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="drawer-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="drawer-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#drawer-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.drawer id="drawer-server" open={@open} on_open_change="open-change" target={@myself}>
        <.drawer_trigger for="drawer-server" variant="outline">
          Open
        </.drawer_trigger>
        <.drawer_content for="drawer-server">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-server">
                Opened by the server
              </.drawer_title>
              <.drawer_description for="drawer-server">
                {gettext("Server updates: %{count}", count: @tick)}
              </.drawer_description>
            </.drawer_header>
            <.drawer_footer>
              <.button
                id="drawer-server-close"
                variant="outline"
                phx-click="server-close"
                phx-target={@myself}
              >
                Close from the server
              </.button>
              <.button id="drawer-server-close-client" phx-click={MojaUI.JS.close("#drawer-server")}>
                Close in the browser
              </.button>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
      <p id="drawer-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the drawer open.",
          else: "The server sees the drawer closed."}
      </p>
      <p id="drawer-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDrawerServerOpen() Example { return &drawerServerOpen{} }

type drawerServerOpen struct {
	open   bool
	closes int
	count  int
}

func (d *drawerServerOpen) tick(n int) { d.count = n }

func (d *drawerServerOpen) handle(e *Event) {
	switch e.Name {
	case "server-open":
		d.open = true
	case "server-close":
		d.open = false
	case "open-change":
		d.open = e.get("open") == "true"
		if !d.open {
			d.closes++
		}
	}
}

templ (d *drawerServerOpen) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "drawer-server-open",
				Variant: "outline",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "drawer-server-open-client",
				Variant: "ghost",
				Attrs:   moja.OnClick(moja.Open("drawer-server")),
			}) {
				Open in the browser
			}
		</div>
		@ui.Drawer(ui.DrawerProps{ID: "drawer-server", Open: d.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-server", Variant: "outline"}) {
				Open
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-server"}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-server"}) {
							Opened by the server
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-server"}) {
							{ fmt.Sprintf("Server updates: %v", d.count) }
						}
					}
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{
							ID:      "drawer-server-close",
							Variant: "outline",
							Attrs:   moja.OnClick(moja.Post("server-close")),
						}) {
							Close from the server
						}
						@ui.Button(ui.ButtonProps{
							ID:    "drawer-server-close-client",
							Attrs: moja.OnClick(moja.Close("drawer-server")),
						}) {
							Close in the browser
						}
					}
				</div>
			}
		}
		<p id="drawer-server-state" class="text-sm text-muted-foreground">
			if d.open {
				The server sees the drawer open.
			} else {
				The server sees the drawer closed.
			}
		</p>
		<p id="drawer-server-closes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Closed by the person: %v", d.closes) }
		</p>
	</div>
}
```

### Right to left

The text starts on the right.

```elixir
defmodule MyAppWeb.DrawerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.drawer id="drawer-rtl">
        <.drawer_trigger for="drawer-rtl" variant="outline">
          Order summary
        </.drawer_trigger>
        <.drawer_content for="drawer-rtl" dir="rtl">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-rtl">Order summary</.drawer_title>
              <.drawer_description for="drawer-rtl">
                Two items, delivered on Friday.
              </.drawer_description>
            </.drawer_header>
            <.drawer_footer>
              <.drawer_close for="drawer-rtl">
                <.button>Confirm</.button>
              </.drawer_close>
              <.drawer_close for="drawer-rtl" id="drawer-rtl-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ drawerRTL() {
	<div id="example" dir="rtl" class="p-6">
		@ui.Drawer(ui.DrawerProps{ID: "drawer-rtl"}) {
			@ui.DrawerTrigger(ui.DrawerTriggerProps{For: "drawer-rtl", Variant: "outline"}) {
				Order summary
			}
			@ui.DrawerContent(ui.DrawerContentProps{For: "drawer-rtl", Attrs: templ.Attributes{"dir": "rtl"}}) {
				<div class="mx-auto w-full max-w-sm">
					@ui.DrawerHeader(ui.PartProps{}) {
						@ui.DrawerTitle(ui.DrawerPartProps{For: "drawer-rtl"}) {
							Order summary
						}
						@ui.DrawerDescription(ui.DrawerPartProps{For: "drawer-rtl"}) {
							Two items, delivered on Friday.
						}
					}
					@ui.DrawerFooter(ui.PartProps{}) {
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-rtl"}) {
							@ui.Button(ui.ButtonProps{}) {
								Confirm
							}
						}
						@ui.DrawerClose(ui.DrawerPartProps{For: "drawer-rtl", ID: "drawer-rtl-close-2"}) {
							@ui.Button(ui.ButtonProps{Variant: "outline"}) {
								Cancel
							}
						}
					}
				</div>
			}
		}
	</div>
}
```

## About

Built on UI SDK's drawer (`import "moja_ui/drawer"`). It stays live, so forms,
streams and server updates inside it work while it is open.

    <.drawer id="goal" open={@editing} on_open_change="editing">
      <.drawer_trigger for="goal" variant="outline">Set a goal</.drawer_trigger>
      <.drawer_content for="goal">
        <.drawer_header>
          <.drawer_title for="goal">Move goal</.drawer_title>
          <.drawer_description for="goal">Set your daily goal.</.drawer_description>
        </.drawer_header>
        …
        <.drawer_footer>
          <.button phx-click="save">Submit</.button>
          <.drawer_close for="goal"><.button variant="outline">Cancel</.button></.drawer_close>
        </.drawer_footer>
      </.drawer_content>
    </.drawer>

From the bottom, the default, it is as wide as the page, rounded at the top
(`rounded-t-lg`), at most 80% of the screen tall, with a handle bar at the
top. The bar only shows that the sheet can be dragged; it is not a control.

### Sides and sizes

`side` is `bottom`, `top`, `start`, `end`, `left` or `right`; `start` and
`end` follow the page's direction. A drawer from the top or the bottom is as
tall as its content; one from a side is as tall as the page and `w-3/4`, at
most `sm:max-w-sm`. It is dragged back towards its own edge. `size` on
`drawer_content` makes it smaller or larger: `sm`, `default`, `lg`, `full`.

### Resting heights

`snap_points` are the places the drawer can rest at, the smallest first: a
part of the screen up to `1`, pixels above it, or `"20rem"`, `"50%"`,
`"content"`. It opens at `snap_point`, or else at the first. Give the content
`size="full"`, since it cannot rest higher than it is tall, and
`handle="button"`: the handle is then a button, so that the height can be
changed without dragging.

    <.drawer id="places" snap_points={[0.4, 0.7, 1]} on_snap_change="height">
      …
      <.drawer_content for="places" size="full" handle="button">

`on_snap_change` receives `%{"id" => "places", "value" => "0.7"}` when the
person moves it. The server moves it by changing `snap_point`, and hears
nothing back.

### A dialog on a wide screen

With `desktop="dialog"` the same drawer is a dialog in the middle from 768 px
up, and a bottom sheet on a phone. It is one element with one form, so
nothing typed is lost when the window changes its width. The dialog is not
dragged and has no handle.

### Inside one another

A drawer inside the content of another opens above it; the one below steps
back. `Escape` and a press on the overlay close only the upper one, and
closing the lower one closes both.

Every part takes `for`, the `id` of its `drawer`, and derives its own id from
it (`goal-content`, `goal-title`…), because UI SDK needs a stable
server-rendered `id` on every part. The content sits in a viewport rendered
on the server (`goal-viewport`); UI SDK would insert one of its own
otherwise, and the next patch would pull the content out of it.

`drawer_title` is required inside `drawer_content`: UI SDK points the
content's `aria-labelledby` at it. `drawer_description` becomes
`aria-describedby`.

### Opening and closing

- The person opens it with the trigger, and closes it with Escape, a press on
  the overlay, a drag downwards or a `drawer_close`.
- The server owns `open`. Changing it opens or closes the drawer without an
  event coming back. `MojaUI.JS.open("#goal")` and `MojaUI.JS.close("#goal")`
  do the same in the browser only.
- When the person opens or closes it, `on_open_change` receives
  `%{"id" => "goal", "open" => false}`.
- `dismissible={false}` leaves only `drawer_close` and the server to close it.

## API Reference

### `<.drawer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The drawer's id. Every part takes it as `for` and derives its own id from it. |
| `open` | `boolean` | `false` | Whether the drawer is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `side` | `"bottom" \| "top" \| "start" \| "end" \| "left" \| "right"` | `"bottom"` | The edge it comes from. `start` and `end` follow the page's direction. |
| `desktop` | `"drawer" \| "dialog"` | `"drawer"` | `dialog`: from 768 px up it is a dialog in the middle. For `side="bottom"` only. |
| `snap_points` | `list` | `[]` | Where it can rest, the smallest first: `0.5` (a part of the screen), `320` (pixels), `"20rem"`, `"50%"`, `"content"`. |
| `snap_point` | `any` | `nil` | The one of `snap_points` it opens at. Changing it moves an open drawer. |
| `on_snap_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person moves it to another resting place: `%{"id" => id, "value" => "0.5"}`. |
| `dismissible` | `boolean` | `true` | Whether Escape, a press on the overlay and dragging close it. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change` and `on_snap_change`. |
| `class` | `any` | `nil` | Merged onto the wrapper, which is `display: contents`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.drawer_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `drawer` this part belongs to. |
| `variant` | `string` | `"default"` | The button's variant, as on `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | The button's size, as on `button`. |
| `label` | `string` | `nil` | The button's name for assistive technology. Required when it shows only an icon. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's content. |

### `<.drawer_close>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `drawer` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-close"`. Give each further `drawer_close` in one drawer its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button (`<.button>` or `<button>`), which closes the drawer. |

### `<.drawer_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `drawer` this part belongs to. |
| `size` | `"sm" \| "default" \| "lg" \| "full"` | `"default"` | How tall it may be from the top or the bottom, how wide from a side: `sm`, `default`, `lg` or `full`. |
| `handle` | `"bar" \| "button" \| "none"` | `"bar"` | `bar` only shows that it can be dragged. `button` also changes the resting height; use it with `snap_points`. |
| `handle_label` | `string` | `nil` | The handle button's name. Defaults to the translated "Change the height". |
| `show_close` | `boolean` | `false` | Shows a close button in the corner. shadcn's drawer has none; a `drawer_close` does it. |
| `close_label` | `string` | `nil` | The close button's name for assistive technology. Defaults to the translated "Close". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.drawer_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.drawer_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.drawer_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `drawer` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.drawer_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `drawer` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Drawer`

`Drawer(p DrawerProps)`

Drawer is a draggable sheet from an edge of the screen.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` | Whether the drawer is open. The server owns it; changing it sends no event back. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Side` | `string` | bottom (the default), top, start, end, left or right. |
| `Desktop` | `string` | drawer (the default) or dialog (modal dialog from 768 px up; bottom only). |
| `SnapPoints` | `[]string` | SnapPoints are resting heights (smallest first), e.g. "0.4", "0.7", "1". |
| `SnapPoint` | `string` |  |
| `OnSnapChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `NonDismissible` | `bool` | NonDismissible disables Escape, backdrop click and drag-to-close. |
| `Class` | `string` | Merged onto the wrapper, which is `display: contents`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerTrigger`

`DrawerTrigger(p DrawerTriggerProps)`

DrawerTrigger is the button that opens the drawer.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `drawer` this part belongs to. |
| `Variant` | `string` |  |
| `Size` | `string` |  |
| `Label` | `string` | The button's name for assistive technology. Required when it shows only an icon. |
| `Class` | `string` | Merged onto the button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerClose`

`DrawerClose(p DrawerPartProps)`

DrawerClose wraps one button, which closes the drawer.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `drawer` this part belongs to. |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerContent`

`DrawerContent(p DrawerContentProps)`

DrawerContent is the sliding panel. It needs a DrawerTitle inside.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `drawer` this part belongs to. |
| `Size` | `string` | default, sm, lg or full. |
| `Handle` | `string` | bar (the default), button or none. |
| `HandleLabel` | `string` | The handle button's name. Defaults to the translated "Change the height". |
| `ShowClose` | `bool` |  |
| `CloseLabel` | `string` | The close button's name for assistive technology. Defaults to the translated "Close". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerHeader`

`DrawerHeader(p PartProps)`

DrawerHeader groups the title and description of a Drawer.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerFooter`

`DrawerFooter(p PartProps)`

DrawerFooter holds the actions at the bottom of a Drawer.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerTitle`

`DrawerTitle(p DrawerPartProps)`

DrawerTitle names the drawer.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `drawer` this part belongs to. |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DrawerDescription`

`DrawerDescription(p DrawerPartProps)`

DrawerDescription describes the drawer.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `drawer` this part belongs to. |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Dialog (Modal)

| Key | Action |
| --- | --- |
| `Tab` | Moves focus to the next focusable element inside the drawer; from the last one, to the first |
| `Shift + Tab` | Moves focus to the previous focusable element inside the drawer; from the first one, to the last |
| `Escape` | Closes the drawer and returns focus to the trigger |
| `Enter`, `Space` | On the handle button, moves the drawer to its next resting height, and from the largest to the smallest |
| `Arrow Up`, `Arrow Down` | On the handle button of a drawer from the top or the bottom, moves it one resting height up or down |
| `Arrow Left`, `Arrow Right` | On the handle button of a drawer from a side, moves it one resting width |
| `Home`, `End` | On the handle button, moves the drawer to its smallest or largest resting height |
