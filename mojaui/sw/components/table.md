# Table

Jedwali la kawaida kwa sehemu za shadcn: kichwa, mwili, kijachini, mistari, vichwa vya safu wima, seli na maelezo.

```elixir
defmodule MyAppWeb.TableBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @invoices [
    {"INV001", "Paid", "Credit card", "250.00"},
    {"INV002", "Pending", "Bank transfer", "150.00"},
    {"INV003", "Unpaid", "Bank transfer", "350.00"},
    {"INV004", "Paid", "Credit card", "450.00"}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :invoices, @invoices)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head>Status</.table_head>
            <.table_head>Method</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, status, method, amount} <- @invoices}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell>{status(status)}</.table_cell>
            <.table_cell>{method(method)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end

  defp status("Paid"), do: "Paid"
  defp status("Pending"), do: "Pending"
  defp status("Unpaid"), do: "Unpaid"

  defp method("Credit card"), do: "Credit card"
  defp method("Bank transfer"), do: "Bank transfer"
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tableBasic() {
	<div id="example" class="w-full max-w-lg">
		@ui.Table(ui.TableProps{Label: "Recent invoices"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Class: "w-[100px]"}) {
						Invoice
					}
					@ui.TableHead(ui.PartProps{}) {
						Status
					}
					@ui.TableHead(ui.PartProps{}) {
						Method
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Amount
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, inv := range tableInvoices {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ inv.number }
						}
						@ui.TableCell(ui.PartProps{}) {
							{ inv.status }
						}
						@ui.TableCell(ui.PartProps{}) {
							{ inv.method }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ inv.amount }
						}
					}
				}
			}
		}
	</div>
}

type tableInvoice struct {
	number, status, method, amount string
}

var tableInvoices = []tableInvoice{
	{"INV001", "Paid", "Credit card", "250.00"},
	{"INV002", "Pending", "Bank transfer", "150.00"},
	{"INV003", "Unpaid", "Bank transfer", "350.00"},
	{"INV004", "Paid", "Credit card", "450.00"},
}
```

## Usakinishaji

```bash
mix moja_ui.add table
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.table label="Ankara">
  <.table_header>
    <.table_row><.table_head>Ankara</.table_head></.table_row>
  </.table_header>
  <.table_body>
    <.table_row><.table_cell>1042</.table_cell></.table_row>
  </.table_body>
</.table>
```

## Muundo

```text
table
├── table_caption
├── table_header
│   └── table_row → table_head
├── table_body
│   └── table_row → table_cell
└── table_footer
```

## Table au data table

`table/1` inachora HTML. Kwa kupanga, kuchuja na kurasa tumia `data_table/1`.

## Mifano

### Vitendo vya mstari

Menyu mwishoni mwa kila mstari.

```elixir
defmodule MyAppWeb.TableActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Products">
        <.table_header>
          <.table_row>
            <.table_head>Product</.table_head>
            <.table_head class="text-end">Price</.table_head>
            <.table_head class="w-12">
              <span class="sr-only">Actions</span>
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={
            {key, name, price} <- [
              {"mug", "Ceramic mug", "12,000"},
              {"tote", "Cotton tote", "18,500"},
              {"pad", "Notepad", "3,000"}
            ]
          }>
            <.table_cell class="font-medium">{name}</.table_cell>
            <.table_cell class="text-end tabular-nums">{price}</.table_cell>
            <.table_cell>
              <.dropdown_menu id={"#{@id}-#{key}"}>
                <.dropdown_menu_trigger>
                  <button
                    type="button"
                    aria-label={gettext("Actions for %{name}", name: name)}
                    class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
                  >
                    <.icon name="ellipsis" />
                  </button>
                </.dropdown_menu_trigger>
                <.dropdown_menu_content align="end">
                  <.dropdown_menu_item>Edit</.dropdown_menu_item>
                  <.dropdown_menu_item>Duplicate</.dropdown_menu_item>
                  <.dropdown_menu_separator />
                  <.dropdown_menu_item variant="destructive">
                    Delete
                  </.dropdown_menu_item>
                </.dropdown_menu_content>
              </.dropdown_menu>
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ tableActions() {
	{{
		products := []struct{ key, name, price string }{
			{"mug", "Ceramic mug", "12,000"},
			{"tote", "Cotton tote", "18,500"},
			{"pad", "Notepad", "3,000"},
		}
	}}
	<div id="example" class="w-full max-w-lg">
		@ui.Table(ui.TableProps{Label: "Products"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{}) {
						Product
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Price
					}
					@ui.TableHead(ui.PartProps{Class: "w-12"}) {
						<span class="sr-only">Actions</span>
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, p := range products {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ p.name }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ p.price }
						}
						@ui.TableCell(ui.PartProps{}) {
							@ui.DropdownMenu(ui.DropdownMenuProps{ID: "example-" + p.key}) {
								@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
									<button
										type="button"
										aria-label={ fmt.Sprintf("Actions for %v", p.name) }
										class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
									>
										@ui.Icon(ui.IconProps{Name: "ellipsis"})
									</button>
								}
								@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
									@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
										Edit
									}
									@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
										Duplicate
									}
									@ui.DropdownMenuSeparator(ui.PartProps{})
									@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive"}) {
										Delete
									}
								}
							}
						}
					}
				}
			}
		}
	</div>
}
```

### Na kijachini

Jumla chini ya nguzo.

```elixir
defmodule MyAppWeb.TableFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :lines, @lines)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, amount} <- @lines}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
        <.table_footer>
          <.table_row>
            <.table_cell>Total</.table_cell>
            <.table_cell class="text-end tabular-nums">750.00</.table_cell>
          </.table_row>
        </.table_footer>
      </.table>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tableFooter() {
	<div id="example" class="w-full max-w-lg">
		@ui.Table(ui.TableProps{Label: "Recent invoices"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Class: "w-[100px]"}) {
						Invoice
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Amount
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, line := range tableLines {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ line[0] }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ line[1] }
						}
					}
				}
			}
			@ui.TableFooter(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableCell(ui.PartProps{}) {
						Total
					}
					@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
						750.00
					}
				}
			}
		}
	</div>
}

var tableLines = [][2]string{
	{"INV001", "250.00"},
	{"INV002", "150.00"},
	{"INV003", "350.00"},
}
```

### Na safu wima ya visanduku vya kuteua

Safu zinazoweza kuteuliwa, chaguo likiwa kwenye seva.

```elixir
defmodule MyAppWeb.TableCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  # A native checkbox stands in for the `checkbox` component: the row carries
  # `data-state="selected"` and the table does the rest.
  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, selected: MapSet.new(["INV002"]))}

  @impl true
  def handle_event("toggle", %{"id" => id}, socket) do
    selected = socket.assigns.selected

    selected =
      if MapSet.member?(selected, id),
        do: MapSet.delete(selected, id),
        else: MapSet.put(selected, id)

    {:noreply, assign(socket, :selected, selected)}
  end

  def handle_event("toggle_all", _params, socket) do
    ids = for {id, _} <- @lines, do: id
    all? = Enum.all?(ids, &MapSet.member?(socket.assigns.selected, &1))
    {:noreply, assign(socket, :selected, if(all?, do: MapSet.new(), else: MapSet.new(ids)))}
  end

  @impl true
  def render(assigns) do
    ids = for {id, _} <- @lines, do: id

    assigns =
      assigns
      |> assign(:lines, @lines)
      |> assign(:all?, Enum.all?(ids, &MapSet.member?(assigns.selected, &1)))

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table>
        <.table_header>
          <.table_row>
            <.table_head class="w-10">
              <input
                type="checkbox"
                id="select-all"
                class="size-4 accent-primary"
                aria-label="Select all rows"
                checked={@all?}
                phx-click="toggle_all"
                phx-target={@myself}
              />
            </.table_head>
            <.table_head>Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row
            :for={{number, amount} <- @lines}
            data-state={MapSet.member?(@selected, number) && "selected"}
          >
            <.table_cell>
              <input
                type="checkbox"
                id={"select-" <> number}
                class="size-4 accent-primary"
                aria-label={gettext("Select row %{number}", number: number)}
                checked={MapSet.member?(@selected, number)}
                phx-click="toggle"
                phx-value-id={number}
                phx-target={@myself}
              />
            </.table_cell>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTableCheckbox() Example {
	return &tableCheckbox{selected: map[string]bool{"INV002": true}}
}

type tableCheckbox struct {
	selected map[string]bool
}

func (t *tableCheckbox) allSelected() bool {
	for _, line := range tableLines {
		if !t.selected[line[0]] {
			return false
		}
	}
	return true
}

func (t *tableCheckbox) handle(e *Event) {
	switch e.Name {
	case "toggle":
		id := e.get("id")
		if t.selected[id] {
			delete(t.selected, id)
		} else {
			t.selected[id] = true
		}
	case "toggle_all":
		if t.allSelected() {
			t.selected = map[string]bool{}
		} else {
			t.selected = map[string]bool{}
			for _, line := range tableLines {
				t.selected[line[0]] = true
			}
		}
	}
}

templ (t *tableCheckbox) view() {
	<div id="example" class="w-full max-w-lg">
		@ui.Table(ui.TableProps{}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Class: "w-10"}) {
						<input
							type="checkbox"
							id="select-all"
							class="size-4 accent-primary"
							aria-label="Select all rows"
							checked?={ t.allSelected() }
							phx-click="toggle_all"
						/>
					}
					@ui.TableHead(ui.PartProps{}) {
						Invoice
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Amount
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, line := range tableLines {
					@ui.TableRow(ui.TableRowProps{Attrs: tableRowSelected(t.selected[line[0]])}) {
						@ui.TableCell(ui.PartProps{}) {
							<input
								type="checkbox"
								id={ "select-" + line[0] }
								class="size-4 accent-primary"
								aria-label={ fmt.Sprintf("Select row %v", line[0]) }
								checked?={ t.selected[line[0]] }
								phx-click="toggle"
								phx-value-id={ line[0] }
							/>
						}
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ line[0] }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ line[1] }
						}
					}
				}
			}
		}
	</div>
}

var tableLines = [][2]string{
	{"INV001", "250.00"},
	{"INV002", "150.00"},
	{"INV003", "350.00"},
}

func tableRowSelected(on bool) templ.Attributes {
	if on {
		return templ.Attributes{"data-state": "selected"}
	}
	return nil
}
```

### Safu kutoka kwenye stream

Safu mpya zinaongezwa kwa stream ya LiveView; zilizopo hazitumwi tena.

```elixir
defmodule MyAppWeb.TableStream do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.button
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="add"
        phx-target={@myself}
      >Add a call</.button>
      <.table label="Calls">
        <.table_header>
          <.table_row>
            <.table_head>Call</.table_head>
            <.table_head class="text-end">Minutes</.table_head>
          </.table_row>
        </.table_header>
        <.table_body id={"#{@id}-rows"} phx-update="stream">
          <.table_row :for={{dom_id, call} <- @streams.calls} id={dom_id}>
            <.table_cell>{gettext("Call %{n}", n: call.id)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{call.minutes}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(tick: 0, next: 3)
     |> stream_configure(:calls, dom_id: &"call-#{&1.id}")
     |> stream(:calls, [%{id: 1, minutes: 4}, %{id: 2, minutes: 7}])}
  end

  @impl true
  def handle_event("add", _params, socket) do
    n = socket.assigns.next

    {:noreply,
     socket
     |> assign(:next, n + 1)
     |> stream_insert(:calls, %{id: n, minutes: rem(n * 3, 11) + 1})}
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTableStream() Example {
	return &tableStream{
		next: 3,
		calls: []tableCall{
			{id: 1, minutes: 4},
			{id: 2, minutes: 7},
		},
	}
}

type tableCall struct {
	id, minutes int
	isNew       bool
}

type tableStream struct {
	next  int
	calls []tableCall
}

func (t *tableStream) handle(e *Event) {
	if e.Name == "add" {
		n := t.next
		t.next++
		t.calls = []tableCall{{id: n, minutes: (n*3)%11 + 1}}
	}
}

templ (t *tableStream) view() {
	<div id="example" class="grid w-full max-w-md gap-3">
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "justify-self-start",
			Attrs:   moja.OnClick(moja.Post("add")),
		}) {
			Add a call
		}
		@ui.Table(ui.TableProps{Label: "Calls"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{}) {
						Call
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Minutes
					}
				}
			}
			@ui.TableBody(ui.PartProps{
				Attrs: moja.Attrs(templ.Attributes{"id": "example-rows"}, moja.Stream(moja.StreamOptions{})),
			}) {
				for _, call := range t.calls {
					@ui.TableRow(ui.TableRowProps{Attrs: templ.Attributes{"id": fmt.Sprintf("call-%d", call.id)}}) {
						@ui.TableCell(ui.PartProps{}) {
							{ fmt.Sprintf("Call %v", call.id) }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ strconv.Itoa(call.minutes) }
						}
					}
				}
			}
		}
	</div>
}
```

### Na maelezo ya jedwali

Maelezo yanalipa jedwali jina kwa kila mtu.

```elixir
defmodule MyAppWeb.TableCaption do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :lines, @lines)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_caption>A list of your recent invoices</.table_caption>
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, amount} <- @lines}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tableCaption() {
	<div id="example" class="w-full max-w-lg">
		@ui.Table(ui.TableProps{Label: "Recent invoices"}) {
			@ui.TableCaption(ui.PartProps{}) {
				A list of your recent invoices
			}
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Class: "w-[100px]"}) {
						Invoice
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Amount
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, line := range tableLines {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ line[0] }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ line[1] }
						}
					}
				}
			}
		}
	</div>
}

var tableLines = [][2]string{
	{"INV001", "250.00"},
	{"INV002", "150.00"},
	{"INV003", "350.00"},
}
```

### Mistari mifupi chini ya kichwa kinachobaki

Mistari mifupi yenye kivuli inayosogea chini ya kichwa chake.

```elixir
defmodule MyAppWeb.TableLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg overflow-hidden rounded-md border">
      <.table
        size="sm"
        striped
        sticky
        lines="none"
        container_class="max-h-56"
        label="Orders"
      >
        <.table_header>
          <.table_row class="hover:bg-transparent">
            <.table_head class="ps-4">Order number</.table_head>
            <.table_head class="pe-4 text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={n <- 1..14}>
            <.table_cell class="ps-4">{"A-#{1040 + n}"}</.table_cell>
            <.table_cell class="pe-4 text-end tabular-nums">
              {rem(n * 37, 90) + 10}{",000"}
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ tableLooks() {
	<div id="example" class="w-full max-w-lg overflow-hidden rounded-md border">
		@ui.Table(ui.TableProps{
			Size:           "sm",
			Striped:        true,
			Sticky:         true,
			Lines:          "none",
			ContainerClass: "max-h-56",
			Label:          "Orders",
		}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{Class: "hover:bg-transparent"}) {
					@ui.TableHead(ui.PartProps{Class: "ps-4"}) {
						Order number
					}
					@ui.TableHead(ui.PartProps{Class: "pe-4 text-end"}) {
						Amount
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for n := 1; n <= 14; n++ {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "ps-4"}) {
							{ fmt.Sprintf("A-%d", 1040+n) }
						}
						@ui.TableCell(ui.PartProps{Class: "pe-4 text-end tabular-nums"}) {
							{ fmt.Sprintf("%d,000", (n*37)%90+10) }
						}
					}
				}
			}
		}
	</div>
}
```

### Mstari unaoingia

Ni mstari unaoongezwa ukiwa unatazama tu unaoingia. Ya kwanza ipo tu.

```elixir
defmodule MyAppWeb.TableEnter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(:next, 3)
     |> stream_configure(:calls, dom_id: &"enter-call-#{&1.id}")
     |> stream(:calls, [%{id: 2, minutes: 7, new: false}, %{id: 1, minutes: 4, new: false}])}
  end

  @impl true
  def handle_event("add", _params, socket) do
    n = socket.assigns.next
    call = %{id: n, minutes: rem(n * 3, 11) + 1, new: true}
    {:noreply, socket |> assign(:next, n + 1) |> stream_insert(:calls, call, at: 0)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.button
        id={"#{@id}-add"}
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="add"
        phx-target={@myself}
      >Add a call</.button>
      <.table label="Calls">
        <.table_header>
          <.table_row>
            <.table_head>Call</.table_head>
            <.table_head class="text-end">Minutes</.table_head>
          </.table_row>
        </.table_header>
        <.table_body id={"#{@id}-rows"} phx-update="stream">
          <.table_row :for={{dom_id, call} <- @streams.calls} id={dom_id} enter={call.new}>
            <.table_cell>{gettext("Call %{n}", n: call.id)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{call.minutes}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTableEnter() Example {
	return &tableEnter{
		next: 3,
		calls: []tableCall{
			{id: 2, minutes: 7},
			{id: 1, minutes: 4},
		},
	}
}

type tableCall struct {
	id, minutes int
	isNew       bool
}

type tableEnter struct {
	next  int
	calls []tableCall
}

func (t *tableEnter) handle(e *Event) {
	if e.Name == "add" {
		n := t.next
		t.next++
		t.calls = []tableCall{{id: n, minutes: (n*3)%11 + 1, isNew: true}}
	}
}

templ (t *tableEnter) view() {
	<div id="example" class="grid w-full max-w-md gap-3">
		@ui.Button(ui.ButtonProps{
			ID:      "example-add",
			Variant: "outline",
			Size:    "sm",
			Class:   "justify-self-start",
			Attrs:   templ.Attributes{"phx-click": "add"},
		}) {
			Add a call
		}
		@ui.Table(ui.TableProps{Label: "Calls"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{}) {
						Call
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						Minutes
					}
				}
			}
			@ui.TableBody(ui.PartProps{
				Attrs: moja.Attrs(templ.Attributes{"id": "example-rows"}, moja.Stream(moja.StreamOptions{})),
			}) {
				for _, call := range t.calls {
					@ui.TableRow(ui.TableRowProps{Enter: call.isNew, Attrs: tableCallAttrs(call)}) {
						@ui.TableCell(ui.PartProps{}) {
							{ fmt.Sprintf("Call %v", call.id) }
						}
						@ui.TableCell(ui.PartProps{Class: "text-end tabular-nums"}) {
							{ strconv.Itoa(call.minutes) }
						}
					}
				}
			}
		}
	</div>
}

func tableCallAttrs(c tableCall) templ.Attributes {
	attrs := templ.Attributes{"id": fmt.Sprintf("enter-call-%d", c.id)}
	if c.isNew {
		return moja.Attrs(attrs, moja.StreamAt(0))
	}
	return attrs
}
```

### Kulia kwenda kushoto

Nguzo zinaanzia kulia.

```elixir
defmodule MyAppWeb.TableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.table label="الفواتير">
        <.table_header>
          <.table_row>
            <.table_head>{"الفاتورة"}</.table_head><.table_head class="text-end">
              {"المبلغ"}
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row>
            <.table_cell>1042</.table_cell><.table_cell class="text-end">12,000</.table_cell>
          </.table_row>
          <.table_row>
            <.table_cell>1043</.table_cell><.table_cell class="text-end">18,500</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tableRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-md">
		@ui.Table(ui.TableProps{Label: "الفواتير"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{}) {
						الفاتورة
					}
					@ui.TableHead(ui.PartProps{Class: "text-end"}) {
						المبلغ
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableCell(ui.PartProps{}) {
						1042
					}
					@ui.TableCell(ui.PartProps{Class: "text-end"}) {
						12,000
					}
				}
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableCell(ui.PartProps{}) {
						1043
					}
					@ui.TableCell(ui.PartProps{Class: "text-end"}) {
						18,500
					}
				}
			}
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. `table/1` inaweka `<table>` ndani ya kontena la `relative w-full overflow-x-auto`, kwa hiyo jedwali pana linasogea ndani ya ukurasa na si ukurasa wenyewe. Hili ni jedwali la kawaida; jedwali la data (kupanga, kuchuja, kuchagua) ni kijenzi kingine.

```heex
<.table>
  <.table_caption>Orodha ya ankara za hivi karibuni</.table_caption>
  <.table_header>
    <.table_row>
      <.table_head>Ankara</.table_head>
      <.table_head class="text-end">Kiasi</.table_head>
    </.table_row>
  </.table_header>
  <.table_body>
    <.table_row>
      <.table_cell class="font-medium">INV001</.table_cell>
      <.table_cell class="text-end tabular-nums">250.00</.table_cell>
    </.table_row>
  </.table_body>
</.table>
```

Namba zinapangika sawa ukiweka darasa la `tabular-nums` kwenye seli zake (na `text-end` ili zikae mwisho wa safu wima). Mstari uliochaguliwa una `data-state="selected"`, unaoupa rangi ya `bg-muted`; mstari hauna `aria-selected`, kwa sababu mstari wa jedwali hauchaguliwi wenyewe. Taja uteuzi kwa kisanduku cha kuteua ndani ya mstari.

`size` ni kimo cha mistari (`sm`, `default`, `lg`), `striped` hutia kivuli kila mstari wa pili, na `lines` huchora mistari kati ya seli pia (`cells`), au haichori kabisa (`none`). `sticky` hubakiza kichwa kikionekana mistari ikisogea chini yake; lipe kontena kimo, na taja uso ikiwa si wa ukurasa:

```heex
<.table size="sm" striped sticky container_class="max-h-96">…</.table>
<.table sticky class="[--table-surface:var(--card)]" container_class="max-h-96">…</.table>
```

`enter` kwenye `table_row` hufanya mstari huo uingie unapoongezwa. Iweke tu kwenye mstari unaofika mtu akiwa anatazama, kama ule unaowekwa na `stream_insert/3`, si kwenye mistari ambayo ukurasa unaanza nayo.

## Marejeo ya API

### `<.table>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | hutaja kontena linalosogea na kulifanya lifikiwe kwa Tab, ili vitufe vya mishale visogeze jedwali lililo pana kuliko skrini. Iweke kama hakuna seli yenye kiungo au kidhibiti. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kimo cha mistari: `sm`, `default` au `lg`. |
| `striped` | `boolean` | `false` | hutia kivuli kila mstari wa pili. |
| `lines` | `"rows" \| "cells" \| "none"` | `"rows"` | mistari kati ya safu (`rows`), na kati ya seli pia (`cells`), au hakuna (`none`). |
| `sticky` | `boolean` | `false` | kichwa hubaki mistari ikisogea. Inahitaji kimo kwenye `container_class`. |
| `container_class` | `any` | `nil` | madarasa ya kisanduku kinachosogea, kwa mfano `max-h-96` ili jedwali lisogee chini ndani yake pia. |
| `class` | `any` | `nil` | madarasa ya ziada, kwenye `<table>`. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<table>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za jedwali. |

### `<.table_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<thead>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | mistari ya vichwa. |

### `<.table_body>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<tbody>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | mistari ya jedwali. |

### `<.table_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<tfoot>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | mistari ya jumla. |

### `<.table_row>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `enter` | `boolean` | `false` | mstari huingia unapoongezwa. Kwa mstari unaofika baadaye, kama kutoka kwenye mkondo. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<tr>`: `data-state`, `id`, `phx-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | seli au vichwa. |

### `<.table_head>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<th>`: `scope`, `colspan`, `rowspan`, `abbr`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | jina la safu wima. |

### `<.table_cell>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<td>`: `colspan`, `rowspan`, `headers`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya seli. |

### `<.table_caption>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<caption>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya jedwali. Yanakaa chini ya jedwali (`caption-bottom`). |

## Marejeo ya API (Go)

### `ui.Table`

`Table(p TableProps)`

Table renders a <table> inside a horizontal scrolling container.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | hutaja kontena linalosogea na kulifanya lifikiwe kwa Tab, ili vitufe vya mishale visogeze jedwali lililo pana kuliko skrini. Iweke kama hakuna seli yenye kiungo au kidhibiti. |
| `Size` | `string` | kimo cha mistari: `sm`, `default` au `lg`. |
| `Striped` | `bool` | hutia kivuli kila mstari wa pili. |
| `Lines` | `string` | mistari kati ya safu (`rows`), na kati ya seli pia (`cells`), au hakuna (`none`). |
| `Sticky` | `bool` | Sticky keeps the heading in view while the rows scroll. Needs a height in ContainerClass. |
| `ContainerClass` | `string` | madarasa ya kisanduku kinachosogea, kwa mfano `max-h-96` ili jedwali lisogee chini ndani yake pia. |
| `Class` | `string` | madarasa ya ziada, kwenye `<table>`. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableHeader`

`TableHeader(p PartProps)`

TableHeader renders <thead>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableBody`

`TableBody(p PartProps)`

TableBody renders <tbody>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableFooter`

`TableFooter(p PartProps)`

TableFooter renders <tfoot>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableRow`

`TableRow(p TableRowProps)`

TableRow renders <tr>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Enter` | `bool` | mstari huingia unapoongezwa. Kwa mstari unaofika baadaye, kama kutoka kwenye mkondo. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableHead`

`TableHead(p PartProps)`

TableHead renders <th>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableCell`

`TableCell(p PartProps)`

TableCell renders <td>.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TableCaption`

`TableCaption(p PartProps)`

TableCaption renders <caption> below the table.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Seli hazipati kitovu; viungo na vidhibiti vilivyomo ndani yake vinapata. Ukiweka `label`, kontena linafikiwa kwa Tab na vitufe vya mishale vinalisogeza.
