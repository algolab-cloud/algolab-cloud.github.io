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

## Installation

```bash
mix moja_ui.add scroll_spy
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

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves through the links |
| `Enter` | Goes to the section |
