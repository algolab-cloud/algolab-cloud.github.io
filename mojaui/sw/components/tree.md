# Tree

Orodha yenye ngazi ambayo matawi yake hufunguka na kufungwa, kwa chaguo moja, kadhaa pamoja na wazazi wake, au viungo, na vitu vinavyotumwa na seva.

```elixir
defmodule MyAppWeb.TreeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tree

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, folder: "letters", open: [])}

  # `?open=office,staff` shows those folders open from the first render.
  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    case assigns do
      %{params: %{"open" => open}} -> {:ok, assign(socket, :open, String.split(open, ","))}
      _ -> {:ok, socket}
    end
  end

  @impl true
  def handle_event("pick", %{"value" => value}, socket),
    do: {:noreply, assign(socket, folder: value)}

  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, folder: "letters")}

  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, open: open)}

  def handle_event("all", _params, socket),
    do: {:noreply, assign(socket, open: ~w(office staff field))}

  defp name(items, value) do
    Enum.find_value(items, fn
      %{value: ^value, label: label} -> label
      %{children: children} -> name(children, value)
      _ -> nil
    end)
  end

  defp items do
    [
      %{
        value: "office",
        label: "Office",
        children: [
          %{value: "letters", label: "Letters"},
          %{value: "invoices", label: "Invoices"},
          %{
            value: "staff",
            label: "Staff",
            children: [
              %{value: "leave", label: "Leave requests"},
              %{value: "contracts", label: "Contracts"}
            ]
          }
        ]
      },
      %{
        value: "field",
        label: "Field work",
        children: [%{value: "visits", label: "Site visits"}]
      },
      %{value: "archive", label: "Old files"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <.tree
        id="tree-basic"
        label="Folders"
        items={items()}
        value={@folder}
        open={@open}
        on_change="pick"
        on_open_change="open"
        target={@myself}
      />
      <p class="text-sm text-muted-foreground">
        Chosen: <span id="tree-basic-value">{name(items(), @folder)}</span>
        <span id="tree-basic-tick" class="sr-only">{@tick}</span>
      </p>
      <p class="text-sm text-muted-foreground">
        {gettext("Open folders: %{n}", n: length(@open))}
      </p>
      <button
        type="button"
        id="tree-basic-all"
        class="min-h-6 justify-self-start rounded-md text-sm underline underline-offset-4"
        phx-click="all"
        phx-target={@myself}
      >
        Open all folders
      </button>
      <button
        type="button"
        id="tree-basic-reset"
        class="min-h-6 justify-self-start rounded-md text-sm underline underline-offset-4"
        phx-click="reset"
        phx-target={@myself}
      >
        Back to letters
      </button>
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
	"fmt"
	"net/url"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTreeBasic() Example { return &treeBasic{folder: "letters", open: []string{}} }

type treeBasic struct {
	folder string
	open   []string
	count  int
}

func (t *treeBasic) tick(n int) { t.count = n }

func (t *treeBasic) params(q url.Values) {
	if open := q.Get("open"); open != "" {
		t.open = strings.Split(open, ",")
	}
}

func (t *treeBasic) handle(e *Event) {
	switch e.Name {
	case "pick":
		t.folder = e.get("value")
	case "reset":
		t.folder = "letters"
	case "open":
		t.open = e.all("open")
	case "all":
		t.open = []string{"office", "staff", "field"}
	}
}

templ (t *treeBasic) view() {
	{{ items := treeBasicItems(ctx) }}
	<div id="example" class="grid w-full max-w-xs gap-3">
		@ui.Tree(ui.TreeProps{
			Control:      ui.Control{ID: "tree-basic", Value: t.folder},
			Label:        "Folders",
			Items:        items,
			Open:         t.open,
			OnChange:     moja.Post("pick"),
			OnOpenChange: moja.Post("open"),
		})
		<p class="text-sm text-muted-foreground">
			Chosen: <span id="tree-basic-value">{ treeFindLabel(items, t.folder) }</span>
			<span id="tree-basic-tick" class="sr-only">{ strconv.Itoa(t.count) }</span>
		</p>
		<p class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Open folders: %v", len(t.open)) }
		</p>
		<button
			type="button"
			id="tree-basic-all"
			class="min-h-6 justify-self-start rounded-md text-sm underline underline-offset-4"
			{ moja.OnClick(moja.Post("all"))... }
		>
			Open all folders
		</button>
		<button
			type="button"
			id="tree-basic-reset"
			class="min-h-6 justify-self-start rounded-md text-sm underline underline-offset-4"
			{ moja.OnClick(moja.Post("reset"))... }
		>
			Back to letters
		</button>
	</div>
}

func treeFindLabel(items []ui.TreeItem, value string) string {
	for _, item := range items {
		if item.Value == value {
			return item.Label
		}
		if found := treeFindLabel(item.Children, value); found != "" {
			return found
		}
	}
	return ""
}

func treeBasicItems(ctx context.Context) []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "office",
			Label: "Office",
			Children: []ui.TreeItem{
				{Value: "letters", Label: "Letters"},
				{Value: "invoices", Label: "Invoices"},
				{
					Value: "staff",
					Label: "Staff",
					Children: []ui.TreeItem{
						{Value: "leave", Label: "Leave requests"},
						{Value: "contracts", Label: "Contracts"},
					},
				},
			},
		},
		{
			Value: "field",
			Label: "Field work",
			Children: []ui.TreeItem{
				{Value: "visits", Label: "Site visits"},
			},
		},
		{Value: "archive", Label: "Old files"},
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add tree
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.tree id="folders" label="Folda" items={[%{value: "docs", label: "Nyaraka", children: [%{value: "a", label: "Mpango"}]}]} open={["docs"]} />
```

## Muundo

```text
tree
└── items (value, label, children)
```

## Ufikivu

Kituo kimoja cha Tab kwa mti mzima. Vitufe vya mishale vinahamisha na kufungua matawi.

## Mifano

### Chaguo kadhaa kwenye fomu

Vipengee kadhaa vilivyoteuliwa na kutumwa na fomu.

```elixir
defmodule MyAppWeb.TreeMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Tree

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"areas" => ["read"]}, as: "role") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"role" => params}, socket),
    do: {:noreply, assign(socket, form: role_form(params))}

  def handle_event("save", %{"role" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    {:noreply, assign(socket, form: role_form(params), saved: saved(chosen(params)))}
  end

  def handle_event("all", _params, socket),
    do: {:noreply, assign(socket, form: role_form(%{"areas" => ~w(read write money)}))}

  defp saved([]), do: nil

  defp saved(values) do
    names =
      for item <- items(),
          leaf <- Map.get(item, :children, [item]),
          into: %{},
          do: {leaf.value, leaf.label}

    Enum.map_join(values, ", ", &names[&1])
  end

  defp chosen(params), do: params |> Map.get("areas", []) |> Enum.reject(&(&1 == ""))

  defp role_form(params) do
    errors = if chosen(params) == [], do: [areas: {"choose at least one", []}], else: []
    to_form(params, as: "role", errors: errors)
  end

  defp items do
    [
      %{
        value: "records",
        label: "Records",
        children: [
          %{value: "read", label: "Read"},
          %{value: "write", label: "Change"}
        ]
      },
      %{value: "money", label: "Payments"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id="tree-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field
          :let={c}
          field={@form[:areas]}
          id="tree-areas"
          label="What this role may do"
        >
          <.tree
            id={c.id}
            name={c.name}
            value={c.value}
            aria-describedby={c[:"aria-describedby"]}
            aria-invalid={c[:"aria-invalid"]}
            label="What this role may do"
            choice="multiple"
            items={items()}
          />
        </.field>
        <div class="flex gap-2">
          <.button type="submit">Save</.button>
          <.button type="button" id="tree-all" variant="outline" phx-click="all" phx-target={@myself}>
            Choose all
          </.button>
        </div>
        <p :if={@saved} class="text-sm text-muted-foreground">
          Saved: <span id="tree-saved">{@saved}</span>
        </p>
      </.form>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTreeMultiple() Example { return &treeMultiple{areas: []string{"read"}} }

type treeMultiple struct {
	areas []string
	saved string
	used  bool
}

func (t *treeMultiple) handle(e *Event) {
	switch e.Name {
	case "validate":
		t.areas = treeChosenAreas(e.all("role[areas][]"))
		t.used = true
	case "save":
		t.areas = treeChosenAreas(e.all("role[areas][]"))
		t.used = true
		t.saved = treeSavedLabels(e.ctx, t.areas)
	case "all":
		t.areas = []string{"read", "write", "money"}
		t.used = false
	}
}

templ (t *treeMultiple) view() {
	{{
		field := ui.FieldProps{
			ID:    "tree-areas",
			Name:  "role[areas]",
			Label: "What this role may do",
		}
		if t.used && len(t.areas) == 0 {
			field.Errors = []string{"choose at least one"}
		}
		ctrl := field.Control()
	}}
	<div id="example" class="w-full max-w-xs">
		<form
			id="tree-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.Tree(ui.TreeProps{
					Control: ctrl,
					Values:  t.areas,
					Label:   "What this role may do",
					Choice:  "multiple",
					Items:   treeMultipleItems(ctx),
				})
			}
			<div class="flex gap-2">
				@ui.Button(ui.ButtonProps{Type: "submit"}) {
					Save
				}
				@ui.Button(ui.ButtonProps{
					Type:    "button",
					ID:      "tree-all",
					Variant: "outline",
					Attrs:   moja.OnClick(moja.Post("all")),
				}) {
					Choose all
				}
			</div>
			if t.saved != "" {
				<p class="text-sm text-muted-foreground">
					Saved: <span id="tree-saved">{ t.saved }</span>
				</p>
			}
		</form>
	</div>
}

func treeFindLabel(items []ui.TreeItem, value string) string {
	for _, item := range items {
		if item.Value == value {
			return item.Label
		}
		if found := treeFindLabel(item.Children, value); found != "" {
			return found
		}
	}
	return ""
}

func treeChosenAreas(raw []string) []string {
	var out []string
	for _, v := range raw {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func treeMultipleItems(ctx context.Context) []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "records",
			Label: "Records",
			Children: []ui.TreeItem{
				{Value: "read", Label: "Read"},
				{Value: "write", Label: "Change"},
			},
		},
		{Value: "money", Label: "Payments"},
	}
}

func treeSavedLabels(ctx context.Context, values []string) string {
	if len(values) == 0 {
		return ""
	}
	items := treeMultipleItems(ctx)
	names := make([]string, len(values))
	for i, v := range values {
		names[i] = treeFindLabel(items, v)
	}
	return strings.Join(names, ", ")
}
```

### Vitu kutoka kwa seva

Watoto wanapakiwa kutoka seva tawi linapofunguka.

```elixir
defmodule MyAppWeb.TreeLazy do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tree

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, loaded: %{}, failed: %{}, asked: 0)}

  @impl true
  def handle_event("load", %{"value" => value}, socket) do
    %{loaded: loaded, failed: failed, asked: asked} = socket.assigns
    asked = asked + 1

    # The last branch fails the first time, to show what that looks like.
    if value == "west" and not Map.has_key?(failed, value) do
      {:noreply, assign(socket, asked: asked, failed: Map.put(failed, value, asked))}
    else
      {:noreply,
       assign(socket,
         asked: asked,
         loaded: Map.put(loaded, value, villages(value)),
         failed: Map.delete(failed, value)
       )}
    end
  end

  defp villages(region) do
    for n <- 1..3,
        do: %{value: "#{region}-#{n}", label: gettext("Village %{n}", n: n)}
  end

  defp items(loaded, failed) do
    for {value, label} <- [
          {"north", "Northern region"},
          {"south", "Southern region"},
          {"west", "Western region"}
        ] do
      case loaded do
        %{^value => children} -> %{value: value, label: label, children: children}
        _ -> %{value: value, label: label, lazy: true, failed: failed[value]}
      end
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.tree
        id="tree-lazy"
        label="Regions"
        items={items(@loaded, @failed)}
        on_load="load"
        target={@myself}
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
	"context"
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTreeLazy() Example { return &treeLazy{loaded: map[string]bool{}, failed: map[string]int{}} }

type treeLazy struct {
	loaded map[string]bool
	failed map[string]int
	asked  int
}

func (t *treeLazy) handle(e *Event) {
	if e.Name == "load" {
		value := e.get("value")
		t.asked++
		if value == "west" && t.failed[value] == 0 {
			t.failed[value] = t.asked
		} else {
			t.loaded[value] = true
			delete(t.failed, value)
		}
	}
}

func (t *treeLazy) items(ctx context.Context) []ui.TreeItem {
	regions := []struct{ value, label string }{
		{"north", "Northern region"},
		{"south", "Southern region"},
		{"west", "Western region"},
	}
	out := make([]ui.TreeItem, len(regions))
	for i, r := range regions {
		if t.loaded[r.value] {
			villages := make([]ui.TreeItem, 3)
			for n := 1; n <= 3; n++ {
				villages[n-1] = ui.TreeItem{
					Value: r.value + "-" + strconv.Itoa(n),
					Label: fmt.Sprintf("Village %v", n),
				}
			}
			out[i] = ui.TreeItem{Value: r.value, Label: r.label, Children: villages}
		} else {
			failed := ""
			if n := t.failed[r.value]; n > 0 {
				failed = strconv.Itoa(n)
			}
			out[i] = ui.TreeItem{Value: r.value, Label: r.label, Lazy: true, Failed: failed}
		}
	}
	return out
}

templ (t *treeLazy) view() {
	<div id="example" class="w-full max-w-xs">
		@ui.Tree(ui.TreeProps{
			Control: ui.Control{ID: "tree-lazy"},
			Label:   "Regions",
			Items:   t.items(ctx),
			OnLoad:  moja.Post("load"),
		})
	</div>
}
```

### Kurasa za kutembelea

Mti wa kurasa za kwenda.

```elixir
defmodule MyAppWeb.TreeLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tree

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns) |> assign_new(:page, fn -> "settings" end)

    case assigns do
      %{params: %{"page" => page}} -> {:ok, assign(socket, :page, page)}
      _ -> {:ok, socket}
    end
  end

  defp title_of(items, value) do
    Enum.find_value(items, fn
      %{value: ^value, label: label} -> label
      %{children: children} -> title_of(children, value)
      _ -> nil
    end)
  end

  defp items do
    [
      %{
        value: "people",
        label: "People",
        icon: "users",
        children: [
          %{value: "members", label: "Members", patch: "?page=members"},
          %{value: "guests", label: "Guests", patch: "?page=guests"}
        ]
      },
      %{
        value: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <.tree
        id="tree-links"
        label="Pages"
        choice="none"
        items={items()}
        value={@page}
      />
      <p id="tree-links-page" class="text-sm text-muted-foreground">
        {gettext("Open page: %{page}", page: title_of(items(), @page))}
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
	"fmt"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTreeLinks() Example { return &treeLinks{page: "settings"} }

type treeLinks struct{ page string }

func (t *treeLinks) params(q url.Values) {
	if p := q.Get("page"); p != "" {
		t.page = p
	}
}

templ (t *treeLinks) view() {
	{{ items := treeLinksItems(ctx) }}
	<div id="example" class="grid w-full max-w-xs gap-3">
		@ui.Tree(ui.TreeProps{
			Control: ui.Control{ID: "tree-links", Value: t.page},
			Label:   "Pages",
			Choice:  "none",
			Items:   items,
		})
		<p id="tree-links-page" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Open page: %v", treeFindLabel(items, t.page)) }
		</p>
	</div>
}

func treeFindLabel(items []ui.TreeItem, value string) string {
	for _, item := range items {
		if item.Value == value {
			return item.Label
		}
		if found := treeFindLabel(item.Children, value); found != "" {
			return found
		}
	}
	return ""
}

func treeLinksItems(ctx context.Context) []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.TreeItem{
				{Value: "members", Label: "Members", Patch: "?page=members"},
				{Value: "guests", Label: "Guests", Patch: "?page=guests"},
			},
		},
		{
			Value: "settings",
			Label: "Settings",
			Icon:  "settings",
			Patch: "?page=settings",
		},
	}
}
```

### Imezimwa, imekosewa na tupu

Miti iliyozimwa, yenye kosa na tupu.

```elixir
defmodule MyAppWeb.TreeStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tree

  defp items do
    [
      %{value: "monthly", label: "Monthly"},
      %{value: "yearly", label: "Yearly", disabled: true},
      %{
        value: "older",
        label: "Plans",
        children: [%{value: "weekly", label: "Weekly"}]
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <.tree
        id="tree-states"
        label="Plans, one not offered"
        choice="multiple"
        items={items()}
        value={["monthly"]}
      />
      <.tree
        id="tree-disabled"
        label="Plans, closed for changes"
        items={items()}
        value="monthly"
        disabled
      />
      <div class="grid gap-1">
        <.tree
          id="tree-invalid"
          label="Plan to renew"
          items={items()}
          aria-describedby="tree-invalid-error"
          invalid
          class="rounded-md border border-destructive p-1"
        />
        <p id="tree-invalid-error" class="text-sm text-destructive">
          Choose a plan.
        </p>
      </div>
      <.tree id="tree-empty" label="Saved searches" items={[]} />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

// --- states ---
templ treeStates() {
	{{
		items := []ui.TreeItem{
			{Value: "monthly", Label: "Monthly"},
			{Value: "yearly", Label: "Yearly", Disabled: true},
			{
				Value: "older",
				Label: "Plans",
				Children: []ui.TreeItem{
					{Value: "weekly", Label: "Weekly"},
				},
			},
		}
	}}
	<div id="example" class="grid w-full max-w-xs gap-6">
		@ui.Tree(ui.TreeProps{
			Control: ui.Control{ID: "tree-states"},
			Label:   "Plans, one not offered",
			Choice:  "multiple",
			Items:   items,
			Values:  []string{"monthly"},
		})
		@ui.Tree(ui.TreeProps{
			Control: ui.Control{ID: "tree-disabled", Value: "monthly", Disabled: true},
			Label:   "Plans, closed for changes",
			Items:   items,
		})
		<div class="grid gap-1">
			@ui.Tree(ui.TreeProps{
				Control: ui.Control{ID: "tree-invalid", Invalid: true, DescribedBy: "tree-invalid-error"},
				Label:   "Plan to renew",
				Items:   items,
				Class:   "rounded-md border border-destructive p-1",
			})
			<p id="tree-invalid-error" class="text-sm text-destructive">
				Choose a plan.
			</p>
		</div>
		@ui.Tree(ui.TreeProps{
			Control: ui.Control{ID: "tree-empty"},
			Label:   "Saved searches",
		})
	</div>
}
```

### Mistari ya matawi, safu fupi na mwendo

Mstari chini ya kila tawi lililofunguliwa, safu fupi kwa paneli ya pembeni, na vitu vinavyoingia.

```elixir
defmodule MyAppWeb.TreeLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tree

  @impl true
  def mount(socket), do: {:ok, assign(socket, folder: "letters", open: ["office"])}

  @impl true
  def handle_event("pick", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :folder, value)}

  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  defp items do
    [
      %{
        value: "office",
        label: "Office",
        icon: "folder",
        children: [
          %{value: "letters", label: "Letters", icon: "file"},
          %{value: "invoices", label: "Invoices", icon: "file"},
          %{
            value: "staff",
            label: "Staff",
            icon: "folder",
            children: [
              %{value: "leave", label: "Leave requests", icon: "file"},
              %{value: "contracts", label: "Contracts", icon: "file"}
            ]
          }
        ]
      },
      %{value: "archive", label: "Old files", icon: "file"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.tree
        id="tree-looks"
        label="Folders"
        items={items()}
        value={@folder}
        open={@open}
        guides
        size="sm"
        animate
        on_change="pick"
        on_open_change="open"
        target={@myself}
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
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTreeLooks() Example { return &treeLooks{folder: "letters", open: []string{"office"}} }

type treeLooks struct {
	folder string
	open   []string
}

func (t *treeLooks) handle(e *Event) {
	switch e.Name {
	case "pick":
		t.folder = e.get("value")
	case "open":
		t.open = e.all("open")
	}
}

templ (t *treeLooks) view() {
	<div id="example" class="w-full max-w-xs">
		@ui.Tree(ui.TreeProps{
			Control:      ui.Control{ID: "tree-looks", Value: t.folder},
			Label:        "Folders",
			Items:        treeLooksItems(ctx),
			Open:         t.open,
			Guides:       true,
			Size:         "sm",
			Animate:      true,
			OnChange:     moja.Post("pick"),
			OnOpenChange: moja.Post("open"),
		})
	</div>
}

func treeLooksItems(ctx context.Context) []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "office",
			Label: "Office",
			Icon:  "folder",
			Children: []ui.TreeItem{
				{Value: "letters", Label: "Letters", Icon: "file"},
				{Value: "invoices", Label: "Invoices", Icon: "file"},
				{
					Value: "staff",
					Label: "Staff",
					Icon:  "folder",
					Children: []ui.TreeItem{
						{Value: "leave", Label: "Leave requests", Icon: "file"},
						{Value: "contracts", Label: "Contracts", Icon: "file"},
					},
				},
			},
		},
		{Value: "archive", Label: "Old files", Icon: "file"},
	}
}
```

## Kuhusu

Kimejengwa juu ya mti wa UI SDK (`import "moja_ui/tree"`). Inabaki hai, ili seva iweze kuongeza vitu kwenye tawi. Hook iliyo ndani ya kijenzi (`phx-hook=".Tree"`) hulinganisha sehemu za fomu na matawi ambayo seva imeweka alama au kufungua.

```heex
<.tree id="folders" label="Folda" items={@folders} value={@folder} on_change="pick" />
```

### Vitu

`items` ni orodha ya ramani (funguo za atomu au maneno): `value` (ya kipekee) na `label`; `children` kwa tawi; `lazy: true` badala ya `children` kwa tawi ambalo seva hutuma vitu vyake linapofunguliwa; `failed` upakiaji ukishindikana; `disabled`, `icon`; na `navigate`, `patch` au `href` kwa `choice="none"`.

### Chaguo na thamani

`choice="single"` huchagua kitu kimoja: `value` ni thamani yake. `choice="multiple"` huipa kila kitu kisanduku: `value` ni orodha ya majani yaliyochaguliwa; kuchagua tawi huchagua vyote vilivyo ndani, na tawi lenye baadhi tu huonyesha mstari. `choice="none"` ni ya urambazaji: `value` huweka alama kwenye ukurasa wa sasa.

`on_change` inapokea `%{"id" => id, "value" => value}`. Ukiwa na `name` au `field`, thamani pia huingia kwenye sehemu zilizofichwa, ili `phx-change` na kutuma fomu viitume; zikiwa kadhaa jina huishia na `[]`, na kutochagua chochote hutuma neno tupu moja.

### Matawi yaliyofunguliwa na upakiaji

`open` huorodhesha matawi yaliyofunguliwa. Iache ili kivinjari kikumbuke; itoe, pamoja na `on_open_change`, seva ikiyamiliki. Tawi la `lazy` hutuma `on_load` linapofunguliwa mara ya kwanza. Jibu kwa kuweka `children` kwenye kitu hicho. Ikishindikana weka `failed`. Baada ya sekunde kumi bila jibu huhesabiwa kuwa imeshindikana.

`guides` huchora mstari chini ya kila tawi lililofunguliwa. `size="sm"` hupunguza kimo cha mistari, kwa paneli ya pembeni. Ukiwa na `animate` vitu vya tawi huingia linapofunguka.

## Marejeo ya API

### `<.tree>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika isipokuwa `field` imetolewa. |
| `label` | `string` | `nil` | jina la mti kwa teknolojia saidizi. |
| `items` (Inahitajika) | `list` | `—` | vitu vyenye ngazi. |
| `choice` | `"single" \| "multiple" \| "none"` | `"single"` | `single`, `multiple` (visanduku) au `none` (urambazaji). |
| `value` | `any` | `—` | thamani iliyochaguliwa, au orodha ya zilizowekwa alama. |
| `open` | `list` | `nil` | matawi yaliyofunguliwa, seva inapoyatunza. |
| `name` | `string` | `—` | jina ambalo thamani hutumwa nalo. Ukiwa na `field` hutoka humo. |
| `field` | `Phoenix.HTML.FormField` | `—` | sehemu ya fomu. Hutoa `id`, jina, thamani na hali ya hitilafu. |
| `disabled` | `boolean` | `false` | mti wote umezimwa. |
| `invalid` | `boolean` | `false` | una hitilafu. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la thamani mpya. |
| `on_open_change` | `any` | `nil` | la matawi yaliyofunguliwa. |
| `on_load` | `any` | `nil` | la kupakia tawi. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `guides` | `boolean` | `false` | huchora mstari chini ya kila tawi lililofunguliwa. |
| `size` | `"default" \| "sm"` | `"default"` | `sm`: mistari ya 28 px, kwa paneli ya pembeni. Kwenye simu hubaki na kimo chake. |
| `animate` | `boolean` | `false` | vitu vya tawi huingia linapofunguka. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye mti. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. `aria-describedby` huenda kwenye mti. |

## Marejeo ya API (Go)

### `ui.Tree`

`Tree(p TreeProps)`

Tree renders a nested tree view backed by UI SDK's <ui-tree> and the .Tree hook.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Values` | `[]string` | Values are the checked values when Choice is "multiple". |
| `Label` | `string` | jina la mti kwa teknolojia saidizi. |
| `Items` | `[]TreeItem` | vitu vyenye ngazi. |
| `Choice` | `string` | `single`, `multiple` (visanduku) au `none` (urambazaji). |
| `Open` | `[]string` | matawi yaliyofunguliwa, seva inapoyatunza. |
| `OnChange` | `moja.JS` | OnChange is sent when the selection or checked values change. |
| `OnOpenChange` | `moja.JS` | la matawi yaliyofunguliwa. |
| `OnLoad` | `moja.JS` | la kupakia tawi. |
| `Guides` | `bool` | huchora mstari chini ya kila tawi lililofunguliwa. |
| `Size` | `string` | default or sm. |
| `Animate` | `bool` | vitu vya tawi huingia linapofunguka. |
| `Class` | `string` | madarasa ya ziada kwenye mti. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TreeItem`

TreeItem is one node in a Tree.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Children` | `[]TreeItem` | Children makes this item a branch when non-nil (even if empty). |
| `Lazy` | `bool` | Lazy marks a branch whose children are loaded from the server on first open. |
| `Failed` | `string` | Failed marks a lazy branch whose load failed (e.g. "true" or an attempt number). |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Icon` | `string` | Icon is an optional Lucide icon name. |
| `Href` | `string` | Href or Patch makes the row a link when Choice is "none". |
| `Patch` | `string` |  |

## Kibodi

Mtindo: Tree View

| Kitufe | Kitendo |
| --- | --- |
| `ArrowDown`, `ArrowUp` | Husogea kwenye kitu kinachofuata au kilichotangulia kinachoonekana |
| `ArrowRight` | Hufungua tawi, au huingia kwenye kitu chake cha kwanza (kushoto kwa maandishi ya kulia kwenda kushoto) |
| `ArrowLeft` | Hufunga tawi, au hurudi kwa mzazi wake (kulia kwa maandishi ya kulia kwenda kushoto) |
| `Home`, `End` | Husogea kwenye kitu cha kwanza au cha mwisho kinachoonekana |
| `*` | Hufungua matawi yote yaliyo ngazi moja na kitu hiki |
| `Enter` | Huchagua kitu, au hufuata kiungo chake |
| `Space` | Huweka au huondoa alama kwenye kisanduku, au huchagua |
| Herufi | Husogea kwenye kitu kinachofuata ambacho jina lake linaanza na ulichoandika |
