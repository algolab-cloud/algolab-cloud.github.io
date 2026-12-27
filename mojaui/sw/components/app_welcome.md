# App Welcome

Ukurasa wa kwanza wa akaunti mpya: hatua chache, mtu amefika wapi, na mahali pa kupata msaada.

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

## Usakinishaji

```bash
mix moja_ui.add app_welcome
```

## Mifano

### Hatua zote zimekamilika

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

### Wakati hatua zinapakia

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

## Kuhusu

Sehemu tayari. Mfumo wako unasema ni hatua zipi zimekamilika. Ya kwanza isiyokamilika ndiyo ya kufanya sasa: inaonekana zaidi, na sababu yake na kitufe chake.

Hatua ni `%{id: …, title: …, action: "Ongeza bidhaa"}` yenye `navigate`, `patch` au `href`, na kwa hiari `description`, `icon`, `done` na `note`, kama "dakika 2". Bila kiungo, `on_step` hutuma `id` yake.

Hatua zote zikikamilika sehemu inasema hivyo na kuonyesha `:ready`.

## Marejeo ya API

### `<.app_welcome>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `title` (Inahitajika) | `string` | `—` | kichwa cha ukurasa. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `steps` (Inahitajika) | `list` | `—` | hatua, kwa mpangilio. |
| `on_step` | `any` | `nil` | hutuma `id` ya hatua isiyo na kiungo. |
| `on_skip` | `any` | `nil` | inaonyesha "Nitafanya baadaye" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `ready_title` | `string` | `nil` | chaguo-msingi ni "Kila kitu kiko tayari". |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa hatua. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `help` |  | chini ya hatua: mahali pa kupata msaada. |
| `ready` |  | cha kufanya baada ya hatua zote kukamilika. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` inapita vitufe vya hatua na viungo.
