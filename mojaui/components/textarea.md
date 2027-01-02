# Textarea

A multi-line text field in shadcn's box, with the form field's id, name, value and error state.

```elixir
defmodule MyAppWeb.TextareaWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Write at least a sentence."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-bio"}
        label="Bio"
        description="A few words about you."
      >
        <.textarea {c} name="bio" placeholder="Tell us about yourself." />
      </.field>

      <.field :let={c} id={"#{@id}-reason"} label="Reason" errors={@errors}>
        <.textarea {c} name="reason" value="Hi" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaWithField() {
	{{
		bio := ui.FieldProps{
			ID: "example-bio", Name: "bio",
			Label: "Bio", Description: "A few words about you.",
		}
	}}
	{{
		reason := ui.FieldProps{
			ID: "example-reason", Name: "reason", Value: "Hi",
			Label: "Reason", Errors: []string{"Write at least a sentence."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(bio) {
			@ui.Textarea(ui.TextareaProps{
				Control: bio.Control(),
				Attrs:   templ.Attributes{"placeholder": "Tell us about yourself."},
			})
		}
		@ui.Field(reason) {
			@ui.Textarea(ui.TextareaProps{Control: reason.Control()})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add textarea
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.label for="note">Note</.label>
<.textarea id="note" name="note" />
```

The field grows with its text in browsers that support `field-sizing`. Set a starting height with `rows` or a `min-h-*` class.

## Examples

### Textarea

A field for several lines.

```elixir
defmodule MyAppWeb.TextareaBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-message"}>Your message</.label>
        <.textarea
          id={"#{@id}-message"}
          name="message"
          placeholder="Type your message here."
        />
      </div>
      <.textarea
        id={"#{@id}-bare"}
        name="bare"
        rows="3"
        aria-label="Notes"
        placeholder="Notes"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-message"}) {
				Your message
			}
			@ui.Textarea(ui.TextareaProps{
				Control: ui.Control{ID: "example-message", Name: "message"},
				Attrs:   templ.Attributes{"placeholder": "Type your message here."},
			})
		</div>
		@ui.Textarea(ui.TextareaProps{
			Control: ui.Control{ID: "example-bare", Name: "bare"},
			Attrs: templ.Attributes{
				"rows":        "3",
				"aria-label":  "Notes",
				"placeholder": "Notes",
			},
		})
	</div>
}
```

### With a counter

The server counts the characters as you type.

```elixir
defmodule MyAppWeb.TextareaCounter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @limit 120

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"note" => ""}, as: "post") end)}
  end

  # The browser stops typing at `maxlength`; the server counts what was typed,
  # because a counter has to be rendered from something.
  @impl true
  def handle_event("change", %{"post" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "post"))}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        limit: @limit,
        count: String.length(to_string(assigns.form[:note].value || ""))
      )

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-target={@myself}
        class="grid gap-2"
      >
        <.field
          :let={c}
          field={@form[:note]}
          label="Note"
          description="A short note for your team."
        >
          <.textarea {c} maxlength={@limit} placeholder="Write a note." />
        </.field>
        <p id={"#{@id}-count"} class="text-end text-sm text-muted-foreground tabular-nums">
          {gettext("%{count} of %{limit} characters", count: @count, limit: @limit)}
        </p>
      </.form>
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
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTextareaCounter() Example { return &textareaCounter{} }

type textareaCounter struct{ note string }

func (t *textareaCounter) handle(e *Event) {
	t.note = e.get("post[note]")
}

templ (t *textareaCounter) view() {
	{{
		note := ui.FieldProps{
			ID: "post_note", Name: "post[note]", Value: t.note,
			Label: "Note", Description: "A short note for your team.",
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("change"))... } class="grid gap-2">
			@ui.Field(note) {
				@ui.Textarea(ui.TextareaProps{
					Control: note.Control(),
					Attrs: templ.Attributes{
						"maxlength":   "120",
						"placeholder": "Write a note.",
					},
				})
			}
			<p id="example-count" class="text-end text-sm text-muted-foreground tabular-nums">
				{ fmt.Sprintf("%v of %v characters", utf8.RuneCountInString(t.note), 120) }
			</p>
		</form>
	</div>
}
```

### With a button

A message box with its send button under it.

```elixir
defmodule MyAppWeb.TextareaButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} class="grid w-full max-w-sm gap-2" onsubmit="return false">
      <.textarea
        name="message"
        aria-label="Message"
        placeholder="Write your message…"
      />
      <.button type="submit">Send message</.button>
    </form>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaButton() {
	<form id="example" class="grid w-full max-w-sm gap-2" onsubmit="return false">
		@ui.Textarea(ui.TextareaProps{
			Control: ui.Control{Name: "message"},
			Attrs: templ.Attributes{
				"aria-label":  "Message",
				"placeholder": "Write your message…",
			},
		})
		@ui.Button(ui.ButtonProps{Type: "submit"}) {
			Send message
		}
	</form>
}
```

### Invalid

An error turns the border and says what is missing.

```elixir
defmodule MyAppWeb.TextareaInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Tell us what happened."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-report"}
        label="What happened?"
        errors={@errors}
      >
        <.textarea {c} name="report" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaInvalid() {
	{{
		report := ui.FieldProps{
			ID: "example-report", Name: "report", Label: "What happened?",
			Errors: []string{"Tell us what happened."},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(report) {
			@ui.Textarea(ui.TextareaProps{Control: report.Control()})
		}
	</div>
}
```

### Disabled

A textarea that cannot be changed.

```elixir
defmodule MyAppWeb.TextareaDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.textarea
        id={"#{@id}-bare"}
        disabled
        aria-label="Message"
        placeholder="Type your message here."
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Message, dimmed with its textarea
        </.label>
        <.textarea
          id={"#{@id}-labelled"}
          disabled
          value="This note is locked."
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.Textarea(ui.TextareaProps{
			Control: ui.Control{ID: "example-bare", Disabled: true},
			Attrs: templ.Attributes{
				"aria-label":  "Message",
				"placeholder": "Type your message here.",
			},
		})
		<div class="group grid gap-2" data-disabled="true">
			@ui.Label(ui.LabelProps{For: "example-labelled"}) {
				Message, dimmed with its textarea
			}
			@ui.Textarea(ui.TextareaProps{
				Control: ui.Control{ID: "example-labelled", Value: "This note is locked.", Disabled: true},
			})
		</div>
	</div>
}
```

### Looks

The looks of an input, a counter, and what a person can drag.

```elixir
defmodule MyAppWeb.TextareaLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:note, fn -> "" end)}
  end

  @impl true
  def handle_event("type", params, socket) do
    {:noreply, assign(socket, :note, params["note"] || socket.assigns.note)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <form
      id={@id}
      class="grid w-full max-w-sm gap-6"
      phx-change="type"
      phx-target={@myself}
      phx-submit="type"
    >
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.textarea
          id={"#{@id}-filled"}
          name="note"
          value={@note}
          variant="filled"
          resize="none"
          maxlength="80"
          counter
          class="max-h-40"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.textarea
          id={"#{@id}-underline"}
          name="more"
          size="sm"
          variant="underline"
          resize="vertical"
          placeholder="Write a note."
        />
      </div>
    </form>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTextareaLooks() Example { return &textareaLooks{} }

type textareaLooks struct{ note string }

func (t *textareaLooks) handle(e *Event) {
	if e.has("note") {
		t.note = e.get("note")
	}
}

templ (t *textareaLooks) view() {
	<form
		id="example"
		class="grid w-full max-w-sm gap-6"
		{ moja.On("change", moja.Post("type"))... }
		{ moja.On("submit", moja.Post("type"))... }
	>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-filled"}) {
				Filled
			}
			@ui.Textarea(ui.TextareaProps{
				Control: ui.Control{ID: "example-filled", Name: "note", Value: t.note},
				Variant: "filled",
				Resize:  "none",
				Counter: true,
				Class:   "max-h-40",
				Attrs:   templ.Attributes{"maxlength": "80"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-underline"}) {
				Underline
			}
			@ui.Textarea(ui.TextareaProps{
				Control: ui.Control{ID: "example-underline", Name: "more"},
				Size:    "sm",
				Variant: "underline",
				Resize:  "vertical",
				Attrs:   templ.Attributes{"placeholder": "Write a note."},
			})
		</div>
	</form>
}
```

### Right to left

Writing starts at the right.

```elixir
defmodule MyAppWeb.TextareaRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-note"}>{"ملاحظة"}</.label>
      <.textarea id={"#{@id}-note"} name="note_ar" placeholder="اكتب ملاحظتك" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ textareaRtl() {
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-note"}) {
			ملاحظة
		}
		@ui.Textarea(ui.TextareaProps{
			Control: ui.Control{ID: "example-note", Name: "note_ar"},
			Attrs:   templ.Attributes{"placeholder": "اكتب ملاحظتك"},
		})
	</div>
}
```

## About

Markup only, no JavaScript. It renders a native `<textarea>`, so the browser's
own editing, spell-check, resizing and keyboard behaviour all work. It names
no APG pattern.

The box is shadcn's: `min-h-16 w-full rounded-md border border-input
bg-transparent px-3 py-2 shadow-xs`, with the same border, radius and padding as
`input`. It grows with its text (`field-sizing-content`) in the browsers that
support it (Chrome and Edge 123 and later) and keeps its `rows` elsewhere.

Pass `field={@form[:bio]}` and the id, name and value come from the form field.
When the field has been used and has errors, the textarea gets
`aria-invalid="true"` and the destructive border. Inside `<.field>` the label,
the description and the error text are wired for you:

    <.field :let={c} field={@form[:bio]} label="Bio">
      <.textarea {c} rows="4" />
    </.field>

A bare textarea needs a name for assistive technology: a `<.label for={id}>`, or
`aria-label` in the attributes.

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match. On a textarea
`size` changes the least height and the space inside.

`counter` shows how many characters are used, under the box, as "12 / 200" with a
`maxlength` and as "12" without. The server counts, so the form needs a
`phx-change`. From nine tenths of the limit the number turns darker and heavier.
The words "12 of 200 characters" are part of the textarea's description when it has
an `id`.

`resize` is what a person can drag: `auto` leaves it to the browser, `vertical` only
the height, `none` nothing. The box grows with its text up to the `max-h-*` you
give in `class`.

Focus: a text field keeps `outline-none` and draws an inset 1.5 px ring in the
full-strength `--ring` colour, as `input` does, instead of shadcn's half-opacity
3 px ring, which fails the 3:1 contrast WCAG asks of a focus indicator.

## API Reference

### `<.textarea>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The current text. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:bio]`. Gives id, name, value and `aria-invalid`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | The least height and the space inside. |
| `resize` | `"auto" \| "vertical" \| "none"` | `"auto"` | What a person can drag: as the browser has it, the height only, or nothing. |
| `counter` | `boolean` | `false` | Shows the number of characters under the box, and the `maxlength` when there is one. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `textarea`: `rows`, `maxlength`, `placeholder`, `aria-*` (such as `aria-describedby`), `phx-*`. |

## API Reference (Go)

### `ui.Textarea`

`Textarea(p TextareaProps)`

Textarea is a multi-line text field.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | default, sm or lg. |
| `Resize` | `string` | auto, vertical or none. |
| `Counter` | `bool` | Counter shows the character count under the box, and the maxlength when set in Attrs. |
| `Class` | `string` | Merged after the base classes, so the caller wins. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. The browser's text editing keys apply.
