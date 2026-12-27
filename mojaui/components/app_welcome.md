# App Welcome

The first page of a new account: a few steps, how far the person is, and where to find help.

```elixir
defmodule MyAppWeb.AppWelcomeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, done: ~w(shop))}

  @impl true
  # An example only: a host opens the step's page, and knows when it is done.
  def handle_event("step", %{"id" => id}, socket),
    do: {:noreply, update(socket, :done, &[id | &1])}

  def handle_event("skip", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={steps(@done)}
        on_step="step"
        on_skip="skip"
        target={@myself}
      >
        <:ready>
          <.button size="sm">Open the shop</.button>
        </:ready>
        <:help>
          <div class="grid gap-2 sm:grid-cols-2">
            <.item variant="outline" size="sm" href="#guide">
              <.item_media variant="icon"><.icon name="scroll-text" /></.item_media>
              <.item_content>
                <.item_title>Read the guide</.item_title>
                <.item_description>
                  Every step, with pictures.
                </.item_description>
              </.item_content>
            </.item>
            <.item variant="outline" size="sm" href="#ask">
              <.item_media variant="icon"><.icon name="life-buoy" /></.item_media>
              <.item_content>
                <.item_title>Ask us</.item_title>
                <.item_description>A person answers.</.item_description>
              </.item_content>
            </.item>
          </div>
        </:help>
      </.app_welcome>
    </div>
    """
  end

  defp steps(done) do
    [
      %{
        id: "shop",
        title: "Name your shop",
        description: "It stands on every receipt.",
        action: "Give a name",
        icon: "building-2",
        note: "1 minute",
        done: "shop" in done
      },
      %{
        id: "product",
        title: "Add what you sell",
        description: "A name and a price are enough to begin.",
        action: "Add a product",
        icon: "package",
        note: "2 minutes",
        done: "product" in done
      },
      %{
        id: "people",
        title: "Invite the people you work with",
        description: "Each one gets a sign-in of their own.",
        action: "Invite",
        icon: "users",
        note: "1 minute",
        done: "people" in done
      },
      %{
        id: "order",
        title: "Make a first order",
        description: "Try it with a small one. You can delete it after.",
        action: "New order",
        icon: "shopping-cart",
        note: "1 minute",
        done: "order" in done
      }
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add app_welcome
```

## Examples

### Every step done

```elixir
defmodule MyAppWeb.AppWelcomeReady do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, done: ~w(shop product people order))}

  @impl true
  # An example only: a host opens the step's page, and knows when it is done.
  def handle_event("step", %{"id" => id}, socket),
    do: {:noreply, update(socket, :done, &[id | &1])}

  def handle_event("skip", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={steps(@done)}
        on_step="step"
        on_skip="skip"
        target={@myself}
      >
        <:ready>
          <.button size="sm">Open the shop</.button>
        </:ready>
        <:help>
          <div class="grid gap-2 sm:grid-cols-2">
            <.item variant="outline" size="sm" href="#guide">
              <.item_media variant="icon"><.icon name="scroll-text" /></.item_media>
              <.item_content>
                <.item_title>Read the guide</.item_title>
                <.item_description>
                  Every step, with pictures.
                </.item_description>
              </.item_content>
            </.item>
            <.item variant="outline" size="sm" href="#ask">
              <.item_media variant="icon"><.icon name="life-buoy" /></.item_media>
              <.item_content>
                <.item_title>Ask us</.item_title>
                <.item_description>A person answers.</.item_description>
              </.item_content>
            </.item>
          </div>
        </:help>
      </.app_welcome>
    </div>
    """
  end

  defp steps(done) do
    [
      %{
        id: "shop",
        title: "Name your shop",
        description: "It stands on every receipt.",
        action: "Give a name",
        icon: "building-2",
        note: "1 minute",
        done: "shop" in done
      },
      %{
        id: "product",
        title: "Add what you sell",
        description: "A name and a price are enough to begin.",
        action: "Add a product",
        icon: "package",
        note: "2 minutes",
        done: "product" in done
      },
      %{
        id: "people",
        title: "Invite the people you work with",
        description: "Each one gets a sign-in of their own.",
        action: "Invite",
        icon: "users",
        note: "1 minute",
        done: "people" in done
      },
      %{
        id: "order",
        title: "Make a first order",
        description: "Try it with a small one. You can delete it after.",
        action: "New order",
        icon: "shopping-cart",
        note: "1 minute",
        done: "order" in done
      }
    ]
  end
end
```

### While the steps load

```elixir
defmodule MyAppWeb.AppWelcomeLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={[]}
        loading
      >
      </.app_welcome>
    </div>
    """
  end
end
```

## About

A block. The host says which steps are done. The first one that is not
is the step to take now: it stands out, with what it is for and its button.

    <.app_welcome id="welcome" title="Welcome, Asha" steps={@steps} on_skip="skip">
      <:help>…links…</:help>
      <:ready><.button navigate="/">Open the app</.button></:ready>
    </.app_welcome>

A step is `%{id: …, title: …, action: "Add a product"}` with `navigate`, `patch`
or `href`, and optionally `description`, `icon`, `done` and `note`, such as
"2 minutes". Without a link, `on_step` sends its `id`.

When every step is done the block says so and shows `:ready`.

## API Reference

### `<.app_welcome>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `title` (Required) | `string` | `—` | The page's heading. |
| `description` | `string` | `nil` | A line under the title. |
| `steps` (Required) | `list` | `—` | The steps, in order. |
| `on_step` | `any` | `nil` | Sends the `id` of a step that has no link. |
| `on_skip` | `any` | `nil` | Shows "Do this later" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `ready_title` | `string` | `nil` | Defaults to "Everything is ready". |
| `loading` | `boolean` | `false` | Placeholders in place of the steps. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `help` |  | Under the steps: where to find help. |
| `ready` |  | What to do next, once every step is done. |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves through the steps' buttons and the links.
