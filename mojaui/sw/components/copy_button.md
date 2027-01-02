# Copy Button

Kitufe kinachonakili maandishi, kinachogeuza aikoni yake kuwa alama ya tiki na kusema kimenakili.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ copyButtonBasic() {
	<div id="example" class="grid w-full max-w-sm justify-items-start gap-4">
		<div class="flex w-full items-center gap-2 rounded-md border py-1 ps-3 pe-1 text-sm">
			<span id="example-number" class="min-w-0 flex-1 truncate tabular-nums">0712 345 678</span>
			@ui.CopyButton(ui.CopyButtonProps{
				ID: "example-copy", Value: "0712 345 678", Label: "Copy the number",
			})
		</div>
		@ui.CopyButton(ui.CopyButtonProps{
			ID: "example-link", Value: "https://example.com/orders/1042",
			Label: "Copy link", Variant: "outline", ShowLabel: true,
		})
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add copy_button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Kuhusu

```heex
<.copy_button id="copy-key" value={@api_key} />
<.copy_button id="copy-link" value={@url} variant="outline" size="sm" show_label />
```

Aikoni inageuka kuwa tiki kwa sekunde mbili, na kisoma skrini kinasikia "Imenakiliwa". Kivinjari kikikataa, kinasikia "Haikuweza kunakili" na aikoni inabaki. Ukiweka `show_label` maneno yanakaa kando ya aikoni, na upana unabaki ule wa neno refu zaidi.

Kunakili kunafanyika kwenye kivinjari. Hakuna kinachotumwa kwa seva, na thamani iko kwenye ukurasa: usiweke siri ambayo mtu hapaswi kuiona.

## Marejeo ya API

### `<.copy_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika na hook. |
| `value` (Inahitajika) | `string` | `—` | maandishi ya kunakili. |
| `label` | `string` | `nil` | kinachonakiliwa, kama "Nakili kiungo". Kawaida ni "Nakili". |
| `copied_label` | `string` | `nil` | Said and shown after. Defaults to "Copied". |
| `failed_label` | `string` | `nil` | Said when the browser refuses. Defaults to "Could not copy". |
| `show_label` | `boolean` | `false` | inaonyesha maneno kando ya aikoni. |
| `variant` | `string` | `"ghost"` | As on `button`. |
| `size` | `string` | `nil` | As on `button`. `icon-sm` by default, and `sm` with `show_label`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button`. |

## Marejeo ya API (Go)

### `ui.CopyButton`

`CopyButton(p CopyButtonProps)`

CopyButton copies a text and shows that it did: the icon turns into a tick for two seconds, and a screen reader hears "Copied".

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | inahitajika na hook. |
| `Value` | `string` | maandishi ya kunakili. |
| `Label` | `string` | kinachonakiliwa, kama "Nakili kiungo". Kawaida ni "Nakili". |
| `CopiedLabel` | `string` | Said and shown after. Defaults to "Copied". |
| `FailedLabel` | `string` | Said when the browser refuses. Defaults to "Could not copy". |
| `ShowLabel` | `bool` | inaonyesha maneno kando ya aikoni. |
| `Variant` | `string` | Variant is as on Button, ghost by default. |
| `Size` | `string` | Size is as on Button: icon-sm by default, and sm with ShowLabel. |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Kinanakili maandishi |
| `Space` | Kinanakili maandishi |
