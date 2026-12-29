# Copy Button

A button that copies a text, turns its icon into a tick and says that it did.

```elixir
defmodule MyAppWeb.CopyButtonBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CopyButton

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm justify-items-start gap-4">
      <div class="flex w-full items-center gap-2 rounded-md border py-1 ps-3 pe-1 text-sm">
        <span id={"#{@id}-number"} class="min-w-0 flex-1 truncate tabular-nums">0712 345 678</span>
        <.copy_button
          id={"#{@id}-copy"}
          value="0712 345 678"
          label="Copy the number"
        />
      </div>
      <.copy_button
        id={"#{@id}-link"}
        value="https://example.com/orders/1042"
        label="Copy link"
        variant="outline"
        show_label
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add copy_button
```

## About

<.copy_button id="copy-key" value={@api_key} />
    <.copy_button id="copy-link" value={@url} variant="outline" size="sm" show_label />

The icon turns into a tick for two seconds, and a screen reader hears "Copied".
When the browser refuses, it hears "Could not copy" and the icon stays. With
`show_label` the words stand beside the icon, and the width stays that of the
longest.

The value is copied in the browser. Nothing is sent to the server, and the value
is in the page: do not put a secret there that the person may not see.

`code_block` has a copy button of its own.

## API Reference

### `<.copy_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The hook needs it. |
| `value` (Required) | `string` | `—` | The text to copy. |
| `label` | `string` | `nil` | What it copies, such as "Copy the link". Defaults to "Copy". |
| `copied_label` | `string` | `nil` | Said and shown after. Defaults to "Copied". |
| `failed_label` | `string` | `nil` | Said when the browser refuses. Defaults to "Could not copy". |
| `show_label` | `boolean` | `false` | Shows the words beside the icon. |
| `variant` | `string` | `"ghost"` | As on `button`. |
| `size` | `string` | `nil` | As on `button`. `icon-sm` by default, and `sm` with `show_label`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter` | Copies the text |
| `Space` | Copies the text |
