# Scroll Spy

A list of links to the sections of a page that marks the one in view, with a mark that slides.

```elixir
defmodule MyAppWeb.ScrollSpyBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections(), tick: assigns[:tick] || 0)

    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-2xl gap-6 sm:grid-cols-[10rem_1fr]">
      <.scroll_spy
        id="lease-spy"
        title="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#lease-text"
        offset={24}
      />
      <div
        id="lease-text"
        tabindex="0"
        role="region"
        aria-label="House rules"
        class="h-72 overflow-y-auto rounded-lg border px-5"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-5">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div :if={id in ["lease-rent", "lease-deposit"]} class="h-40 rounded-md bg-muted"></div>
        </section>
      </div>
    </div>
    """
  end

  defp sections do
    [
      {"lease-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"lease-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"lease-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"lease-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"lease-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openScrollSpyBasic() Example { return &scrollSpyBasic{} }

type scrollSpyBasic struct{ count int }

func (s *scrollSpyBasic) tick(n int) { s.count = n }

templ (s *scrollSpyBasic) view() {
	{{ sections := scrollSpySections(ctx, "lease") }}
	<div id="example" data-tick={ strconv.Itoa(s.count) } class="grid w-full max-w-2xl gap-6 sm:grid-cols-[10rem_1fr]">
		@ui.ScrollSpy(ui.ScrollSpyProps{
			ID:     "lease-spy",
			Title:  "House rules",
			Items:  scrollSpyItems(sections),
			Root:   "#lease-text",
			Offset: new(24),
		})
		<div
			id="lease-text"
			tabindex="0"
			role="region"
			aria-label="House rules"
			class="h-72 overflow-y-auto rounded-lg border px-5"
		>
			for _, sec := range sections {
				<section id={ sec.id } class="grid gap-2 py-5">
					<h3 class="font-medium">{ sec.label }</h3>
					<p class="text-sm text-muted-foreground">{ sec.text }</p>
					if sec.id == "lease-rent" || sec.id == "lease-deposit" {
						<div class="h-40 rounded-md bg-muted"></div>
					}
				</section>
			}
		</div>
	</div>
}

type scrollSpySection struct {
	id, label, text string
}

func scrollSpySections(ctx context.Context, prefix string) []scrollSpySection {
	return []scrollSpySection{
		{prefix + "-rent", "Rent", "The rent is paid before the fifth of the month, by phone or at the office."},
		{prefix + "-deposit", "Deposit", "The deposit is one month's rent. It comes back when the keys do."},
		{prefix + "-repairs", "Repairs", "Tell us what is broken. Water and power come first, the same day."},
		{prefix + "-guests", "Guests", "Guests are welcome. Tell the guard who stays the night."},
		{prefix + "-leaving", "Leaving", "Give notice a month before, and we look at the rooms together."},
	}
}

func scrollSpyItems(sections []scrollSpySection) []ui.ScrollSpyItem {
	items := make([]ui.ScrollSpyItem, len(sections))
	for i, s := range sections {
		items[i] = ui.ScrollSpyItem{Label: s.label, ID: s.id}
	}
	return items
}
```

## Installation

```bash
mix moja_ui.add scroll_spy
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Each item is a label and the `id` of its section.

```heex
<.scroll_spy id="contents" title="On this page" items={[{"Rent", "rent"}, {"Repairs", "repairs"}]} />

<section id="rent" class="scroll-mt-24">
  <h2>Rent</h2>
</section>
<section id="repairs" class="scroll-mt-24">
  <h2>Repairs</h2>
</section>
```

## In a box that scrolls

Give `root` the selector of the box, and an `offset` that fits it. Without `root` the list follows the page.

```heex
<.scroll_spy id="rules" root="#rules-text" offset={24} label="House rules" items={[{"Guests", "guests"}]} />

<div id="rules-text" tabindex="0" role="region" aria-label="The text" class="h-64 overflow-y-auto">
  <section id="guests">
    <h2>Guests</h2>
  </section>
</div>
```

## A header that stays

A fixed header covers the heading that a link goes to. Give the sections a scroll margin, such as `scroll-mt-24`, and keep `offset` at least that large.

## Examples

### In a row

A row above the text. On a phone it scrolls sideways and keeps the marked link in sight.

```elixir
defmodule MyAppWeb.ScrollSpyHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: nil)}

  @impl true
  def handle_event("section", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections())

    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <.scroll_spy
        id="row-spy"
        orientation="horizontal"
        label="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#row-text"
        offset={24}
        on_change="section"
        target={@myself}
      />
      <div
        id="row-text"
        tabindex="0"
        role="region"
        aria-label="The text"
        class="h-64 overflow-y-auto"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-4">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div class="h-32 rounded-md bg-muted"></div>
        </section>
      </div>
      <p class="text-xs text-muted-foreground">
        On the server: <code id={"#{@id}-kept"}>{@value}</code>
      </p>
    </div>
    """
  end

  defp sections do
    [
      {"row-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"row-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"row-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"row-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"row-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openScrollSpyHorizontal() Example { return &scrollSpyHorizontal{} }

type scrollSpyHorizontal struct{ value string }

func (s *scrollSpyHorizontal) handle(e *Event) {
	if e.Name == "section" {
		s.value = e.get("value")
	}
}

templ (s *scrollSpyHorizontal) view() {
	{{ sections := scrollSpySections(ctx, "row") }}
	<div id="example" class="grid w-full max-w-xs gap-3">
		@ui.ScrollSpy(ui.ScrollSpyProps{
			ID:          "row-spy",
			Orientation: "horizontal",
			Label:       "House rules",
			Items:       scrollSpyItems(sections),
			Root:        "#row-text",
			Offset:      new(24),
			OnChange:    moja.Post("section"),
		})
		<div
			id="row-text"
			tabindex="0"
			role="region"
			aria-label="The text"
			class="h-64 overflow-y-auto"
		>
			for _, sec := range sections {
				<section id={ sec.id } class="grid gap-2 py-4">
					<h3 class="font-medium">{ sec.label }</h3>
					<p class="text-sm text-muted-foreground">{ sec.text }</p>
					<div class="h-32 rounded-md bg-muted"></div>
				</section>
			}
		</div>
		<p class="text-xs text-muted-foreground">
			On the server: <code id="example-kept">{ s.value }</code>
		</p>
	</div>
}

type scrollSpySection struct {
	id, label, text string
}

func scrollSpySections(ctx context.Context, prefix string) []scrollSpySection {
	return []scrollSpySection{
		{prefix + "-rent", "Rent", "The rent is paid before the fifth of the month, by phone or at the office."},
		{prefix + "-deposit", "Deposit", "The deposit is one month's rent. It comes back when the keys do."},
		{prefix + "-repairs", "Repairs", "Tell us what is broken. Water and power come first, the same day."},
		{prefix + "-guests", "Guests", "Guests are welcome. Tell the guard who stays the night."},
		{prefix + "-leaving", "Leaving", "Give notice a month before, and we look at the rooms together."},
	}
}

func scrollSpyItems(sections []scrollSpySection) []ui.ScrollSpyItem {
	items := make([]ui.ScrollSpyItem, len(sections))
	for i, s := range sections {
		items[i] = ui.ScrollSpyItem{Label: s.label, ID: s.id}
	}
	return items
}
```

### Marks and sizes

A line, a line that fills, and a soft box, in three sizes.

```elixir
defmodule MyAppWeb.ScrollSpyLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <div class="grid grid-cols-3 gap-6">
        <.scroll_spy
          :for={{variant, size} <- [{"line", "sm"}, {"fill", "default"}, {"soft", "lg"}]}
          id={"look-#{variant}"}
          variant={variant}
          size={size}
          label={"#House rules (#{variant})"}
          items={for {id, label, _text} <- @sections, do: {label, id}}
          root="#look-text"
          offset={24}
        />
      </div>
      <.scroll_spy
        id="look-row"
        variant="soft"
        orientation="horizontal"
        label="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#look-text"
        offset={24}
      />
      <div
        id="look-text"
        tabindex="0"
        role="region"
        aria-label="The text"
        class="h-56 overflow-y-auto rounded-lg border px-5"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-5">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div class="h-32 rounded-md bg-muted"></div>
        </section>
      </div>
    </div>
    """
  end

  defp sections do
    [
      {"look-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"look-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"look-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"look-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"look-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollSpyLooks() {
	{{
		sections := scrollSpySections(ctx, "look")
		items := scrollSpyItems(sections)
		combos := []struct{ variant, size string }{
			{"line", "sm"},
			{"fill", "default"},
			{"soft", "lg"},
		}
	}}
	<div id="example" class="grid w-full max-w-2xl gap-6">
		<div class="grid grid-cols-3 gap-6">
			for _, c := range combos {
				@ui.ScrollSpy(ui.ScrollSpyProps{
					ID:      "look-" + c.variant,
					Variant: c.variant,
					Size:    c.size,
					Label:   "House rules" + " (" + c.variant + ")",
					Items:   items,
					Root:    "#look-text",
					Offset:  new(24),
				})
			}
		</div>
		@ui.ScrollSpy(ui.ScrollSpyProps{
			ID:          "look-row",
			Variant:     "soft",
			Orientation: "horizontal",
			Label:       "House rules",
			Items:       items,
			Root:        "#look-text",
			Offset:      new(24),
		})
		<div
			id="look-text"
			tabindex="0"
			role="region"
			aria-label="The text"
			class="h-56 overflow-y-auto rounded-lg border px-5"
		>
			for _, sec := range sections {
				<section id={ sec.id } class="grid gap-2 py-5">
					<h3 class="font-medium">{ sec.label }</h3>
					<p class="text-sm text-muted-foreground">{ sec.text }</p>
					<div class="h-32 rounded-md bg-muted"></div>
				</section>
			}
		</div>
	</div>
}

type scrollSpySection struct {
	id, label, text string
}

func scrollSpySections(ctx context.Context, prefix string) []scrollSpySection {
	return []scrollSpySection{
		{prefix + "-rent", "Rent", "The rent is paid before the fifth of the month, by phone or at the office."},
		{prefix + "-deposit", "Deposit", "The deposit is one month's rent. It comes back when the keys do."},
		{prefix + "-repairs", "Repairs", "Tell us what is broken. Water and power come first, the same day."},
		{prefix + "-guests", "Guests", "Guests are welcome. Tell the guard who stays the night."},
		{prefix + "-leaving", "Leaving", "Give notice a month before, and we look at the rooms together."},
	}
}

func scrollSpyItems(sections []scrollSpySection) []ui.ScrollSpyItem {
	items := make([]ui.ScrollSpyItem, len(sections))
	for i, s := range sections {
		items[i] = ui.ScrollSpyItem{Label: s.label, ID: s.id}
	}
	return items
}
```

### The whole page, with levels

Without `root` it follows the page. A map with a level sets a section in under the one before.

```elixir
defmodule MyAppWeb.ScrollSpyPage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        items: [
          %{label: "Before you move in", id: "page-before", level: 1},
          %{label: "Keys", id: "page-keys", level: 2},
          %{label: "Meters", id: "page-meters", level: 2},
          %{label: "While you live here", id: "page-while", level: 1},
          %{label: "Repairs", id: "page-repairs", level: 2},
          %{label: "Leaving", id: "page-leaving", level: 1}
        ]
      )

    ~H"""
    <div id={@id} class="grid w-full max-w-3xl grid-cols-[1fr_12rem] gap-8">
      <div class="grid gap-10">
        <section :for={item <- @items} id={item.id} class="grid scroll-mt-6 gap-3">
          <h3 class={["font-medium", item.level == 1 && "text-lg"]}>{item.label}</h3>
          <div class="h-72 rounded-lg bg-muted"></div>
        </section>
      </div>
      <div>
        <.scroll_spy
          id="page-spy"
          title="On this page"
          variant="fill"
          items={@items}
          class="sticky top-6"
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

templ scrollSpyPage() {
	{{
		items := []ui.ScrollSpyItem{
			{Label: "Before you move in", ID: "page-before", Level: 1},
			{Label: "Keys", ID: "page-keys", Level: 2},
			{Label: "Meters", ID: "page-meters", Level: 2},
			{Label: "While you live here", ID: "page-while", Level: 1},
			{Label: "Repairs", ID: "page-repairs", Level: 2},
			{Label: "Leaving", ID: "page-leaving", Level: 1},
		}
	}}
	<div id="example" class="grid w-full max-w-3xl grid-cols-[1fr_12rem] gap-8">
		<div class="grid gap-10">
			for _, item := range items {
				<section id={ item.ID } class="grid scroll-mt-6 gap-3">
					<h3 class={ "font-medium", templ.KV("text-lg", item.Level == 1) }>{ item.Label }</h3>
					<div class="h-72 rounded-lg bg-muted"></div>
				</section>
			}
		</div>
		<div>
			@ui.ScrollSpy(ui.ScrollSpyProps{
				ID:      "page-spy",
				Title:   "On this page",
				Variant: "fill",
				Items:   items,
				Class:   "sticky top-6",
			})
		</div>
	</div>
}
```

### Right to left

The line stands on the right, and the row begins there.

```elixir
defmodule MyAppWeb.ScrollSpyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        sections: [
          {"الإيجار", "rtl-rent"},
          {"التأمين", "rtl-deposit"},
          {"الإصلاحات", "rtl-repairs"},
          {"الضيوف", "rtl-guests"}
        ]
      )

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-lg gap-4">
      <.scroll_spy
        id="rtl-row"
        orientation="horizontal"
        label="أقسام في صف"
        items={@sections}
        root="#rtl-text"
        offset={24}
      />
      <div class="grid grid-cols-[8rem_1fr] gap-4">
        <.scroll_spy
          id="rtl-list"
          label="الأقسام"
          items={@sections}
          root="#rtl-text"
          offset={24}
        />
        <div
          id="rtl-text"
          tabindex="0"
          role="region"
          aria-label="النص"
          class="h-56 overflow-y-auto rounded-lg border px-4"
        >
          <section :for={{label, id} <- @sections} id={id} class="grid gap-2 py-4">
            <h3 class="font-medium">{label}</h3>
            <div class="h-32 rounded-md bg-muted"></div>
          </section>
        </div>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ scrollSpyRtl() {
	{{
		items := []ui.ScrollSpyItem{
			{Label: "الإيجار", ID: "rtl-rent"},
			{Label: "التأمين", ID: "rtl-deposit"},
			{Label: "الإصلاحات", ID: "rtl-repairs"},
			{Label: "الضيوف", ID: "rtl-guests"},
		}
	}}
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-lg gap-4">
		@ui.ScrollSpy(ui.ScrollSpyProps{
			ID:          "rtl-row",
			Orientation: "horizontal",
			Label:       "أقسام في صف",
			Items:       items,
			Root:        "#rtl-text",
			Offset:      new(24),
		})
		<div class="grid grid-cols-[8rem_1fr] gap-4">
			@ui.ScrollSpy(ui.ScrollSpyProps{
				ID:     "rtl-list",
				Label:  "الأقسام",
				Items:  items,
				Root:   "#rtl-text",
				Offset: new(24),
			})
			<div
				id="rtl-text"
				tabindex="0"
				role="region"
				aria-label="النص"
				class="h-56 overflow-y-auto rounded-lg border px-4"
			>
				for _, item := range items {
					<section id={ item.ID } class="grid gap-2 py-4">
						<h3 class="font-medium">{ item.Label }</h3>
						<div class="h-32 rounded-md bg-muted"></div>
					</section>
				}
			</div>
		</div>
	</div>
}
```

## About

Markup and a small colocated hook.

    <.scroll_spy
      id="contents"
      items={[{"Overview", "overview"}, {"Rent", "rent"}, {"Repairs", "repairs"}]}
    />
    …
    <section id="rent">…</section>

Every item is a link to the `id` of a section, so it works before the script and
without it. The mark slides to the section in view, and the link gets
`aria-current="location"`.

An item is `{label, id}`, or a map with `:label`, `:id` and `:level`; level 2 and 3 are set in
under the item before them.

A section counts as in view when its top has passed a line near the top of the page. `offset`
moves that line, for a page with a header that stays. Towards the end of the page the
line moves down, so the last short sections get their turn. A link that was pressed stays marked
until the person scrolls on.

Where a box scrolls and not the page, give `root` its selector.

The mark has three looks, `variant`: `line`, `fill` (the line is filled up to the section in
view) and `soft` (a coloured box). With `orientation="horizontal"` the list is a row, which
scrolls sideways when it is too long and keeps the marked link in sight.

## API Reference

### `<.scroll_spy>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The hook needs it. |
| `items` (Required) | `list` | `—` | `{label, id}` for each section, or a map with `:label`, `:id` and `:level` (1 to 3). |
| `value` | `string` | `nil` | The id of the section that is marked at first. Defaults to the first one. |
| `orientation` | `"vertical" \| "horizontal"` | `"vertical"` |  |
| `variant` | `"line" \| "fill" \| "soft"` | `"line"` | The mark: a line beside the link, a line filled so far, or a box behind it. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The text: 12, 14 or 16 px. |
| `root` | `string` | `nil` | The selector of the box that scrolls. Without it, the page does. |
| `offset` | `integer` | `96` | How far below the top, in pixels, a section counts as in view. |
| `smooth` | `boolean` | `true` | A pressed link scrolls there, not under reduced motion. `false` jumps. |
| `title` | `string` | `nil` | A line above the list, which names it too. |
| `label` | `string` | `nil` | The accessible name when there is no `title`. Defaults to "On this page". |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, when another section is in view: `%{"id" => id, "value" => section}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.ScrollSpy`

`ScrollSpy(p ScrollSpyProps)`

ScrollSpy renders a navigation list of section links that highlights the section in view.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required by the hook. |
| `Items` | `[]ScrollSpyItem` |  |
| `Value` | `string` | Value is the section ID marked initially. Defaults to the first item's ID. |
| `Orientation` | `string` | vertical (default) or horizontal. |
| `Variant` | `string` | line (default), fill, or soft. |
| `Size` | `string` | sm, default, or lg. |
| `Root` | `string` | Root is the CSS selector of the scrolling container. Empty tracks the page. |
| `Offset` | `*int` | Offset is pixels below the top where a section counts as in view (default 96 when nil). |
| `Instant` | `bool` | Instant jumps to a clicked section instead of scrolling smoothly. |
| `Title` | `string` | Title is a visible heading above the list, also used as aria-labelledby. |
| `Label` | `string` | Label is aria-label when Title is empty; defaults to translated "On this page". |
| `OnChange` | `moja.JS` | OnChange is sent when the active section changes, with parameters id and value. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ScrollSpyItem`

ScrollSpyItem is one section link in a ScrollSpy list.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `ID` | `string` | The id of the element. |
| `Level` | `int` | Level indents nested sections (1 to 3; 0 defaults to 1). |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves through the links |
| `Enter` | Goes to the section |
