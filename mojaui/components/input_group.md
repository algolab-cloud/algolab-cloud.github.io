# Input Group

A text field with icons, text or buttons inside its border, built on input, textarea and button.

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

## Installation

```bash
mix moja_ui.add input_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Put one control and any number of addons inside `input_group/1`. `align` places an addon at the `inline-start`, `inline-end`, `block-start` or `block-end`.

```heex
<.input_group>
  <.input_group_addon><.input_group_text>TZS</.input_group_text></.input_group_addon>
  <.input_group_input name="price" aria-label="Price" />
  <.input_group_addon align="inline-end">
    <.input_group_button>Apply</.input_group_button>
  </.input_group_addon>
</.input_group>
```

## Composition

```text
input_group
├── input_group_input or input_group_textarea
└── input_group_addon
    ├── input_group_button
    └── input_group_text
```

## Accessibility

The control still needs its own name; addon text is not a label. Give an icon-only `input_group_button/1` a `label`.

## Examples

### Inline start

An addon before the text, the default place.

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

### Inline end

An addon after the text, for a unit or a status.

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

### Block start

An addon on its own row above the control.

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

### Block end

A footer row under the control, for a count and the main action.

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

### Icon

Icons say what the field is for, at either end.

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

### Text

Fixed text such as a currency or a domain stays in the box and is not typed.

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

### Button

A button inside the box acts on what was typed.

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

### Keyboard hint

Show the shortcut that moves focus here.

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

### Dropdown

A menu inside the box narrows what the input searches.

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

### Spinner

Show that the server is still looking.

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

### Textarea

A toolbar and a footer around several lines of text.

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

### Auto-growing text

The textarea grows with what you type in browsers that support field-sizing.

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

### Disabled

A disabled group dims the input and its addons together.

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

### In a field

Inside a field the group gets the label, the help text and the error.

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

### Icons, text and buttons

Addons on the sides and on their own rows.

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

### Right to left

Start and end addons swap sides with the reading direction.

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

## About

Markup only, no JavaScript. The group is a `role="group"` box that draws the
border, the radius and the focus ring, around a bare `input` or `textarea` and
any number of addons. The field inside is the same `input` or `textarea`
component as everywhere else, so `field`, `type` and the error wiring work as
they do there.

    <.input_group>
      <.input_group_addon>
        <.icon name="search" />
      </.input_group_addon>
      <.input_group_input id="search" placeholder="Search" aria-label="Search" />
      <.input_group_addon align="inline-end">
        <.input_group_button size="sm">Go</.input_group_button>
      </.input_group_addon>
    </.input_group>

The parts are shadcn's: `input_group/1`, `input_group_addon/1`,
`input_group_button/1`, `input_group_text/1`, `input_group_input/1` and
`input_group_textarea/1`. An addon's `align` is `inline-start` (the default),
`inline-end`, `block-start` or `block-end`; the two block ones put the addon on
its own row above or below a textarea.

The group is the same box as `input` (`h-9 w-full rounded-md border border-input
shadow-xs`), so it lines up with one in a column. It grows with a textarea or a
block addon.

Inside `<.field>`, spread the field's map on the input inside the group, and
leave the group around it:

    <.field :let={c} field={@form[:website]} label="Website">
      <.input_group>
        <.input_group_addon><.input_group_text>https://</.input_group_text></.input_group_addon>
        <.input_group_input {c} />
      </.input_group>
    </.field>

The group draws an error border while its field is `aria-invalid="true"`.

Clicking an icon or text addon does not move focus to the field, because that
takes a script. Put the field's label in front of it (`<.label for>`) or give
the addon a `<label>` of its own when that matters.

Focus: the group draws the text-field ring (an inset 1.5 px ring in the
full-strength `--ring` colour) when the field inside has keyboard focus, and the
field draws none of its own.

## API Reference

### `<.input_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Dims the addons (`data-disabled="true"`). Disable the field itself as well. |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the group. `role="group"` is set; add `aria-label`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_addon>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `align` | `"inline-start" \| "inline-end" \| "block-start" \| "block-end"` | `"inline-start"` | Where the addon sits: before or after the field, or above or below it. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` |  |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"ghost"` |  |
| `size` | `"xs" \| "sm" \| "icon-xs" \| "icon-sm"` | `"xs"` |  |
| `disabled` | `boolean` | `false` |  |
| `label` | `string` | `nil` | The accessible name. Required for the icon sizes, which have no text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the button: `phx-click`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_text>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` |  |
| `value` | `any` | `—` |  |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, as on `input`. |
| `type` | `string` | `"text"` | As on `input`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.input_group_textarea>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` |  |
| `value` | `any` | `—` |  |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, as on `textarea`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.InputGroup`

`InputGroup(p InputGroupProps)`

InputGroup renders the outer role="group" box around an input or textarea and its addons.

| Field | Type | Description |
| --- | --- | --- |
| `Disabled` | `bool` | Disabled dims the addons (data-disabled="true"). Disable the field too. |
| `Class` | `string` | Merged after the base classes, so the caller wins. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputGroupAddon`

`InputGroupAddon(p InputGroupAddonProps)`

InputGroupAddon holds icons, text or buttons inside an InputGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Align` | `string` | inline-start (the default), inline-end, block-start or block-end. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputGroupButton`

`InputGroupButton(p InputGroupButtonProps)`

InputGroupButton renders a Button sized to sit inside an InputGroupAddon.

| Field | Type | Description |
| --- | --- | --- |
| `Type` | `string` | button (the default), submit or reset. |
| `Variant` | `string` | ghost (the default), default, destructive, outline, secondary or link. |
| `Size` | `string` | xs (the default), sm, icon-xs or icon-sm. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Label` | `string` | Label is the accessible name, required for icon-xs and icon-sm. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputGroupText`

`InputGroupText(p PartProps)`

InputGroupText renders muted inline text inside an InputGroupAddon.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputGroupInput`

`InputGroupInput(p InputGroupInputProps)`

InputGroupInput renders an Input with its own border and ring stripped.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Type` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputGroupTextarea`

`InputGroupTextarea(p InputGroupTextareaProps)`

InputGroupTextarea renders a Textarea with its own border and ring stripped.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. The field's text editing keys apply, and a button inside is
