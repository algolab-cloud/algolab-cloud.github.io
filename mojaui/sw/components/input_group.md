# Input Group

Sehemu ya kuandika yenye aikoni, maandishi au vitufe ndani ya mpaka wake, iliyojengwa juu ya input, textarea na button.

```elixir
defmodule MyAppWeb.InputGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>12 results</.input_group_text>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"https://"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-site"}
          aria-label="Website"
          placeholder="example.com"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{ID: "example-search"},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					12 results
				}
			}
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.InputGroupText(ui.PartProps{}) {
					https://
				}
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{ID: "example-site"},
				Attrs: templ.Attributes{
					"aria-label":  "Website",
					"placeholder": "example.com",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					.com
				}
			}
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add input_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Weka kidhibiti kimoja na viambatisho vingi upendavyo ndani ya `input_group/1`. `align` inaweka kiambatisho `inline-start`, `inline-end`, `block-start` au `block-end`.

```heex
<.input_group>
  <.input_group_addon><.input_group_text>TZS</.input_group_text></.input_group_addon>
  <.input_group_input name="price" aria-label="Bei" />
  <.input_group_addon align="inline-end">
    <.input_group_button>Tumia</.input_group_button>
  </.input_group_addon>
</.input_group>
```

## Muundo

```text
input_group
├── input_group_input au input_group_textarea
└── input_group_addon
    ├── input_group_button
    └── input_group_text
```

## Ufikivu

Kidhibiti bado kinahitaji jina lake; maandishi ya kiambatisho si lebo. Kipe `input_group_button/1` chenye aikoni tu `label`.

## Mifano

### Mwanzoni mwa mstari

Kiambatisho kabla ya maandishi, mahali pa kawaida.

```elixir
defmodule MyAppWeb.InputGroupInlineStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon align="inline-start"><.icon name="mail" /></.input_group_addon>
        <.input_group_input
          name="email"
          type="email"
          aria-label="Email"
          placeholder="name@example.com"
        />
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupInlineStart() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-start"}) {
				@ui.Icon(ui.IconProps{Name: "mail"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "email"},
				Type:    "email",
				Attrs: templ.Attributes{
					"aria-label":  "Email",
					"placeholder": "name@example.com",
				},
			})
		}
	</div>
}
```

### Mwishoni mwa mstari

Kiambatisho baada ya maandishi, kwa kipimo au hali.

```elixir
defmodule MyAppWeb.InputGroupInlineEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="weight"
          inputmode="decimal"
          aria-label="Weight in kilograms"
          placeholder="0.0"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{"kg"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupInlineEnd() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "weight"},
				Attrs: templ.Attributes{
					"inputmode":   "decimal",
					"aria-label":  "Weight in kilograms",
					"placeholder": "0.0",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					kg
				}
			}
		}
	</div>
}
```

### Juu ya maandishi

Kiambatisho kwenye safu yake juu ya kidhibiti.

```elixir
defmodule MyAppWeb.InputGroupBlockStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Full name</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="name"
          aria-label="Full name"
          placeholder="As it is on your ID"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Note to the driver</.input_group_text>
        </.input_group_addon>
        <.input_group_textarea
          name="note"
          rows="3"
          aria-label="Note to the driver"
          placeholder="Gate, floor or landmark"
        />
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupBlockStart() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-start"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					Full name
				}
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "name"},
				Attrs: templ.Attributes{
					"aria-label":  "Full name",
					"placeholder": "As it is on your ID",
				},
			})
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-start"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					Note to the driver
				}
			}
			@ui.InputGroupTextarea(ui.InputGroupTextareaProps{
				Control: ui.Control{Name: "note"},
				Attrs: templ.Attributes{
					"rows":        "3",
					"aria-label":  "Note to the driver",
					"placeholder": "Gate, floor or landmark",
				},
			})
		}
	</div>
}
```

### Chini ya maandishi

Safu ya chini ya kidhibiti, kwa hesabu na kitendo kikuu.

```elixir
defmodule MyAppWeb.InputGroupBlockEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="reply"
          rows="3"
          aria-label="Reply"
          placeholder="Write a reply…"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Up to 160 characters</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupBlockEnd() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupTextarea(ui.InputGroupTextareaProps{
				Control: ui.Control{Name: "reply"},
				Attrs: templ.Attributes{
					"rows":        "3",
					"aria-label":  "Reply",
					"placeholder": "Write a reply…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					Up to 160 characters
				}
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "default", Size: "sm", Class: "ms-auto"}) {
					Send
				}
			}
		}
	</div>
}
```

### Aikoni

Aikoni zinaonyesha kazi ya uga, upande wowote.

```elixir
defmodule MyAppWeb.InputGroupIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon><.icon name="phone" /></.input_group_addon>
        <.input_group_input
          name="phone"
          type="tel"
          aria-label="Phone number"
          placeholder="Phone number"
        />
        <.input_group_addon align="inline-end"><.icon name="circle-check" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupIcon() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "q"},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "phone"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "phone"},
				Type:    "tel",
				Attrs: templ.Attributes{
					"aria-label":  "Phone number",
					"placeholder": "Phone number",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.Icon(ui.IconProps{Name: "circle-check"})
			}
		}
	</div>
}
```

### Maandishi

Maandishi ya kudumu kama sarafu au kikoa yanabaki ndani ya umbo bila kuandikwa.

```elixir
defmodule MyAppWeb.InputGroupText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"TZS"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="price"
          inputmode="numeric"
          aria-label="Price in shillings"
          placeholder="0"
        />
      </.input_group>
      <.input_group>
        <.input_group_input
          name="address"
          aria-label="Page address"
          placeholder="your-shop"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".example.com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupText() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.InputGroupText(ui.PartProps{}) {
					TZS
				}
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "price"},
				Attrs: templ.Attributes{
					"inputmode":   "numeric",
					"aria-label":  "Price in shillings",
					"placeholder": "0",
				},
			})
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "address"},
				Attrs: templ.Attributes{
					"aria-label":  "Page address",
					"placeholder": "your-shop",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					.example.com
				}
			}
		}
	</div>
}
```

### Kitufe

Kitufe ndani ya umbo kinafanya kazi kwa kilichoandikwa.

```elixir
defmodule MyAppWeb.InputGroupButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="link"
          readonly
          value="https://example.com/r/4821"
          aria-label="Link to share"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy link"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="coupon"
          aria-label="Discount code"
          placeholder="Discount code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">Apply</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupButton() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "link", Value: "https://example.com/r/4821"},
				Attrs: templ.Attributes{
					"readonly":   true,
					"aria-label": "Link to share",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Size: "icon-xs", Label: "Copy link"}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
				}
			}
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "coupon"},
				Attrs: templ.Attributes{
					"aria-label":  "Discount code",
					"placeholder": "Discount code",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "secondary"}) {
					Apply
				}
			}
		}
	</div>
}
```

### Kidokezo cha kibodi

Onyesha njia ya mkato inayoleta kitovu hapa.

```elixir
defmodule MyAppWeb.InputGroupKbd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="docs"
          aria-label="Search the help pages"
          placeholder="Search the help pages"
        />
        <.input_group_addon align="inline-end">
          <.kbd>{"Ctrl K"}</.kbd>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupKbd() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "docs"},
				Attrs: templ.Attributes{
					"aria-label":  "Search the help pages",
					"placeholder": "Search the help pages",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl K
				}
			}
		}
	</div>
}
```

### Menyu

Menyu ndani ya umbo inapunguza kinachotafutwa.

```elixir
defmodule MyAppWeb.InputGroupDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="find"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.dropdown_menu id={"#{@id}-scope"}>
            <.dropdown_menu_trigger>
              <button
                type="button"
                class="inline-flex h-6 items-center gap-1 rounded-xs px-2 text-sm text-muted-foreground hover:bg-accent hover:text-accent-foreground"
              >
                Orders<.icon name="chevron-down" class="size-3.5" />
              </button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>Orders</.dropdown_menu_item>
              <.dropdown_menu_item>Customers</.dropdown_menu_item>
              <.dropdown_menu_item>Products</.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupDropdown() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "find"},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.DropdownMenu(ui.DropdownMenuProps{ID: "example-scope"}) {
					@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
						<button
							type="button"
							class="inline-flex h-6 items-center gap-1 rounded-xs px-2 text-sm text-muted-foreground hover:bg-accent hover:text-accent-foreground"
						>
							Orders
							@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-3.5"})
						</button>
					}
					@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Orders
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Customers
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Products
						}
					}
				}
			}
		}
	</div>
}
```

### Kizunguko

Onyesha kuwa seva bado inatafuta.

```elixir
defmodule MyAppWeb.InputGroupSpinner do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="check"
          value="corner-supplies"
          readonly
          aria-label="Page address"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Checking" />
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="save"
          disabled
          aria-label="Note"
          placeholder="Saving your note…"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Saving" />
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupSpinner() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "check", Value: "corner-supplies"},
				Attrs: templ.Attributes{
					"readonly":   true,
					"aria-label": "Page address",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.Spinner(ui.SpinnerProps{Label: "Checking"})
			}
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "save", Disabled: true},
				Attrs: templ.Attributes{
					"aria-label":  "Note",
					"placeholder": "Saving your note…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.Spinner(ui.SpinnerProps{Label: "Saving"})
			}
		}
	</div>
}
```

### Eneo la maandishi

Upau wa zana na safu ya chini kuzunguka mistari mingi ya maandishi.

```elixir
defmodule MyAppWeb.InputGroupTextarea do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.input_group>
        <.input_group_addon align="block-start" class="border-b">
          <.input_group_text>
            <.icon name="file-text" />delivery-note.txt
          </.input_group_text>
          <.input_group_button size="icon-xs" class="ms-auto" label="Copy"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
        <.input_group_textarea
          name="doc"
          rows="5"
          aria-label="Delivery note"
          value="Two cartons, leave at the front desk."
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Line 1, column 1</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Save</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupTextarea() {
	<div id="example" class="w-full max-w-md">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-start", Class: "border-b"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					@ui.Icon(ui.IconProps{Name: "file-text"})
					delivery-note.txt
				}
				@ui.InputGroupButton(ui.InputGroupButtonProps{Size: "icon-xs", Class: "ms-auto", Label: "Copy"}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
				}
			}
			@ui.InputGroupTextarea(ui.InputGroupTextareaProps{
				Control: ui.Control{Name: "doc", Value: "Two cartons, leave at the front desk."},
				Attrs: templ.Attributes{
					"rows":       "5",
					"aria-label": "Delivery note",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					Line 1, column 1
				}
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "default", Size: "sm", Class: "ms-auto"}) {
					Save
				}
			}
		}
	</div>
}
```

### Maandishi yanayokua

Kisanduku kinakua kadiri unavyoandika kwenye vivinjari vinavyounga mkono field-sizing.

```elixir
defmodule MyAppWeb.InputGroupCustomInput do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="message"
          class="field-sizing-content min-h-16"
          aria-label="Message"
          placeholder="Type and watch it grow…"
        />
        <.input_group_addon align="block-end">
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupCustomInput() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupTextarea(ui.InputGroupTextareaProps{
				Control: ui.Control{Name: "message"},
				Class:   "field-sizing-content min-h-16",
				Attrs: templ.Attributes{
					"aria-label":  "Message",
					"placeholder": "Type and watch it grow…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "default", Size: "sm", Class: "ms-auto"}) {
					Send
				}
			}
		}
	</div>
}
```

### Imezimwa

Kundi lililozimwa linafifisha sehemu ya kuandika na viambatisho vyake pamoja.

```elixir
defmodule MyAppWeb.InputGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group disabled>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          disabled
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button disabled>Go</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.InputGroup(ui.InputGroupProps{Disabled: true}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{ID: "example-search", Disabled: true},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Disabled: true}) {
					Go
				}
			}
		}
	</div>
}
```

### Ndani ya uga

Ndani ya uga kundi linapata lebo, maelezo na kosa.

```elixir
defmodule MyAppWeb.InputGroupWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["That address is taken."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-site"}
        label="Website"
        description="Without the https://"
      >
        <.input_group>
          <.input_group_addon>
            <.input_group_text>{"https://"}</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="site" />
        </.input_group>
      </.field>

      <.field :let={c} id={"#{@id}-handle"} label="Handle" errors={@errors}>
        <.input_group>
          <.input_group_addon>
            <.input_group_text>@</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="handle" value="amina" />
        </.input_group>
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupWithField() {
	{{
		name := ui.FieldProps{ID: "example-name", Name: "name", Label: "Name"}
		site := ui.FieldProps{
			ID:          "example-site",
			Name:        "site",
			Label:       "Website",
			Description: "Without the https://",
		}
		handle := ui.FieldProps{
			ID:     "example-handle",
			Name:   "handle",
			Value:  "amina",
			Label:  "Handle",
			Errors: []string{"That address is taken."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(name) {
			@ui.Input(ui.InputProps{Control: name.Control()})
		}
		@ui.Field(site) {
			@ui.InputGroup(ui.InputGroupProps{}) {
				@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
					@ui.InputGroupText(ui.PartProps{}) {
						https://
					}
				}
				@ui.InputGroupInput(ui.InputGroupInputProps{Control: site.Control()})
			}
		}
		@ui.Field(handle) {
			@ui.InputGroup(ui.InputGroupProps{}) {
				@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
					@ui.InputGroupText(ui.PartProps{}) {
						{ "@" }
					}
				}
				@ui.InputGroupInput(ui.InputGroupInputProps{Control: handle.Control()})
			}
		}
	</div>
}
```

### Aikoni, maandishi na vitufe

Viambatisho pembeni na kwenye safu zake.

```elixir
defmodule MyAppWeb.InputGroupAddons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_input
          id={"#{@id}-link"}
          readonly
          value="https://example.com/join"
          aria-label="Invite link"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy the link">
            <.icon name="copy" />
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.icon name="info" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-code"}
          aria-label="Code"
          placeholder="Code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">
            Apply
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_textarea
          id={"#{@id}-message"}
          rows="3"
          aria-label="Message"
          placeholder="Ask a question"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>0 of 200</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">
            Send
          </.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupAddons() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{ID: "example-link", Value: "https://example.com/join"},
				Attrs: templ.Attributes{
					"readonly":   true,
					"aria-label": "Invite link",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Size: "icon-xs", Label: "Copy the link"}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
				}
			}
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "info"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{ID: "example-code"},
				Attrs: templ.Attributes{
					"aria-label":  "Code",
					"placeholder": "Code",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "secondary"}) {
					Apply
				}
			}
		}
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupTextarea(ui.InputGroupTextareaProps{
				Control: ui.Control{ID: "example-message"},
				Attrs: templ.Attributes{
					"rows":        "3",
					"aria-label":  "Message",
					"placeholder": "Ask a question",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "block-end"}) {
				@ui.InputGroupText(ui.PartProps{}) {
					0 of 200
				}
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "default", Size: "sm", Class: "ms-auto"}) {
					Send
				}
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Viambatisho vya mwanzo na mwisho vinabadilishana pande kulingana na mwelekeo wa kusoma.

```elixir
defmodule MyAppWeb.InputGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q_ar"
          aria-label="بحث"
          placeholder="ابحث في الطلبات"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">{"بحث"}</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGroupRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "q_ar"},
				Attrs: templ.Attributes{
					"aria-label":  "بحث",
					"placeholder": "ابحث في الطلبات",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.InputGroupButton(ui.InputGroupButtonProps{Variant: "secondary"}) {
					بحث
				}
			}
		}
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Kikundi ni kisanduku chenye `role="group"` kinachochora mpaka, pembe na duara la kitovu, kuzunguka `input` au `textarea` tupu na viongezi vingi. Uga ulio ndani ni kijenzi kile kile cha `input` au `textarea` kama kwingineko, kwa hiyo `field`, `type` na uunganisho wa makosa vinafanya kazi kama huko.

```heex
<.input_group>
  <.input_group_addon>
    <.icon name="search" />
  </.input_group_addon>
  <.input_group_input id="search" placeholder="Tafuta" aria-label="Tafuta" />
  <.input_group_addon align="inline-end">
    <.input_group_button size="sm">Nenda</.input_group_button>
  </.input_group_addon>
</.input_group>
```

Sehemu ni za shadcn: `input_group/1`, `input_group_addon/1`, `input_group_button/1`, `input_group_text/1`, `input_group_input/1` na `input_group_textarea/1`. `align` ya kiongezi ni `inline-start` (kawaida), `inline-end`, `block-start` au `block-end`; mbili za block zinaweka kiongezi kwenye mstari wake juu au chini ya textarea.

Kikundi ni umbo lile lile la `input` (`h-9 w-full rounded-md border border-input shadow-xs`), kwa hiyo kinalingana na kimoja kwenye safu. Kinakua pamoja na textarea au kiongezi cha block.

Ndani ya `<.field>`, sambaza ramani ya uga kwenye input iliyo ndani ya kikundi, na acha kikundi kuizunguka:

```heex
<.field :let={c} field={@form[:website]} label="Tovuti">
  <.input_group>
    <.input_group_addon><.input_group_text>https://</.input_group_text></.input_group_addon>
    <.input_group_input {c} />
  </.input_group>
</.field>
```

Kikundi kinachora mpaka wa kosa wakati uga wake una `aria-invalid="true"`.

Kubofya aikoni au kiongezi cha maandishi hakuhamishi kitovu hadi kwenye uga, kwa sababu hilo linahitaji skripti. Weka lebo ya uga mbele yake (`<.label for>`) au mpe kiongezi `<label>` yake ikiwa hilo ni muhimu.

Kitovu: kikundi kinachora duara la uga wa maandishi (duara la ndani la 1.5 px kwa rangi kamili ya `--ring`) uga ulio ndani unapokuwa na kitovu cha kibodi, na uga wenyewe hauchori chochote.

## Marejeo ya API

### `<.input_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | inafifisha viongezi (`data-disabled="true"`). Zima uga wenyewe pia. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kikundi. `role="group"` imewekwa; ongeza `aria-label`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | viongezi na uga. |

### `<.input_group_addon>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `align` | `"inline-start" \| "inline-end" \| "block-start" \| "block-end"` | `"inline-start"` | mahali kiongezi kinapokaa: kabla au baada ya uga, au juu au chini yake (`inline-start`, `inline-end`, `block-start`, `block-end`). |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiongezi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kiongezi. |

### `<.input_group_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | aina ya `<button>`: `button` (kawaida), `submit` au `reset`. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"ghost"` | mwonekano wa kitufe: `ghost` (kawaida), `default`, `destructive`, `outline`, `secondary` au `link`. |
| `size` | `"xs" \| "sm" \| "icon-xs" \| "icon-sm"` | `"xs"` | `xs` (kawaida), `sm`, `icon-xs` au `icon-sm`. |
| `disabled` | `boolean` | `false` | inazima kitufe. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kwa ukubwa wa aikoni, ambao hauna maandishi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kitufe: `phx-click`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.input_group_text>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.input_group_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya uga. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya sasa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama kwenye `input`. |
| `type` | `string` | `"text"` | aina ya sehemu ya kuandika, kama kwenye `input`. |
| `disabled` | `boolean` | `false` | inazima uga. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `autocomplete`, `aria-*`, `phx-*`. |

### `<.input_group_textarea>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya uga. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | maandishi ya sasa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama kwenye `textarea`. |
| `disabled` | `boolean` | `false` | inazima uga. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `textarea`: `rows`, `maxlength`, `placeholder`, `aria-*`, `phx-*`. |

## Marejeo ya API (Go)

### `ui.InputGroup`

`InputGroup(p InputGroupProps)`

InputGroup renders the outer role="group" box around an input or textarea and its addons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Disabled` | `bool` | inafifisha viongezi (`data-disabled="true"`). Zima uga wenyewe pia. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputGroupAddon`

`InputGroupAddon(p InputGroupAddonProps)`

InputGroupAddon holds icons, text or buttons inside an InputGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Align` | `string` | mahali kiongezi kinapokaa: kabla au baada ya uga, au juu au chini yake (`inline-start`, `inline-end`, `block-start`, `block-end`). |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputGroupButton`

`InputGroupButton(p InputGroupButtonProps)`

InputGroupButton renders a Button sized to sit inside an InputGroupAddon.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Type` | `string` | button (the default), submit or reset. |
| `Variant` | `string` | mwonekano wa kitufe: `ghost` (kawaida), `default`, `destructive`, `outline`, `secondary` au `link`. |
| `Size` | `string` | `xs` (kawaida), `sm`, `icon-xs` au `icon-sm`. |
| `Disabled` | `bool` | inazima kitufe. |
| `Label` | `string` | jina la kitufe kwa teknolojia saidizi. Linahitajika kwa ukubwa wa aikoni, ambao hauna maandishi. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputGroupText`

`InputGroupText(p PartProps)`

InputGroupText renders muted inline text inside an InputGroupAddon.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputGroupInput`

`InputGroupInput(p InputGroupInputProps)`

InputGroupInput renders an Input with its own border and ring stripped.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Type` | `string` | aina ya sehemu ya kuandika, kama kwenye `input`. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputGroupTextarea`

`InputGroupTextarea(p InputGroupTextareaProps)`

InputGroupTextarea renders a Textarea with its own border and ring stripped.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Vitufe vya kuhariri maandishi vya uga vinatumika, na kitufe kilicho ndani kinafikiwa kwa `Tab`.
