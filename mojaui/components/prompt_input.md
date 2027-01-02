# Prompt Input

A field for writing to an assistant: Enter sends, it grows with the text, and the send button stops the answer.

```elixir
defmodule MyAppWeb.PromptInputDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, busy: false, turn: 0, said: nil, web: false)}

  # The answer is there, unless it was stopped or another one is on its way.
  @impl true
  def update(%{answered: turn}, %{assigns: %{turn: turn, busy: true}} = socket),
    do: {:ok, assign(socket, busy: false, said: "The answer is ready.")}

  def update(%{answered: _late}, socket), do: {:ok, socket}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, socket) do
    turn = socket.assigns.turn + 1
    send_update_after(socket.assigns.myself, [answered: turn], 4000)
    said = gettext("Sent: %{text}", text: text)
    {:noreply, assign(socket, busy: true, turn: turn, said: said)}
  end

  def handle_event("web", _params, socket), do: {:noreply, update(socket, :web, &(!&1))}

  def handle_event("stop", _params, socket),
    do:
      {:noreply,
       assign(socket, busy: false, said: "The answer was stopped.")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        on_stop="stop"
        target={@myself}
        busy={@busy}
        placeholder="Ask for a report, a letter, a list…"
      >
        <:tools>
          <.input_group_button
            size="sm"
            class="aria-pressed:bg-accent aria-pressed:text-accent-foreground"
            aria-pressed={to_string(@web)}
            phx-click="web"
            phx-target={@myself}
          >
            <.icon name="globe" />Search the web
          </.input_group_button>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">{@said}</p>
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
	"strconv"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPromptInputDemo() Example { return &promptInputDemo{} }

type promptInputDemo struct {
	busy bool
	turn int
	said string
	web  bool
}

func (d *promptInputDemo) handle(e *Event) {
	switch e.Name {
	case "ask":
		d.turn++
		d.busy = true
		d.said = fmt.Sprintf("Sent: %v", e.get("prompt"))
		e.after(4000*time.Millisecond, "answered", map[string]any{"turn": d.turn})
	case "answered":
		if d.busy && e.int("turn") == d.turn {
			d.busy = false
			d.said = "The answer is ready."
		}
	case "web":
		d.web = !d.web
	case "stop":
		d.busy = false
		d.said = "The answer was stopped."
	}
}

templ (d *promptInputDemo) view() {
	<div id="example" class="grid w-full max-w-lg gap-3">
		@ui.PromptInput(ui.PromptInputProps{
			Control:     ui.Control{ID: "example-ask"},
			OnSubmit:    moja.Post("ask"),
			OnStop:      moja.Post("stop"),
			Busy:        d.busy,
			Placeholder: "Ask for a report, a letter, a list…",
			Tools:       promptInputDemoTools(d.web),
		})
		<p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">{ d.said }</p>
	</div>
}

templ promptInputDemoTools(web bool) {
	@ui.InputGroupButton(ui.InputGroupButtonProps{
		Size:  "sm",
		Class: "aria-pressed:bg-accent aria-pressed:text-accent-foreground",
		Attrs: moja.Attrs(
			templ.Attributes{"aria-pressed": strconv.FormatBool(web)},
			moja.OnClick(moja.Post("web")),
		),
	}) {
		@ui.Icon(ui.IconProps{Name: "globe"})
		Search the web
	}
}
```

## Installation

```bash
mix moja_ui.add prompt_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@answering}>
  <:tools>
    <.input_group_button aria-label="Add a file" size="icon-sm">
      <.icon name="paperclip" />
    </.input_group_button>
  </:tools>
</.prompt_input>
```

```elixir
def handle_event("ask", %{"prompt" => text}, socket) do
  # Start the answer, then come back at once.
  {:noreply, assign(socket, answering: true)}
end
```

Leave `busy` off again when the answer is ready. Check the length of the text on the server: the field itself has no limit.

## Composition

```text
prompt_input
├── header (files, a note)
├── the text
└── tools and the button
```

## Accessibility

The field and the button have names in the language of the page. When the send button becomes a stop button it is still the same button, so the focus stays on it. What comes and goes just before the field, such as suggestions, should be hidden and not removed: otherwise the browser moves the field, and the focus is lost. Say in a `role="status"` of your own when the answer is ready.

## Examples

### With files

A real LiveView upload: choose files or drop them on the field. They can be sent without a text.

```elixir
defmodule MyAppWeb.PromptInputFiles do
  use MyAppWeb, :live_component
  import MojaUI.CN

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(sent: nil)
     |> allow_upload(:files,
       accept: ~w(.png .jpg .jpeg .txt .pdf),
       max_entries: 3,
       max_file_size: 200_000,
       auto_upload: true
     )}
  end

  @impl true
  def handle_event("change", _params, socket), do: {:noreply, socket}

  def handle_event("remove", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def handle_event("ask", _params, socket) do
    # Keep the files where your app keeps them; the example drops them.
    names =
      consume_uploaded_entries(socket, :files, fn _file, entry -> {:ok, entry.client_name} end)

    sent =
      if names == [],
        do: "Sent without files.",
        else: gettext("Sent with %{files}.", files: Enum.join(names, ", "))

    {:noreply, assign(socket, sent: sent)}
  end

  defp note(upload, entry) do
    case upload_errors(upload, entry) do
      [] when entry.done? -> "Ready"
      [] -> "#{entry.progress}%"
      [:too_large | _] -> "The file is larger than 200 KB"
      _ -> "This kind of file is not allowed"
    end
  end

  defp state(upload, entry) do
    cond do
      upload_errors(upload, entry) != [] -> "error"
      entry.done? -> "done"
      true -> "uploading"
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        on_change="change"
        target={@myself}
        allow_empty={@uploads.files.entries != []}
        phx-drop-target={@uploads.files.ref}
      >
        <:header :if={@uploads.files.entries != []}>
          <.attachment
            :for={entry <- @uploads.files.entries}
            id={"#{@id}-file-#{entry.ref}"}
            size="xs"
            state={state(@uploads.files, entry)}
          >
            <.attachment_media><.icon name="file-text" /></.attachment_media>
            <.attachment_content>
              <.attachment_title>{entry.client_name}</.attachment_title>
              <.attachment_description>{note(@uploads.files, entry)}</.attachment_description>
            </.attachment_content>
            <.attachment_actions>
              <.attachment_action
                label={gettext("Remove %{name}", name: entry.client_name)}
                phx-click="remove"
                phx-value-ref={entry.ref}
                phx-target={@myself}
              >
                <.icon name="x" />
              </.attachment_action>
            </.attachment_actions>
          </.attachment>
        </:header>
        <:tools>
          <.live_file_input upload={@uploads.files} class="peer sr-only" />
          <label
            for={@uploads.files.ref}
            class={
              cn([
                button_variants(variant: "ghost", size: "icon-sm"),
                "cursor-pointer peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring"
              ])
            }
          >
            <.icon name="paperclip" />
            <span class="sr-only">Add files</span>
          </label>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">
        {if upload_errors(@uploads.files) == [],
          do: @sent,
          else: "Three files at most."}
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
	"errors"
	"fmt"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPromptInputFiles() Example {
	return &promptInputFiles{
		files: moja.NewUpload(moja.UploadOptions{
			Name:        "files",
			Accept:      []string{".png", ".jpg", ".jpeg", ".txt", ".pdf"},
			MaxEntries:  3,
			MaxFileSize: 200_000,
			Auto:        true,
		}),
	}
}

type promptInputFiles struct {
	files *moja.Upload
	sent  string
}

func (p *promptInputFiles) uploads() []*moja.Upload { return []*moja.Upload{p.files} }

func (p *promptInputFiles) handle(e *Event) {
	switch e.Name {
	case "remove":
		p.files.Cancel(e.get("ref"))
	case "ask":
		var names []string
		for _, f := range p.files.Files() {
			names = append(names, f.Name)
		}
		p.files.Close()
		if len(names) == 0 {
			p.sent = "Sent without files."
		} else {
			p.sent = fmt.Sprintf("Sent with %v.", strings.Join(names, ", "))
		}
	}
}

templ (p *promptInputFiles) view() {
	{{
		var header templ.Component
		if len(p.files.Entries) > 0 {
			header = promptInputFilesHeader(p.files.Entries)
		}
	}}
	<div id="example" class="grid w-full max-w-lg gap-3">
		@ui.PromptInput(ui.PromptInputProps{
			Control:    ui.Control{ID: "example-ask"},
			OnSubmit:   moja.Post("ask"),
			OnChange:   moja.Post("change"),
			AllowEmpty: len(p.files.Entries) > 0,
			Header:     header,
			Tools:      promptInputFilesTools(p.files),
			Attrs:      templ.Attributes{"phx-drop-target": p.files.ID},
		})
		<p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">
			if p.files.Err() != nil {
				Three files at most.
			} else {
				{ p.sent }
			}
		</p>
	</div>
}

func promptInputFileState(e *moja.UploadEntry) string {
	switch {
	case e.Err != nil:
		return "error"
	case e.Done:
		return "done"
	default:
		return "uploading"
	}
}

func promptInputFileNote(ctx context.Context, e *moja.UploadEntry) string {
	switch {
	case errors.Is(e.Err, moja.ErrTooLarge):
		return "The file is larger than 200 KB"
	case e.Err != nil:
		return "This kind of file is not allowed"
	case e.Done:
		return "Ready"
	default:
		return fmt.Sprintf("%d%%", e.Progress())
	}
}

templ promptInputFilesHeader(entries []*moja.UploadEntry) {
	for _, entry := range entries {
		@ui.Attachment(ui.AttachmentProps{
			ID:    "example-file-" + entry.Ref,
			Size:  "xs",
			State: promptInputFileState(entry),
		}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					{ entry.Name }
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					{ promptInputFileNote(ctx, entry) }
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{
					Label: fmt.Sprintf("Remove %v", entry.Name),
					Attrs: moja.Attrs(moja.OnClick(moja.Post("remove")), templ.Attributes{"phx-value-ref": entry.Ref}),
				}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
		}
	}
}

templ promptInputFilesTools(u *moja.Upload) {
	{{ btnCls, _ := ui.ButtonClasses("ghost", "icon-sm") }}
	@moja.FileInput(u, templ.Attributes{"class": "peer sr-only"})
	<label
		for={ u.ID }
		class={ moja.CN(btnCls, "cursor-pointer peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring") }
	>
		@ui.Icon(ui.IconProps{Name: "paperclip"})
		<span class="sr-only">Add files</span>
	</label>
}
```

### Change a message

`value` puts an earlier message back in the field.

```elixir
defmodule MyAppWeb.PromptInputEdit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, message: "Order 20 bags of cement", editing: nil)}
  end

  @impl true
  def handle_event("edit", _params, socket),
    do: {:noreply, assign(socket, editing: socket.assigns.message)}

  def handle_event("ask", %{"prompt" => text}, socket),
    do: {:noreply, assign(socket, message: text, editing: nil)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <.message align="end">
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content id={"#{@id}-message"}>{@message}</.bubble_content>
          </.bubble>
          <.message_footer class="px-0">
            <.button
              variant="ghost"
              size="icon-sm"
              label="Change this message"
              phx-click={JS.push("edit") |> JS.focus(to: "##{@id}-ask-text")}
              phx-target={@myself}
            >
              <.icon name="pencil" />
            </.button>
          </.message_footer>
        </.message_content>
      </.message>
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself} value={@editing} />
    </div>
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

func openPromptInputEdit() Example { return &promptInputEdit{} }

type promptInputEdit struct {
	edited  bool
	message string
	editing string
}

func (p *promptInputEdit) handle(e *Event) {
	switch e.Name {
	case "edit":
		msg := p.message
		if !p.edited {
			msg = "Order 20 bags of cement"
		}
		p.editing = msg
	case "ask":
		p.edited = true
		p.message = e.get("prompt")
		p.editing = ""
	}
}

templ (p *promptInputEdit) view() {
	{{
		msg := p.message
		if !p.edited {
			msg = "Order 20 bags of cement"
		}
	}}
	<div id="example" class="grid w-full max-w-lg gap-4">
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
					@ui.BubbleContent(ui.BubbleContentProps{Attrs: templ.Attributes{"id": "example-message"}}) {
						{ msg }
					}
				}
				@ui.MessageFooter(ui.PartProps{Class: "px-0"}) {
					@ui.Button(ui.ButtonProps{
						Variant: "ghost",
						Size:    "icon-sm",
						Label:   "Change this message",
						Attrs:   moja.OnClick(moja.Post("edit").Then(moja.Focus("#example-ask-text"))),
					}) {
						@ui.Icon(ui.IconProps{Name: "pencil"})
					}
				}
			}
		}
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-ask", Value: p.editing},
			OnSubmit: moja.Post("ask"),
		})
	</div>
}
```

### A form field with a limit

`field` gives the name and the errors. The server counts as you write.

```elixir
defmodule MyAppWeb.PromptInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.PromptInput

  @limit 80

  @impl true
  def mount(socket), do: {:ok, assign(socket, form: ask_form(%{}), sent: false)}

  defp ask_form(params) do
    errors =
      if String.length(params["question"] || "") > @limit,
        do: [question: {"too long", []}],
        else: []

    to_form(params, as: :chat, errors: errors)
  end

  @impl true
  def handle_event("change", %{"chat" => params}, socket),
    do: {:noreply, assign(socket, form: ask_form(params), sent: false)}

  def handle_event("ask", %{"chat" => params}, socket) do
    case ask_form(params) do
      %{errors: []} -> {:noreply, assign(socket, form: ask_form(%{}), sent: true)}
      form -> {:noreply, assign(socket, form: form)}
    end
  end

  @impl true
  def render(assigns) do
    text = assigns.form[:question].value || ""
    assigns = assign(assigns, left: @limit - String.length(text))

    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-2">
      <.prompt_input
        id={"#{@id}-ask"}
        field={@form[:question]}
        on_submit="ask"
        on_change="change"
        target={@myself}
        placeholder="A short question"
      />
      <p
        id={"#{@id}-left"}
        role="status"
        class={["text-sm", if(@left < 0, do: "text-destructive", else: "text-muted-foreground")]}
      >
        {cond do
          @sent -> "Sent."
          @left < 0 -> gettext("Too long by %{count}", count: -@left)
          @left <= 20 -> gettext("%{count} left", count: @left)
          true -> "Up to 80 characters"
        end}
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
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPromptInputForm() Example { return &promptInputForm{} }

type promptInputForm struct {
	question string
	sent     bool
}

func (f *promptInputForm) handle(e *Event) {
	q := e.get("chat[question]")
	switch e.Name {
	case "change":
		f.question = q
		f.sent = false
	case "ask":
		if utf8.RuneCountInString(q) <= 80 {
			f.question = ""
			f.sent = true
		} else {
			f.question = q
		}
	}
}

templ (f *promptInputForm) view() {
	{{
		left := 80 - utf8.RuneCountInString(f.question)
		invalid := left < 0
		statusCls := "text-muted-foreground"
		if invalid {
			statusCls = "text-destructive"
		}
	}}
	<div id="example" class="grid w-full max-w-lg gap-2">
		@ui.PromptInput(ui.PromptInputProps{
			Control: ui.Control{
				ID:      "example-ask",
				Name:    "chat[question]",
				Value:   f.question,
				Invalid: invalid,
			},
			OnSubmit:    moja.Post("ask"),
			OnChange:    moja.Post("change"),
			Placeholder: "A short question",
		})
		<p id="example-left" role="status" class={ moja.CN("text-sm", statusCls) }>
			if f.sent {
				Sent.
			} else if left < 0 {
				{ fmt.Sprintf("Too long by %v", -left) }
			} else if left <= 20 {
				{ fmt.Sprintf("%v left", left) }
			} else {
				Up to 80 characters
			}
		</p>
	</div>
}
```

### Busy and disabled

Busy with a stop button, busy without one, and closed for writing.

```elixir
defmodule MyAppWeb.PromptInputStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <.prompt_input
        id={"#{@id}-stop"}
        on_submit="ask"
        on_stop="stop"
        target={@myself}
        busy
        label="Message, can be stopped"
      />
      <.prompt_input
        id={"#{@id}-wait"}
        on_submit="ask"
        target={@myself}
        busy
        label="Message, must wait"
      />
      <.prompt_input
        id={"#{@id}-closed"}
        on_submit="ask"
        target={@myself}
        disabled
        label="Message, closed"
        placeholder="This conversation is closed"
      />
    </div>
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

func openPromptInputStates() Example { return &promptInputStates{} }

type promptInputStates struct{}

func (s *promptInputStates) handle(*Event) {}

templ (s *promptInputStates) view() {
	<div id="example" class="grid w-full max-w-lg gap-4">
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-stop"},
			OnSubmit: moja.Post("ask"),
			OnStop:   moja.Post("stop"),
			Busy:     true,
			Label:    "Message, can be stopped",
		})
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-wait"},
			OnSubmit: moja.Post("ask"),
			Busy:     true,
			Label:    "Message, must wait",
		})
		@ui.PromptInput(ui.PromptInputProps{
			Control:     ui.Control{ID: "example-closed", Disabled: true},
			OnSubmit:    moja.Post("ask"),
			Label:       "Message, closed",
			Placeholder: "This conversation is closed",
		})
	</div>
}
```

### Right to left

The tools and the button change sides with the page.

```elixir
defmodule MyAppWeb.PromptInputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def handle_event("ask", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-lg">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        target={@myself}
        label="رسالة"
        placeholder="اكتب رسالة…"
        send_label="إرسال"
      >
        <:tools>
          <.input_group_button size="icon-sm" label="إضافة ملف"><.icon name="paperclip" /></.input_group_button>
        </:tools>
      </.prompt_input>
    </div>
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

func openPromptInputRtl() Example { return &promptInputRTL{} }

type promptInputRTL struct{}

func (r *promptInputRTL) handle(*Event) {}

templ (r *promptInputRTL) view() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-lg">
		@ui.PromptInput(ui.PromptInputProps{
			Control:     ui.Control{ID: "example-ask"},
			OnSubmit:    moja.Post("ask"),
			Label:       "رسالة",
			Placeholder: "اكتب رسالة…",
			SendLabel:   "إرسال",
			Tools:       promptInputRTLTools(),
		})
	</div>
}

templ promptInputRTLTools() {
	@ui.InputGroupButton(ui.InputGroupButtonProps{Size: "icon-sm", Label: "إضافة ملف"}) {
		@ui.Icon(ui.IconProps{Name: "paperclip"})
	}
}
```

## About

Markup plus a colocated hook (`phx-hook=".PromptInput"`), no UI SDK. It is a
form around an `input_group`: the text, a row of tools under it, and the
button.

    <.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@answering} />

`on_submit` receives the form: `%{"prompt" => text}`, under `name` when you
set one. A text of only spaces is not sent.

### While the answer comes

Set `busy` while the assistant works. With `on_stop` the send button is then a
stop button; without it, it is disabled. The person can go on writing: `Enter`
sends nothing until `busy` is off, and the text stays.

### Who owns the text

The browser does. The field is emptied when the server has received the text,
not before: when the connection is lost on the way, the text is still there.
A server update or a new connection does not change what is being written.

`value` puts a text in the field, such as an earlier message to change. It is
written there when `value` changes, not on every update.

### Tools and files

`tools` is the row beside the button: a button that adds a file, a menu of
models. `header` is above the text, for the files that were added. Both are
inside the form, so a `live_file_input` works there; it needs `on_change`. Set
`allow_empty` when there are files, so that they can be sent without a text.

## API Reference

### `<.prompt_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. The form's id; the field is `<id>-text`. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field. Gives name, value and the errors' state. |
| `name` | `string` | `—` | The name the text is sent under. `prompt`, or the field's. |
| `value` | `string` | `—` | Puts this text in the field when it changes. The browser owns the text after that. |
| `placeholder` | `string` | `nil` | Shown while the field is empty. Defaults to the translated "Write a message…". |
| `label` | `string` | `nil` | The field's name for a screen reader. Defaults to the translated "Message". |
| `on_submit` (Required) | `any` | `—` | Event name or `%JS{}`, as `phx-submit`; receives the form. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, as `phx-change`. A `live_file_input` inside needs it. |
| `on_stop` | `any` | `nil` | Event name or `%JS{}` of the stop button, which is there while `busy`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `busy` | `boolean` | `false` | The assistant is working: nothing can be sent. |
| `disabled` | `boolean` | `false` | Nothing can be written or sent. |
| `allow_empty` | `boolean` | `false` | Sends without a text too, such as when files are added. |
| `rows` | `integer` | `2` | The lines it starts with. It grows with the text. |
| `send_label` | `string` | `nil` | Defaults to the translated "Send". |
| `stop_label` | `string` | `nil` | Defaults to the translated "Stop". |
| `class` | `any` | `nil` | Merged onto the frame, the `input_group`. |
| `rest` | `global` | `—` | Spread on the form: `phx-drop-target`, `data-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `header` |  | Above the text, such as the files that were added. |
| `tools` |  | Beside the button: `input_group_button`s and menus. |

## API Reference (Go)

### `ui.PromptInput`

`PromptInput(p PromptInputProps)`

PromptInput renders the form around an InputGroup wired to the PromptInput hook.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Placeholder` | `string` | Shown while the field is empty. Defaults to the translated "Write a message…". |
| `Label` | `string` | The field's name for a screen reader. Defaults to the translated "Message". |
| `OnSubmit` | `moja.JS` | OnSubmit is required: the form submit event. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnStop` | `moja.JS` | OnStop is the click event for the stop button shown while Busy. |
| `Busy` | `bool` | The assistant is working: nothing can be sent. |
| `AllowEmpty` | `bool` | Sends without a text too, such as when files are added. |
| `Rows` | `int` | Rows is the starting line count. Defaults to 2. |
| `SendLabel` | `string` | Defaults to the translated "Send". |
| `StopLabel` | `string` | Defaults to the translated "Stop". |
| `Header` | `templ.Component` | Above the text, such as the files that were added. |
| `Tools` | `templ.Component` |  |
| `Class` | `string` | Class is merged onto the inner InputGroup frame. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the outer form element. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Enter` | Sends the text. On a touch screen's keyboard it is a new line |
| `Shift+Enter` | A new line |
| `Tab` | Moves to the tools and to the button |
