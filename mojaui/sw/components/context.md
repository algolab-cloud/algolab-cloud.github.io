# Context

Huonyesha kiasi kilichotumika cha kile ambacho msaidizi anaweza kukumbuka.

```elixir
defmodule MyAppWeb.ContextDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Progress

  @limit 200_000

  @impl true
  def render(assigns) do
    parts = [
      {"Messages", 31_400},
      {"Files", 12_250},
      {"Instructions", 4_350}
    ]

    used = parts |> Enum.map(&elem(&1, 1)) |> Enum.sum()

    assigns =
      assign(assigns,
        parts: parts,
        used: used,
        limit: @limit,
        percent: round(used * 100 / @limit)
      )

    ~H"""
    <div id={@id}>
      <.popover id={"#{@id}-context"}>
        <.popover_trigger for={"#{@id}-context"} size="sm">
          {gettext("%{percent}% of the context", percent: @percent)}
        </.popover_trigger>
        <.popover_content for={"#{@id}-context"} class="grid w-64 gap-3">
          <.popover_header>
            <.popover_title for={"#{@id}-context"}>Context</.popover_title>
            <.popover_description for={"#{@id}-context"}>
              {gettext("%{used} of %{limit} tokens",
                used: number(@used),
                limit: number(@limit)
              )}
            </.popover_description>
          </.popover_header>
          <.progress value={@percent} label="Context used" />
          <dl class="grid gap-1.5 text-sm">
            <div :for={{name, tokens} <- @parts} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{name}</dt>
              <dd class="tabular-nums">{number(tokens)}</dd>
            </div>
          </dl>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp number(n), do: n |> to_string() |> String.replace(~r/(?<=\d)(?=(\d{3})+$)/, ",")
end
```

## Usakinishaji

```bash
mix moja_ui.add popover progress
```

## Matumizi

```heex
<.popover id="context">
  <.popover_trigger for="context" size="sm">24% ya muktadha</.popover_trigger>
  <.popover_content for="context" class="grid w-64 gap-3">
    <.popover_title for="context">Muktadha</.popover_title>
    <.progress value={24} label="Muktadha uliotumika" />
  </.popover_content>
</.popover>
```

Chukua namba kutoka kwenye jibu la modeli yako, usizikisie. Onyesha gharama ukiwa unaijua tu.

## Muundo

```text
popover
├── popover_trigger
└── popover_content
    ├── popover_header
    └── progress
```

## Ufikikaji

Hufunguka kwa kubonyeza, kwa hiyo hufanya kazi kwa kidole na kwa kibodi. Asilimia imeandikwa kwenye kitufe, si mchoro tu.

## Mifano

### Karibu kujaa

Karibu na kikomo, sema hivyo kwenye ukurasa na utoe msaada, kabla jibu halijakatika.

```elixir
defmodule MyAppWeb.ContextNearlyFull do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def mount(socket), do: {:ok, assign(socket, percent: 94)}

  @impl true
  def handle_event("shorten", _params, socket), do: {:noreply, assign(socket, percent: 21)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3 text-sm">
      <div class="flex items-center justify-between gap-4">
        <p role="status">
          {if @percent > 90,
            do:
              gettext("The conversation is nearly full: %{percent}%", percent: @percent),
            else: gettext("There is room again: %{percent}% is used", percent: @percent)}
        </p>
        <.button
          variant="outline"
          size="sm"
          disabled={@percent <= 90}
          phx-click="shorten"
          phx-target={@myself}
        >
          Shorten it
        </.button>
      </div>
      <.progress value={@percent} label="Context used" />
      <p class="text-muted-foreground">
        The assistant sums up the older messages. You can still read them all.
      </p>
    </div>
    """
  end
end
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `popover` na `progress`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
