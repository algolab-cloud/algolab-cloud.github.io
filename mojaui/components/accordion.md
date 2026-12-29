# Accordion

A stack of headings that each open and close a section of content, one at a time or several, on native details elements.

```elixir
defmodule MyAppWeb.AccordionBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.accordion :let={a} id="accordion-basic" type="single" value="delivery" class="w-full max-w-lg">
        <.accordion_item {a} value="delivery">
          <.accordion_trigger>
            How long does delivery take?
          </.accordion_trigger>
          <.accordion_content>
            Orders arrive within 3 to 5 working days. You get a tracking link by SMS the day your order ships.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="returns">
          <.accordion_trigger>Can I return an item?</.accordion_trigger>
          <.accordion_content>
            Yes. You can return anything you have not used within 30 days, and we refund the full price.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="support">
          <.accordion_trigger>How do I reach support?</.accordion_trigger>
          <.accordion_content>
            Write to the support team from your account, or call us on weekdays between 8:00 and 17:00.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add accordion
```

## Usage

```heex
<.accordion :let={a} id="help" type="single" value="delivery">
  <.accordion_item {a} value="delivery">
    <.accordion_trigger>How long does delivery take?</.accordion_trigger>
    <.accordion_content>Three to five working days.</.accordion_content>
  </.accordion_item>
</.accordion>
```

`value` is the section the server opens. With `type="multiple"` it is a list.

## Composition

```text
accordion
└─ accordion_item
   ├─ accordion_trigger
   └─ accordion_content
```

Pass `{a}` from `:let` to every item, so that one group of items opens one at a time.

## Accessibility

Each item is a native `<details>`: `Enter` and `Space` on the heading open and close it, and the content is found by the browser's search in supporting browsers. Keep the heading short and say what is inside.

## Accordion or collapsible

Use `accordion` for several headings that belong together. For one section that opens on its own, use `collapsible`.

## Examples

### Inside a card

An accordion as the body of a card, under its own heading.

```elixir
defmodule MyAppWeb.AccordionCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.card>
        <.card_header>
          <.card_title>Subscription and billing</.card_title>
          <.card_description>Answers about your plan.</.card_description>
        </.card_header>
        <.card_content>
          <.accordion :let={a} id="accordion-card" value="plans">
            <.accordion_item {a} value="plans">
              <.accordion_trigger>
                What plans do you offer?
              </.accordion_trigger>
              <.accordion_content>
                Starter for one branch, Team for up to ten and Business for more.
              </.accordion_content>
            </.accordion_item>
            <.accordion_item {a} value="change">
              <.accordion_trigger>Can I change my plan?</.accordion_trigger>
              <.accordion_content>
                At any time. The difference is added to your next bill.
              </.accordion_content>
            </.accordion_item>
            <.accordion_item {a} value="cancel">
              <.accordion_trigger>How do I cancel?</.accordion_trigger>
              <.accordion_content>
                From billing settings. You keep access until the period ends.
              </.accordion_content>
            </.accordion_item>
          </.accordion>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### With borders

A border around the whole group and padding in each row, for a settings panel.

```elixir
defmodule MyAppWeb.AccordionBorders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-borders" value="billing" class="rounded-lg border">
        <.accordion_item {a} value="billing" class="px-4">
          <.accordion_trigger>How does billing work?</.accordion_trigger>
          <.accordion_content>
            You are billed on the first of each month for the seats you used.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="security" class="px-4">
          <.accordion_trigger>Is my data safe?</.accordion_trigger>
          <.accordion_content>
            Data is encrypted on the way and at rest, and backed up every night.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="tools" class="px-4">
          <.accordion_trigger>
            Which tools does it connect to?
          </.accordion_trigger>
          <.accordion_content>
            Calendars, email and mobile money, each switched on from the settings.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Several open at once

With type="multiple", any number of sections stay open together.

```elixir
defmodule MyAppWeb.AccordionMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.accordion
        :let={a}
        id="accordion-multiple"
        type="multiple"
        value={["notifications", "privacy"]}
        class="w-full max-w-lg"
      >
        <.accordion_item {a} value="notifications">
          <.accordion_trigger>Notifications</.accordion_trigger>
          <.accordion_content>
            Choose which events send you an email or an SMS.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="privacy">
          <.accordion_trigger>Privacy</.accordion_trigger>
          <.accordion_content>
            Decide who can see your name and your activity.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="language">
          <.accordion_trigger>Language</.accordion_trigger>
          <.accordion_content>
            Switch the app between English and Kiswahili.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Disabled item

A plan the person cannot open yet: the heading is dimmed and takes no clicks.

```elixir
defmodule MyAppWeb.AccordionDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-disabled">
        <.accordion_item {a} value="history">
          <.accordion_trigger>Can I see my past orders?</.accordion_trigger>
          <.accordion_content>
            Yes. Every order from the last two years is in your account.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="premium" inert>
          <.accordion_trigger aria-disabled="true" class="pointer-events-none opacity-50">
            Premium reports (not in your plan)
          </.accordion_trigger>
          <.accordion_content>Upgrade to read them.</.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="email">
          <.accordion_trigger>
            How do I change my email address?
          </.accordion_trigger>
          <.accordion_content>
            Open your profile, type the new address and confirm the message we send there.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Opened by the server

The server decides which section is open: each button assigns a new value.

```elixir
defmodule MyAppWeb.AccordionServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: "delivery")}

  def handle_event("open", %{"item" => item}, socket), do: {:noreply, assign(socket, :open, item)}
  def handle_event("close-all", _params, socket), do: {:noreply, assign(socket, :open, nil)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <div class="flex flex-wrap gap-2">
        <.button
          id="accordion-open-returns"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="returns"
          phx-target={@myself}
        >
          Open returns
        </.button>
        <.button
          id="accordion-open-support"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="support"
          phx-target={@myself}
        >
          Open support
        </.button>
        <.button
          id="accordion-close-all"
          variant="ghost"
          size="sm"
          phx-click="close-all"
          phx-target={@myself}
        >
          Close all
        </.button>
      </div>
      <p id="accordion-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: gettext("The server opens: %{item}", item: @open),
          else: "The server opens nothing."}
      </p>
      <.accordion :let={a} id="accordion-server" type="single" value={@open} class="w-full max-w-lg">
        <.accordion_item {a} value="delivery">
          <.accordion_trigger>
            How long does delivery take?
          </.accordion_trigger>
          <.accordion_content>
            Orders arrive within 3 to 5 working days. You get a tracking link by SMS the day your order ships.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="returns">
          <.accordion_trigger>Can I return an item?</.accordion_trigger>
          <.accordion_content>
            Yes. You can return anything you have not used within 30 days, and we refund the full price.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="support">
          <.accordion_trigger>How do I reach support?</.accordion_trigger>
          <.accordion_content>
            Write to the support team from your account, or call us on weekdays between 8:00 and 17:00.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Right to left

With dir="rtl" the headings start on the right and the arrows move to the left.

```elixir
defmodule MyAppWeb.AccordionRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-rtl" value="reset">
        <.accordion_item {a} value="reset">
          <.accordion_trigger>
            How do I reset my password?
          </.accordion_trigger>
          <.accordion_content>
            {"Press \"Forgot password\" and follow the link we email you."}
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="pay">
          <.accordion_trigger>How can I pay?</.accordion_trigger>
          <.accordion_content>
            By mobile money, bank card or bank transfer.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Open across server updates

The server updates the page every second and the open section stays open.

```elixir
defmodule MyAppWeb.AccordionTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.accordion :let={a} id="accordion-tick" type="single" class="w-full max-w-lg">
        <.accordion_item {a} value="counter">
          <.accordion_trigger>
            A counter the server updates
          </.accordion_trigger>
          <.accordion_content>
            <p id="accordion-tick-count">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="static">
          <.accordion_trigger>
            A section that never changes
          </.accordion_trigger>
          <.accordion_content>
            Open this one: the first closes by itself.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Separate boxes

Each item is a box of its own, and a plus turns to a cross.

```elixir
defmodule MyAppWeb.AccordionSeparate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-separate" value="billing" variant="separate">
        <.accordion_item {a} value="billing">
          <.accordion_trigger icon="plus">
            How does billing work?
          </.accordion_trigger>
          <.accordion_content>
            You are billed on the first of each month for the seats you used.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="security">
          <.accordion_trigger icon="plus">
            Is my data safe?
          </.accordion_trigger>
          <.accordion_content>
            Data is encrypted on the way and at rest, and backed up every night.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Every item is a native `<details>`, so the browser
opens, closes and (in `single` mode) keeps one item open at a time through the
shared `name` attribute of the group.

    <.accordion :let={a} id="faq" value="shipping">
      <.accordion_item {a} value="shipping">
        <.accordion_trigger>Is shipping free?</.accordion_trigger>
        <.accordion_content>Orders over 50 USD ship free.</.accordion_content>
      </.accordion_item>
      <.accordion_item {a} value="returns">
        <.accordion_trigger>Can I return an item?</.accordion_trigger>
        <.accordion_content>Within 30 days.</.accordion_content>
      </.accordion_item>
    </.accordion>

`type="multiple"` drops the shared `name`, so any number of items can be open.
`value` is the item (a list of items for `multiple`) the server opens. Function
components share no context, so `accordion/1` hands the group's name and the
open values to its items through `:let`: spread them with `{a}` on each item.

### The open state survives a server patch

The browser owns the open state of a `<details>`, and LiveView's DOM patch
would close an item the server did not render as open. Every item therefore
carries `phx-mounted={JS.ignore_attributes("open")}`, which makes LiveView skip
the `open` attribute of that element in later patches. A counter that updates
inside an open item (the `tick` example) leaves the item open.

The server still sets the open items. The items' DOM ids and the group's
`name` carry a short token made from `value` (`faq-shipping-1x2y`, name
`faq-1x2y`), so when `value` changes, LiveView replaces the items and they
mount open or closed as the server says. The new items have a new group name
because the browser closes an open `<details>` that is inserted next to
another open one of the same group. When `value` does not change, nothing is
replaced and the items keep whatever the person did to them.

A browser without `<details name>` (Firefox before 130) opens items
independently in `single` mode.

## API Reference

### `<.accordion>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Prefixes the ids of the items and, with a token, names the group (the `name` of every `<details>`). |
| `type` | `"single" \| "multiple"` | `"single"` | `single` keeps one item open at a time; `multiple` lets any number be open. |
| `value` | `any` | `nil` | The item the server opens (a string or atom), or a list of them for `multiple`. A change replaces the items whose state changed. |
| `variant` | `"line" \| "separate"` | `"line"` | `line` puts a line between the items; `separate` makes each a box of its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The items. `:let` gives `%{name:, group:, open_values:, variant:}`: spread it on each item. |

### `<.accordion_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` | The item's key, matched against the accordion's `value`. |
| `open` | `boolean` | `nil` | Overrides the open state taken from `open_values`. Leave `nil` inside an accordion. |
| `name` | `string` | `nil` | The `<details name>` group, from the accordion's `:let`. |
| `group` | `string` | `nil` | The accordion's id and token, from the accordion's `:let`. |
| `open_values` | `list` | `[]` | The values the server opens, from the accordion's `:let`. |
| `variant` | `"line" \| "separate"` | `"line"` | From the accordion's `:let`. |
| `id` | `string` | `nil` | Defaults to the accordion's id, the token and the `value`. Give one only outside an accordion. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `accordion_trigger` and an `accordion_content`. |

### `<.accordion_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |
| `icon` | `"chevron" \| "plus" \| "none"` | `"chevron"` | The mark at the end: a `chevron` that turns over, a `plus` that turns to a cross, or none. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The heading text. The mark follows it. |

### `<.accordion_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Merged onto the padded inner element. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Accordion

| Key | Action |
| --- | --- |
| `Tab`, `Shift+Tab` | Moves focus to the next or the previous heading |
| `Enter`, `Space` | Opens or closes the focused item (in `single` mode, closes the open one) |
