# Model Selector

Menyu za kuchagua modeli inayojibu na kiasi cha kufikiri kwake.

```elixir
defmodule MyAppWeb.ModelSelectorDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, model: "balanced", effort: "medium", sent: nil)}

  @impl true
  def handle_event("model", %{"value" => model}, socket),
    do: {:noreply, assign(socket, model: model)}

  def handle_event("effort", %{"value" => effort}, socket),
    do: {:noreply, assign(socket, effort: effort)}

  def handle_event("ask", _params, socket) do
    %{model: model, effort: effort} = socket.assigns

    sent =
      gettext("Sent to %{model}, effort: %{effort}.",
        model: name(models(), model),
        effort: name(efforts(), effort)
      )

    {:noreply, assign(socket, sent: sent)}
  end

  defp models do
    [
      {"quick", "Quick", "Short questions"},
      {"balanced", "Balanced", "Most work"},
      {"deep", "Deep", "Long and hard problems"}
    ]
  end

  defp efforts do
    [
      {"low", "Low", nil},
      {"medium", "Medium", nil},
      {"high", "High", nil}
    ]
  end

  defp name(choices, value) do
    {_, name, _} = List.keyfind(choices, value, 0)
    name
  end

  attr :id, :string, required: true
  attr :label, :string, required: true
  attr :event, :string, required: true
  attr :value, :string, required: true
  attr :choices, :list, required: true
  attr :target, :any, required: true

  defp choice(assigns) do
    ~H"""
    <.dropdown_menu id={@id}>
      <.dropdown_menu_trigger>
        <.input_group_button size="sm">
          <span class="sr-only">{@label}:</span>
          {name(@choices, @value)}
          <.icon name="chevron-down" />
        </.input_group_button>
      </.dropdown_menu_trigger>
      <.dropdown_menu_content align="end" class="w-52">
        <.dropdown_menu_label>{@label}</.dropdown_menu_label>
        <.dropdown_menu_radio_group name={@event} value={@value} on_change={@event} target={@target}>
          <.dropdown_menu_radio_item :for={{value, name, note} <- @choices} value={value}>
            <span class="grid">
              {name}
              <span :if={note} class="text-xs text-muted-foreground">{note}</span>
            </span>
          </.dropdown_menu_radio_item>
        </.dropdown_menu_radio_group>
      </.dropdown_menu_content>
    </.dropdown_menu>
    """
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself}>
        <:tools>
          <div class="flex">
            <.choice
              id={"#{@id}-model"}
              label="Model"
              event="model"
              value={@model}
              choices={models()}
              target={@myself}
            />
            <.choice
              id={"#{@id}-effort"}
              label="Effort"
              event="effort"
              value={@effort}
              choices={efforts()}
              target={@myself}
            />
          </div>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm text-muted-foreground">{@sent}</p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add dropdown_menu dropdown_menu_extras prompt_input
```

## Matumizi

```heex
<.dropdown_menu id="model">
  <.dropdown_menu_trigger>
    <.button variant="ghost" size="sm">Ya wastani</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_radio_group name="model" value={@model} on_change="model">
      <.dropdown_menu_radio_item value="quick">Ya haraka</.dropdown_menu_radio_item>
      <.dropdown_menu_radio_item value="balanced">Ya wastani</.dropdown_menu_radio_item>
    </.dropdown_menu_radio_group>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Sema kwa maneno machache kila modeli inafaa nini. Kagua kwenye seva kwamba mtu anaruhusiwa kutumia aliyoichagua.

## Muundo

```text
prompt_input
└── dropdown_menu (ndani ya slot tools)
    ├── dropdown_menu_trigger
    └── dropdown_menu_content
        └── dropdown_menu_radio_group
            └── dropdown_menu_radio_item
```

## Ufikikaji

Kitufe huonyesha kilichochaguliwa; jina lake liseme pia ni chaguo la nini, kama "Modeli: Ya wastani".

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `dropdown_menu`, `dropdown_menu_extras` na `prompt_input`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
