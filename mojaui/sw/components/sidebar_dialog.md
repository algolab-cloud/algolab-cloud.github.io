# Sidebar Dialog

Dirisha la mipangilio lenye menyu ya pembeni ya sehemu ndani yake.

```elixir
defmodule MyAppWeb.SidebarDialogBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Switch

  @impl true
  def update(assigns, socket) do
    # `?open=1` opens it at once, for the gallery's preview.
    opened? = get_in(assigns, [:query, "open"]) == "1"

    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:open, fn -> opened? end)
     |> assign_new(:section, fn -> "alerts" end)}
  end

  @impl true
  def handle_event("open", %{"open" => open}, socket), do: {:noreply, assign(socket, open: open)}
  def handle_event("section", %{"id" => id}, socket), do: {:noreply, assign(socket, section: id)}
  def handle_event("save", _params, socket), do: {:noreply, assign(socket, open: false)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.sidebar_dialog
        id={"#{@id}-settings"}
        title="Settings"
        description="Change how the app looks and what it tells you."
        sections={sections()}
        section={@section}
        on_section="section"
        open={@open}
        on_open_change="open"
        target={@myself}
      >
        <:trigger>Open the settings</:trigger>
        <.fields section={@section} />
        <:footer>
          <.button size="sm" phx-click="save" phx-target={@myself}>
            Save
          </.button>
        </:footer>
      </.sidebar_dialog>
    </div>
    """
  end

  attr :section, :string, required: true

  defp fields(%{section: "alerts"} = assigns) do
    ~H"""
    <div class="divide-y">
      <.row
        :for={
          {name, text, note, on} <- [
            {"orders", "New orders",
             "As soon as one comes in.", true},
            {"stock", "Low stock",
             "When a product is nearly finished.", true},
            {"day", "Daily summary",
             "One email every evening.", false},
            {"news", "News about the app",
             "A few times a year.", false}
          ]
        }
        name={name}
        text={text}
        note={note}
      >
        <.switch id={"alerts-" <> name} name={name} checked={on} />
      </.row>
    </div>
    """
  end

  defp fields(%{section: "look"} = assigns) do
    ~H"""
    <div class="divide-y">
      <.row
        name="theme"
        text="Theme"
        note="Dark is easier on the eyes at night."
      >
        <.native_select
          id="look-theme"
          name="theme"
          value="auto"
          options={[
            {"As the computer", "auto"},
            {"Light", "light"},
            {"Dark", "dark"}
          ]}
        />
      </.row>
      <.row
        name="dense"
        text="Smaller rows"
        note="More of a list fits on the screen."
      >
        <.switch id="look-dense" name="dense" checked={false} />
      </.row>
    </div>
    """
  end

  defp fields(assigns) do
    ~H"""
    <p class="text-sm text-muted-foreground">
      The fields of this section go here.
    </p>
    """
  end

  attr :name, :string, required: true
  attr :text, :string, required: true
  attr :note, :string, required: true
  slot :inner_block, required: true

  defp row(assigns) do
    ~H"""
    <div class="flex items-center justify-between gap-6 py-4 text-sm first:pt-0">
      <div class="grid gap-0.5">
        <label for={field_id(@name)} class="font-medium">{@text}</label>
        <span class="text-muted-foreground">{@note}</span>
      </div>
      {render_slot(@inner_block)}
    </div>
    """
  end

  defp field_id(name) when name in ~w(theme dense), do: "look-" <> name
  defp field_id(name), do: "alerts-" <> name

  defp sections do
    [
      %{id: "alerts", label: "Notifications", icon: "bell"},
      %{id: "look", label: "Appearance", icon: "palette"},
      %{id: "region", label: "Language and region", icon: "globe"},
      %{id: "privacy", label: "Privacy", icon: "lock"},
      %{id: "audio", label: "Sound", icon: "play"},
      %{id: "advanced", label: "Advanced", icon: "settings"}
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_dialog
```

## Mifano

### Wakati sehemu inapakia

```elixir
defmodule MyAppWeb.SidebarDialogLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDialog

  @impl true
  def update(assigns, socket) do
    # `?open=1` opens it at once, for the gallery's preview.
    opened? = get_in(assigns, [:query, "open"]) == "1"

    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:open, fn -> opened? end)
     |> assign_new(:section, fn -> "alerts" end)}
  end

  @impl true
  def handle_event("open", %{"open" => open}, socket), do: {:noreply, assign(socket, open: open)}
  def handle_event("section", %{"id" => id}, socket), do: {:noreply, assign(socket, section: id)}
  def handle_event("save", _params, socket), do: {:noreply, assign(socket, open: false)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.sidebar_dialog
        id={"#{@id}-settings"}
        title="Settings"
        description="Change how the app looks and what it tells you."
        sections={sections()}
        section={@section}
        on_section="section"
        open={@open}
        on_open_change="open"
        target={@myself}
        loading
      >
        <:trigger>Open the settings</:trigger>
      </.sidebar_dialog>
    </div>
    """
  end

  defp sections do
    [
      %{id: "alerts", label: "Notifications", icon: "bell"},
      %{id: "look", label: "Appearance", icon: "palette"},
      %{id: "region", label: "Language and region", icon: "globe"},
      %{id: "privacy", label: "Privacy", icon: "lock"},
      %{id: "audio", label: "Sound", icon: "play"},
      %{id: "advanced", label: "Advanced", icon: "settings"}
    ]
  end
end
```

## Kuhusu

Sehemu tayari juu ya `dialog` na sehemu za `sidebar`. Sehemu za mipangilio ziko pembeni; kwenye simu ni mstari mmoja unaosogea, juu ya sehemu yenyewe.

Sehemu ni `%{id: "sound", label: "Sauti", icon: "bell"}`. `on_section` hutuma `id`; mfumo wako unabadilisha `section` na yaliyomo. Dirisha linabaki na ukubwa uleule, kwa hiyo haliruki kati ya sehemu.

## Marejeo ya API

### `<.sidebar_dialog>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya dirisha. Vitambulisho vya sehemu zake vinatokana nayo. |
| `title` (Inahitajika) | `string` | `—` | jina la dirisha, juu ya sehemu. |
| `description` | `string` | `nil` | husomwa na kisomaji cha skrini baada ya kichwa. |
| `sections` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}`. |
| `section` (Inahitajika) | `any` | `—` | `id` ya sehemu inayoonyeshwa. |
| `on_section` | `any` | `nil` | hutuma `id` sehemu inapobonyezwa. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `open` | `boolean` | `false` | kama kwenye `dialog`. |
| `on_open_change` | `any` | `nil` | kama kwenye `dialog`. |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa sehemu. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `trigger` | `variant` | maneno ya kitufe kinacholifungua. |
| `inner_block` (Inahitajika) |  | yaliyomo ya sehemu. |
| `footer` |  | vitufe vinavyobaki chini wakati yaliyomo yanasogea. |

## Kibodi

Mtindo: Dialog (Modal)

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Inapita sehemu, yaliyomo na kitufe cha kufunga, na inabaki ndani |
| `Enter`, `Space` | Kwenye sehemu, inaionyesha |
| `Escape` | Inafunga dirisha na kurudisha umakini kwenye kitufe kilicholifungua |
