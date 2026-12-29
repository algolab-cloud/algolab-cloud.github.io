# Tree

A nested list whose branches open and close, with one choice, several with their parents, or links, and children sent by the server.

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

## Installation

```bash
mix moja_ui.add tree
```

## Usage

```heex
<.tree id="folders" label="Folders" items={[%{value: "docs", label: "Documents", children: [%{value: "a", label: "Plan"}]}]} open={["docs"]} />
```

## Composition

```text
tree
└── items (value, label, children)
```

## Accessibility

One Tab stop for the whole tree. Arrow keys move and open branches.

## Examples

### Several choices in a form

Several items ticked and sent with a form.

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

### Children from the server

Children are loaded from the server when a branch opens.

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

### Pages to go to

A tree of pages to go to.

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

### Disabled, wrong and empty

Disabled, wrong and empty trees.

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

### Lines, low rows and movement

A line down each open branch, lower rows for a side panel, and items that come in.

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

## About

Built on UI SDK's tree (`import "moja_ui/tree"`). It stays live, so the server
can add children to a branch. A colocated hook (`phx-hook=".Tree"`) keeps the
form's inputs and the server's checked and open branches in step.

    <.tree id="folders" label="Folders" items={@folders} value={@folder} on_change="pick" />

### Items

`items` is a list of maps (atom or string keys):

  * `value` (unique in the tree) and `label`;
  * `children`: a list of items, which makes a branch;
  * `lazy: true` in place of `children`: the server sends them on first open;
  * `failed`: set it when loading the children went wrong;
  * `disabled`, `icon` (a Lucide name);
  * `navigate`, `patch` or `href`, with `choice="none"`.

### Choice and value

`choice="single"` picks one item: `value` is its value. `choice="multiple"`
gives every item a checkbox: `value` is the list of checked leaves, a checked
branch checks everything in it, and a branch with only some checked shows a
dash. `choice="none"` is for navigation: `value` marks the current page.

`on_change` receives `%{"id" => id, "value" => value}`. With `name` or
`field`, the value also goes into hidden inputs, so `phx-change` and submit
send it; with several, the name ends in `[]`, and nothing checked sends one
empty string (which `Ecto.Changeset.cast/4` drops).

### Looks

`guides` draws a line down each open branch, which helps the eye in a deep tree.
`size="sm"` makes the rows lower, for a side panel. With `animate` the items of a branch
come in when it opens.

### Open branches and loading

`open` lists the open branches. Leave it out to keep that in the browser; give
it, with `on_open_change` (`%{"id" => id, "open" => values}`), when the server
keeps it.

A `lazy` branch sends `on_load` with `%{"id" => id, "value" => value}` when it
first opens. Answer by putting `children` on that item (`[]` for none). On a
failure set `failed` to `true`, or to a new number each time; the branch shows
it and can be tried again. After ten seconds with no answer it counts as
failed.

## API Reference

### `<.tree>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. Ids of the parts derive from it. |
| `label` | `string` | `nil` | The tree's name for assistive technology. Required unless `aria-labelledby` is given. |
| `items` (Required) | `list` | `—` | The nested items; see "Items". |
| `choice` | `"single" \| "multiple" \| "none"` | `"single"` | `single`, `multiple` (checkboxes) or `none` (navigation). |
| `value` | `any` | `—` | The chosen value, or the list of checked values. |
| `open` | `list` | `nil` | The open branches, when the server keeps them. |
| `name` | `string` | `—` | The name the value is sent under. With `field`, it comes from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field. Gives id, name, value and the invalid state. |
| `disabled` | `boolean` | `false` |  |
| `invalid` | `boolean` | `false` |  |
| `on_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => values}`. |
| `on_load` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "value" => branch}`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `guides` | `boolean` | `false` | Draws a line down each open branch. |
| `size` | `"default" \| "sm"` | `"default"` | `sm`: rows of 28 px, for a side panel. On a phone they keep their height. |
| `animate` | `boolean` | `false` | The items of a branch come in when it opens. |
| `class` | `any` | `nil` | Merged onto the tree element. |
| `rest` | `global` | `—` | Spread on the wrapper. `aria-describedby` goes to the tree. |

## Keyboard

Pattern: Tree View

| Key | Action |
| --- | --- |
| `ArrowDown`, `ArrowUp` | Move to the next or previous item that shows |
| `ArrowRight` | Opens a branch, or moves to its first child (left in right-to-left) |
| `ArrowLeft` | Closes a branch, or moves to its parent (right in right-to-left) |
| `Home`, `End` | Move to the first or last item that shows |
| `*` | Opens every branch beside the item |
| `Enter` | Chooses the item, or follows its link |
| `Space` | Ticks or unticks the item's checkbox, or chooses it |
| A letter | Moves to the next item whose name starts with what is typed |
