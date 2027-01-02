# Rich Text

A text editor with headings, lists, links, pictures, tables, a / menu and mentions, and the part that shows what was written.

```elixir
defmodule MyAppWeb.RichTextBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  def mount(socket), do: {:ok, assign(socket, form: note(body()), saved: nil)}

  def handle_event("validate", %{"note" => params}, socket),
    do: {:noreply, assign(socket, :form, note(RichText.cast(params["body"])))}

  def handle_event("save", %{"note" => params}, socket) do
    body = RichText.cast(params["body"])
    {:noreply, assign(socket, form: note(body), saved: body)}
  end

  defp note(body), do: to_form(%{"body" => body}, as: "note", id: "rich-basic")

  defp body do
    %{
      "type" => "doc",
      "content" => [
        heading("Before we open"),
        line([
          text("The doors open at eight." <> " "),
          text("Everyone comes at half past seven.", ["bold"])
        ]),
        %{
          "type" => "taskList",
          "content" => [
            task("Turn on the lights", true),
            task("Count the cash", false)
          ]
        }
      ]
    }
  end

  defp heading(words),
    do: %{"type" => "heading", "attrs" => %{"level" => 2}, "content" => [text(words)]}

  defp line(content), do: %{"type" => "paragraph", "content" => content}

  defp task(words, done),
    do: %{
      "type" => "taskItem",
      "attrs" => %{"checked" => done},
      "content" => [line([text(words)])]
    }

  defp text(words, marks \\ []),
    do: %{"type" => "text", "text" => words, "marks" => for(mark <- marks, do: %{"type" => mark})}

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <.form
        for={@form}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:body]} label="Note for the team">
          <.rich_text
            {c}
            placeholder="Write something, or type / for the parts…"
            content_class="min-h-48"
          />
        </.field>
        <.button type="submit" class="justify-self-start">Save</.button>
      </.form>
      <section
        :if={@saved}
        id={"#{@id}-saved"}
        aria-label="Saved"
        class="rounded-md border p-4"
      >
        <.rich_text_content value={@saved} />
      </section>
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
	"encoding/json"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openRichTextBasic() Example { return &richTextBasic{} }

type richTextBasic struct {
	edited bool
	body   moja.RichText
	saved  moja.RichText
	hasSav bool
}

func (b *richTextBasic) handle(e *Event) {
	b.edited = true
	b.body = moja.ReadRichText(e.get("note[body]"))
	if e.Name == "save" {
		b.saved = b.body
		b.hasSav = true
	}
}

templ (b *richTextBasic) view() {
	{{
		doc := b.body
		if !b.edited {
			doc = richTextBasicBody(ctx)
		}
		field := ui.FieldProps{
			ID:    "rich-basic_body",
			Name:  "note[body]",
			Value: doc.JSON(),
			Label: "Note for the team",
		}
	}}
	<div id="example" class="grid w-full max-w-2xl gap-6">
		<form
			id="rich-basic"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.RichText(ui.RichTextProps{
					Control:      field.Control(),
					Doc:          doc,
					Placeholder:  "Write something, or type / for the parts…",
					ContentClass: "min-h-48",
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "justify-self-start"}) {
				Save
			}
		</form>
		if b.hasSav && !b.saved.IsZero() {
			<section
				id="example-saved"
				aria-label="Saved"
				class="rounded-md border p-4"
			>
				@ui.RichTextContent(ui.RichTextContentProps{Value: b.saved})
			</section>
		}
	</div>
}

func richTextDoc(doc map[string]any) moja.RichText {
	b, _ := json.Marshal(doc)
	return moja.ReadRichText(string(b))
}

func richTextBasicBody(ctx context.Context) moja.RichText {
	return richTextDoc(map[string]any{
		"type": "doc",
		"content": []any{
			map[string]any{
				"type":  "heading",
				"attrs": map[string]any{"level": 2},
				"content": []any{
					map[string]any{"type": "text", "text": "Before we open"},
				},
			},
			map[string]any{
				"type": "paragraph",
				"content": []any{
					map[string]any{"type": "text", "text": "The doors open at eight." + " "},
					map[string]any{
						"type":  "text",
						"text":  "Everyone comes at half past seven.",
						"marks": []any{map[string]any{"type": "bold"}},
					},
				},
			},
			map[string]any{
				"type": "taskList",
				"content": []any{
					map[string]any{
						"type":  "taskItem",
						"attrs": map[string]any{"checked": true},
						"content": []any{
							map[string]any{
								"type":    "paragraph",
								"content": []any{map[string]any{"type": "text", "text": "Turn on the lights"}},
							},
						},
					},
					map[string]any{
						"type":  "taskItem",
						"attrs": map[string]any{"checked": false},
						"content": []any{
							map[string]any{
								"type":    "paragraph",
								"content": []any{map[string]any{"type": "text", "text": "Count the cash"}},
							},
						},
					},
				},
			},
		},
	})
}
```

## Installation

```bash
mix moja_ui.add rich_text
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.rich_text id="note" name="note" label="Note" />
```

The form sends the text as a document. Read it with `MojaUI.RichText.cast/1`, which keeps only what is allowed, and store its answer. Then show it anywhere, without JavaScript:

```heex
<.rich_text_content value={%{"type" => "doc", "content" => []}}>Nothing yet</.rich_text_content>
```

Choose the tools for the place. A comment needs few, and what is not in the list cannot be typed or pasted either:

```heex
<.rich_text id="comment" name="comment" label="Comment" tools={~w(bold italic link)} limit={500} counter />
```

## Accessibility

The toolbar is one stop for `Tab`, and `Alt+F10` goes to it from the text. In a list or a table `Tab` has a use of its own: press `Escape` first to leave the editor with it.

## Examples

### Mentions

Type @ and a name. The server looks for the people while you type.

```elixir
defmodule MyAppWeb.RichTextMentions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  @people [
    {"amina", "Amina Said"},
    {"baraka", "Baraka John"},
    {"chausiku", "Chausiku Ally"},
    {"daudi", "Daudi Peter"},
    {"eshe", "Eshe Omari"},
    {"faraji", "Faraji Musa"},
    {"goma", "Goma Hassan"},
    {"hadija", "Hadija Rajabu"}
  ]

  def mount(socket), do: {:ok, assign(socket, people: [], told: [])}

  def handle_event("people", %{"query" => query}, socket) do
    query = String.downcase(query)

    found =
      for {id, name} <- @people, String.contains?(String.downcase(name), query) do
        %{id: id, label: name, description: role(id)}
      end

    {:noreply, assign(socket, :people, Enum.take(found, 5))}
  end

  def handle_event("change", %{"message" => message}, socket) do
    names = Map.new(@people)
    told = for id <- RichText.mentions(message), name = names[id], do: name
    {:noreply, assign(socket, :told, told)}
  end

  defp role(id) when id in ~w(amina daudi hadija), do: "Shop"
  defp role(_id), do: "Office"

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="grid w-full max-w-lg gap-3">
      <.rich_text
        id={"#{@id}-message"}
        name="message"
        label="Message"
        placeholder="Type @ to tell someone…"
        tools={~w(bold italic | bullets tasks)}
        mentions={@people}
        on_mention="people"
        target={@myself}
        debounce="100"
      />
      <p id={"#{@id}-told"} role="status" class="text-sm text-muted-foreground">
        {if @told == [],
          do: "Nobody is told yet.",
          else: gettext("Will be told: %{names}", names: Enum.join(@told, ", "))}
      </p>
    </form>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openRichTextMentions() Example { return &richTextMentions{people: []ui.RichTextMention{}} }

type richTextMentions struct {
	people []ui.RichTextMention
	told   []string
}

func (m *richTextMentions) handle(e *Event) {
	switch e.Name {
	case "people":
		query := strings.ToLower(e.get("query"))
		found := make([]ui.RichTextMention, 0, 5)
		for _, p := range richTextPeople {
			if strings.Contains(strings.ToLower(p[1]), query) {
				role := "Office"
				if p[0] == "amina" || p[0] == "daudi" || p[0] == "hadija" {
					role = "Shop"
				}
				found = append(found, ui.RichTextMention{ID: p[0], Label: p[1], Description: role})
				if len(found) == 5 {
					break
				}
			}
		}
		m.people = found
	case "change":
		names := make(map[string]string, len(richTextPeople))
		for _, p := range richTextPeople {
			names[p[0]] = p[1]
		}
		doc := moja.ReadRichText(e.get("message"))
		var told []string
		for _, id := range doc.Mentions() {
			if name, ok := names[id]; ok {
				told = append(told, name)
			}
		}
		m.told = told
	}
}

templ (m *richTextMentions) view() {
	<form id="example" { moja.On("change", moja.Post("change"))... } class="grid w-full max-w-lg gap-3">
		@ui.RichText(ui.RichTextProps{
			Control:     ui.Control{ID: "example-message", Name: "message"},
			Label:       "Message",
			Placeholder: "Type @ to tell someone…",
			Tools:       []string{"bold", "italic", "|", "bullets", "tasks"},
			Mentions:    m.people,
			OnMention:   moja.Post("people"),
			Debounce:    "100",
		})
		<p id="example-told" role="status" class="text-sm text-muted-foreground">
			if len(m.told) == 0 {
				Nobody is told yet.
			} else {
				{ fmt.Sprintf("Will be told: %v", strings.Join(m.told, ", ")) }
			}
		</p>
	</form>
}

var richTextPeople = [][2]string{
	{"amina", "Amina Said"},
	{"baraka", "Baraka John"},
	{"chausiku", "Chausiku Ally"},
	{"daudi", "Daudi Peter"},
	{"eshe", "Eshe Omari"},
	{"faraji", "Faraji Musa"},
	{"goma", "Goma Hassan"},
	{"hadija", "Hadija Rajabu"},
}
```

### Tools over the selection

Nothing but the text. Select some words and the tools appear.

```elixir
defmodule MyAppWeb.RichTextFloating do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  def render(assigns) do
    assigns =
      assign(
        assigns,
        :value,
        MojaUI.RichText.from_text(
          "The market is busiest on Saturday morning. Come early, bring a basket, and ask for the price twice."
        )
      )

    ~H"""
    <div id={@id} class="w-full max-w-lg pt-12">
      <.rich_text
        id={"#{@id}-story"}
        name="story"
        label="Story"
        value={@value}
        variant="plain"
        toolbar="floating"
        tools={~w(block | bold italic underline highlight link)}
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

templ richTextFloating() {
	<div id="example" class="w-full max-w-lg pt-12">
		@ui.RichText(ui.RichTextProps{
			Control: ui.Control{ID: "example-story", Name: "story"},
			Label:   "Story",
			Doc:     moja.NewRichText("The market is busiest on Saturday morning. Come early, bring a basket, and ask for the price twice."),
			Variant: "plain",
			Toolbar: "floating",
			Tools:   []string{"block", "|", "bold", "italic", "underline", "highlight", "link"},
		})
	</div>
}
```

### Pictures

Choose a picture, paste it or drop it in. This page keeps no files, so it shows a sample in place of yours.

```elixir
defmodule MyAppWeb.RichTextPictures do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  # The site keeps no file of a visitor: this one stands in its place.
  @sample "/images/blocks/dashboard_simple-light.webp"

  def mount(socket) do
    {:ok,
     allow_upload(socket, :pictures,
       accept: ~w(.png .jpg .jpeg .webp),
       max_file_size: 5_000_000,
       auto_upload: true,
       progress: &stored/3
     )}
  end

  def handle_event("change", _params, socket), do: {:noreply, socket}

  defp stored(:pictures, entry, socket) do
    if entry.done? do
      # An app copies the file to its storage here, and gives the address of the copy.
      url = consume_uploaded_entry(socket, entry, fn _file -> {:ok, @sample} end)

      {:noreply,
       MojaUI.RichText.put_image(socket, "#{socket.assigns.id}-report", url, entry.client_name)}
    else
      {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.rich_text
        id={"#{@id}-report"}
        name="report"
        label="Report"
        placeholder="Write the report, and drop a picture in…"
        tools={~w(bold italic | bullets image)}
        upload={@uploads.pictures}
        variant="filled"
        content_class="min-h-40"
      />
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

func openRichTextPictures() Example {
	return &richTextPictures{
		pictures: moja.NewUpload(moja.UploadOptions{
			Name:        "pictures",
			Accept:      []string{".png", ".jpg", ".jpeg", ".webp"},
			MaxFileSize: 5_000_000,
			Auto:        true,
		}),
	}
}

type richTextPictures struct {
	pictures *moja.Upload
}

func (p *richTextPictures) uploads() []*moja.Upload { return []*moja.Upload{p.pictures} }

func (p *richTextPictures) handle(e *Event) {
	if e.Name == "upload" {
		for _, entry := range p.pictures.Files() {
			e.then(moja.AddRichTextImage("example-report", richTextSampleImage, entry.Name))
			p.pictures.Cancel(entry.Ref)
		}
	}
}

templ (p *richTextPictures) view() {
	<form id="example" { moja.On("change", moja.Post("change"))... } class="w-full max-w-lg">
		@ui.RichText(ui.RichTextProps{
			Control:      ui.Control{ID: "example-report", Name: "report"},
			Label:        "Report",
			Placeholder:  "Write the report, and drop a picture in…",
			Tools:        []string{"bold", "italic", "|", "bullets", "image"},
			Upload:       p.pictures,
			Variant:      "filled",
			ContentClass: "min-h-40",
		})
	</form>
}

const richTextSampleImage = "/images/blocks/dashboard_simple-light.webp"
```

### A comment

A few tools and a limit. What is not in the toolbar cannot be typed or pasted either.

```elixir
defmodule MyAppWeb.RichTextComment do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  def mount(socket) do
    first = RichText.from_text("The new shelves came this morning.")
    {:ok, assign(socket, comments: [{1, first}])}
  end

  def handle_event("send", %{"body" => body}, socket) do
    if RichText.empty?(body) do
      {:noreply, socket}
    else
      comments = socket.assigns.comments
      comments = comments ++ [{length(comments) + 1, RichText.cast(body)}]

      {:noreply,
       socket |> assign(:comments, comments) |> RichText.put("#{socket.assigns.id}-body", nil)}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <ul id={"#{@id}-list"} aria-label="Comments" class="grid gap-2">
        <li :for={{n, body} <- @comments} id={"#{@id}-#{n}"} class="rounded-md bg-muted px-3 py-2">
          <.rich_text_content value={body} />
        </li>
      </ul>
      <form id={"#{@id}-form"} phx-submit="send" phx-target={@myself}>
        <.rich_text
          id={"#{@id}-body"}
          name="body"
          label="Comment"
          placeholder="Write a comment…"
          tools={~w(bold italic link | bullets)}
          slash={false}
          limit={200}
          counter
          content_class="min-h-20"
        >
          <:actions>
            <.button type="submit" size="sm">Send</.button>
          </:actions>
        </.rich_text>
      </form>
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

func openRichTextComment() Example { return &richTextComment{} }

type richTextComment struct {
	added []moja.RichText
}

func (c *richTextComment) handle(e *Event) {
	if e.Name != "send" {
		return
	}
	doc := moja.ReadRichText(e.get("body"))
	if doc.Empty() {
		return
	}
	c.added = append(c.added, doc)
	e.then(moja.SetRichText("example-body", moja.RichText{}))
}

templ (c *richTextComment) view() {
	{{
		comments := make([]moja.RichText, 0, 1+len(c.added))
		comments = append(comments, moja.NewRichText("The new shelves came this morning."))
		comments = append(comments, c.added...)
	}}
	<div id="example" class="grid w-full max-w-lg gap-4">
		<ul id="example-list" aria-label="Comments" class="grid gap-2">
			for i, body := range comments {
				<li id={ "example-" + strconv.Itoa(i+1) } class="rounded-md bg-muted px-3 py-2">
					@ui.RichTextContent(ui.RichTextContentProps{Value: body})
				</li>
			}
		</ul>
		<form id="example-form" { moja.On("submit", moja.Post("send"))... }>
			@ui.RichText(ui.RichTextProps{
				Control:      ui.Control{ID: "example-body", Name: "body"},
				Label:        "Comment",
				Placeholder:  "Write a comment…",
				Tools:        []string{"bold", "italic", "link", "|", "bullets"},
				NoSlash:      true,
				Limit:        200,
				Counter:      true,
				ContentClass: "min-h-20",
				Actions:      richTextCommentSend(),
			})
		</form>
	</div>
}

templ richTextCommentSend() {
	@ui.Button(ui.ButtonProps{Type: "submit", Size: "sm"}) {
		Send
	}
}
```

### Looks

`variant` is `outline`, `filled` or `plain`, and `tools` is yours.

```elixir
defmodule MyAppWeb.RichTextLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-6">
      <.rich_text
        :for={
          {variant, label, tools} <- [
            {"outline", "Outline", ~w(block | bold italic | bullets numbers)},
            {"filled", "Filled", ~w(bold italic strike | quote code)},
            {"plain", "Plain", ~w(bold italic | start center end)}
          ]
        }
        id={"#{@id}-#{variant}"}
        name={variant}
        label={label}
        placeholder={label}
        variant={variant}
        tools={tools}
        content_class="min-h-20"
      />
      <.rich_text
        id={"#{@id}-disabled"}
        name="disabled"
        label="Disabled"
        value={MojaUI.RichText.from_text("This text cannot be changed.")}
        tools={~w(bold italic link)}
        content_class="min-h-0"
        disabled
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

templ richTextLooks() {
	{{
		looks := []struct {
			variant string
			label   string
			tools   []string
		}{
			{"outline", "Outline", []string{"block", "|", "bold", "italic", "|", "bullets", "numbers"}},
			{"filled", "Filled", []string{"bold", "italic", "strike", "|", "quote", "code"}},
			{"plain", "Plain", []string{"bold", "italic", "|", "start", "center", "end"}},
		}
	}}
	<div id="example" class="grid w-full max-w-lg gap-6">
		for _, item := range looks {
			@ui.RichText(ui.RichTextProps{
				Control:      ui.Control{ID: "example-" + item.variant, Name: item.variant},
				Label:        item.label,
				Placeholder:  item.label,
				Variant:      item.variant,
				Tools:        item.tools,
				ContentClass: "min-h-20",
			})
		}
		@ui.RichText(ui.RichTextProps{
			Control:      ui.Control{ID: "example-disabled", Name: "disabled", Disabled: true},
			Label:        "Disabled",
			Doc:          moja.NewRichText("This text cannot be changed."),
			Tools:        []string{"bold", "italic", "link"},
			ContentClass: "min-h-0",
		})
	</div>
}
```

### Only shown

`rich_text_content` writes the tags on the server: it needs no JavaScript and escapes every text.

```elixir
defmodule MyAppWeb.RichTextShow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  defp body do
    %{
      "type" => "doc",
      "content" => [
        node("heading", [text("Delivery")], %{"level" => 2}),
        node("paragraph", [
          text("The lorry leaves at noon." <> " "),
          text("Load it before.", [%{"type" => "highlight"}])
        ]),
        node("orderedList", [
          item("Check the list"),
          item("Weigh the sacks"),
          item("Close the doors")
        ]),
        node("blockquote", [
          node("paragraph", [text("A sack that is open does not travel.")])
        ]),
        node("table", [
          node("tableRow", [
            cell("tableHeader", "Item"),
            cell("tableHeader", "Quantity")
          ]),
          node("tableRow", [
            cell("tableCell", "Rice"),
            cell("tableCell", "24")
          ]),
          node("tableRow", [
            cell("tableCell", "Beans"),
            cell("tableCell", "12")
          ])
        ])
      ]
    }
  end

  defp node(type, content, attrs \\ %{}),
    do: %{"type" => type, "attrs" => attrs, "content" => content}

  defp item(words), do: node("listItem", [node("paragraph", [text(words)])])
  defp cell(type, words), do: node(type, [node("paragraph", [text(words)])])
  defp text(words, marks \\ []), do: %{"type" => "text", "text" => words, "marks" => marks}

  def render(assigns) do
    assigns = assign(assigns, :body, body())

    ~H"""
    <article id={@id} class="w-full max-w-lg">
      <.rich_text_content value={@body} />
    </article>
    """
  end
end
```

```templ
package main

import (
	"context"
	"encoding/json"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

templ richTextShow() {
	<article id="example" class="w-full max-w-lg">
		@ui.RichTextContent(ui.RichTextContentProps{Value: richTextShowBody(ctx)})
	</article>
}

func richTextDoc(doc map[string]any) moja.RichText {
	b, _ := json.Marshal(doc)
	return moja.ReadRichText(string(b))
}

func richTextShowBody(ctx context.Context) moja.RichText {
	para := func(words string) map[string]any {
		return map[string]any{
			"type":    "paragraph",
			"content": []any{map[string]any{"type": "text", "text": words}},
		}
	}
	cell := func(kind, words string) map[string]any {
		return map[string]any{"type": kind, "content": []any{para(words)}}
	}
	return richTextDoc(map[string]any{
		"type": "doc",
		"content": []any{
			map[string]any{
				"type":    "heading",
				"attrs":   map[string]any{"level": 2},
				"content": []any{map[string]any{"type": "text", "text": "Delivery"}},
			},
			map[string]any{
				"type": "paragraph",
				"content": []any{
					map[string]any{"type": "text", "text": "The lorry leaves at noon." + " "},
					map[string]any{
						"type":  "text",
						"text":  "Load it before.",
						"marks": []any{map[string]any{"type": "highlight"}},
					},
				},
			},
			map[string]any{
				"type": "orderedList",
				"content": []any{
					map[string]any{"type": "listItem", "content": []any{para("Check the list")}},
					map[string]any{"type": "listItem", "content": []any{para("Weigh the sacks")}},
					map[string]any{"type": "listItem", "content": []any{para("Close the doors")}},
				},
			},
			map[string]any{
				"type":    "blockquote",
				"content": []any{para("A sack that is open does not travel.")},
			},
			map[string]any{
				"type": "table",
				"content": []any{
					map[string]any{
						"type": "tableRow",
						"content": []any{
							cell("tableHeader", "Item"),
							cell("tableHeader", "Quantity"),
						},
					},
					map[string]any{
						"type": "tableRow",
						"content": []any{
							cell("tableCell", "Rice"),
							cell("tableCell", "24"),
						},
					},
					map[string]any{
						"type": "tableRow",
						"content": []any{
							cell("tableCell", "Beans"),
							cell("tableCell", "12"),
						},
					},
				},
			},
		},
	})
}
```

## About

The value is a document, which `MojaUI.RichText` reads, and not HTML. In a form the editor is a
field like any other and sends the document as JSON:

    <.form for={@form} phx-change="validate" phx-submit="save">
      <.rich_text field={@form[:body]} label="Note" />
    </.form>

    def handle_event("save", %{"note" => params}, socket) do
      body = MojaUI.RichText.cast(params["body"])
      …
    end

    <.rich_text_content value={@note.body} />

`cast/1` keeps only the parts that the editor has, so store its answer and not the text of the
browser. A `:map` column holds it. An empty editor sends an empty text.

The editor inside is Tiptap (MIT), about 160 kB compressed. `mix moja_ui.add` writes its import.
Let esbuild split your file (`--splitting --format=esm`), and it is fetched when the first editor
is on a page; the guide "JavaScript and hooks" shows how. Until then, and without JavaScript, the
text shows and cannot be changed.

### The tools

`tools` is a list of what the toolbar holds, in your order, with `"|"` between groups:

    <.rich_text … tools={~w(bold italic link | bullets numbers)} />

The names: `undo`, `redo`, `block` (text or a heading), `bold`, `italic`, `underline`, `strike`,
`highlight`, `code`, `link`, `image`, `table`, `bullets`, `numbers`, `tasks`, `quote`,
`code_block`, `rule`, `start`, `center` and `end`. What is not in the list cannot be typed or
pasted either: a comment field with four tools stays a plain one.

`toolbar` is `top`, `floating` (over the text that is selected) or `none`. Typing works in all
three: `# ` begins a heading, `- ` a list, `[] ` a task, `> ` a quotation, and `**bold**` is bold.
A `/` at the start of a line opens a list of the parts, unless `slash={false}`.

### People

With `mentions`, a list of `%{id: …, label: …}` (and a `description`, if you like), `@` opens a
list of them. For many people answer `on_mention` instead: it sends `query`, and you assign the
ones found:

    def handle_event("people", %{"query" => query}, socket),
      do: {:noreply, assign(socket, :people, find_people(query))}

`MojaUI.RichText.mentions/1` gives the ids of a text, to tell those people.

### Pictures

`image` asks for an address. With `upload`, a LiveView upload, a person can also choose a file,
paste a picture or drop one in. You store the file and say where it is:

    allow_upload(socket, :pictures,
      accept: ~w(.png .jpg), auto_upload: true, progress: &stored/3)

    def stored(:pictures, %{done?: true} = entry, socket) do
      url = consume_uploaded_entry(socket, entry, &keep/2)
      {:noreply, MojaUI.RichText.put_image(socket, "note_body", url, entry.client_name)}
    end

    def stored(:pictures, _entry, socket), do: {:noreply, socket}

### The value

What the server sets later, such as the empty text after a comment is sent, replaces what is in
the editor. An answer to `phx-change` that repeats what was typed does not, so nothing jumps while
a person writes. To set a text in any case, such as in a form that does not follow the changes:

    {:noreply, MojaUI.RichText.put(socket, "comment_body", nil)}

`limit` stops the text at a number of characters, and `counter` shows how many.

## API Reference

### `<.rich_text>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `—` | Required without `field`. The text itself has the id `ID-text`. |
| `name` | `string` | `—` | The name in the form. With `field`, it comes from the field. |
| `value` | `any` | `—` | The document: a map, or a JSON text. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:body]`. Gives id, name, value and `aria-invalid`. |
| `label` | `string` | `nil` | The accessible name. Inside `<.field>` the visible label does it: leave this out. |
| `placeholder` | `string` | `nil` | Shows while nothing is written. |
| `tools` | `list` | `["undo", "redo", "\|", "block", "\|", "bold", "italic", "underline", "strike", "highlight", "code", "\|", "link", "image", "table", "\|", "bullets", "numbers", "tasks", "quote", "code_block", "rule", "\|", "start", "center", "end"]` | What the toolbar holds and the text may have, in this order; `"\|"` begins a group. |
| `toolbar` | `"top" \| "floating" \| "none"` | `"top"` |  |
| `slash` | `boolean` | `true` | A `/` at the start of a line opens a list of parts. |
| `mentions` | `list` | `nil` | Who `@` offers: maps with `id`, `label` and, if you like, `description`. |
| `on_mention` | `any` | `nil` | Event name or `%JS{}`. Sends `query` while a person types after `@`; assign `mentions`. |
| `upload` | `any` | `nil` | `@uploads.name`, for pictures from a file, the clipboard or a drop. |
| `limit` | `integer` | `nil` | How many characters the text may have. |
| `counter` | `boolean` | `false` | Shows the number of characters under the text. |
| `variant` | `"outline" \| "filled" \| "plain"` | `"outline"` |  |
| `disabled` | `boolean` | `false` |  |
| `debounce` | `any` | `"300"` | `phx-debounce` of the field. |
| `target` | `any` | `nil` | `phx-target` of `on_mention`. |
| `class` | `any` | `nil` |  |
| `content_class` | `any` | `nil` | For the text: `min-h-60`, or `max-h-80 overflow-y-auto` to scroll inside. |
| `rest` | `global` | `—` | `aria-describedby` goes to the text, and everything else to the root. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `actions` |  | Buttons at the end of the bottom line, such as "Send". |

### `<.rich_text_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` | The document: a map, or a JSON text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | In place of an empty text. |

## API Reference (Go)

### `ui.RichText`

`RichText(p RichTextProps)`

RichText renders a rich-text editor backed by a hidden JSON form input.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Doc` | `moja.RichText` | Doc is the document value. When zero, Control.Value (JSON) is read instead. |
| `Label` | `string` | Label is the accessible name when the editor is not inside a Field. |
| `Placeholder` | `string` | Shows while nothing is written. |
| `Tools` | `[]string` | Tools lists toolbar tools and allowed marks/blocks, with "\|" between groups. Nil uses the default set of tools. |
| `Toolbar` | `string` | top (default), floating or none. |
| `NoSlash` | `bool` | NoSlash disables the "/" command menu at the start of a line. |
| `Mentions` | `[]RichTextMention` | Mentions enables "@" mentions with these people (a non-nil empty slice enables mentions without initial entries). |
| `OnMention` | `moja.JS` | OnMention is sent with query as the person types after "@". |
| `Upload` | `*moja.Upload` | Upload enables picture uploads from file choice, paste or drop. |
| `Limit` | `int` | Limit bounds the number of characters when > 0. |
| `Counter` | `bool` | Counter shows the character count under the editor. |
| `Variant` | `string` | outline (default), filled or plain. |
| `Debounce` | `string` | Debounce is phx-debounce on the hidden input ("300" by default). |
| `Form` | `string` | Form associates the hidden input with a form by id. |
| `Required` | `bool` |  |
| `Class` | `string` | More classes. They win over its own. |
| `ContentClass` | `string` | ContentClass is applied to the editable text surface. |
| `Actions` | `templ.Component` | Actions renders controls at the end of the bottom bar. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.RichTextContent`

`RichTextContent(p RichTextContentProps)`

RichTextContent renders a sanitized RichText document as HTML, or its children when the document is empty.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `moja.RichText` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.RichTextMention`

RichTextMention is one person offered by @ in RichText.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Description` | `string` |  |

## Keyboard

Pattern: Toolbar

| Key | Action |
| --- | --- |
| `Tab` | Moves from the toolbar into the text and on to the next field. In a list it moves the item in, in a table to the next cell |
| `ArrowLeft`, `ArrowRight` | In the toolbar, move between the tools |
| `Home`, `End` | In the toolbar, move to the first or the last tool |
| `Control+B`, `Control+I`, `Control+U` | Bold, italic, underline |
| `Control+K` | Opens the field for a link |
| `Control+Z`, `Control+Shift+Z` | Undo and redo |
| `Alt+F10` | Moves from the text to the toolbar |
| `/`, `@` | Open the list of parts, and of people |
| `ArrowUp`, `ArrowDown`, `Enter` | In such a list, move and choose |
| `Escape` | Closes the list or the field for a link; in the toolbar, goes back to the text. In a list or a table, the next `Tab` leaves the editor |
