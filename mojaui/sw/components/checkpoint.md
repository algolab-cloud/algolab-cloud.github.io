# Checkpoint

Mahali kwenye mazungumzo ambapo mtu anaweza kurudi.

```elixir
defmodule MyAppWeb.CheckpointDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Message

  @impl true
  def mount(socket), do: {:ok, assign(socket, restored: false)}

  @impl true
  def handle_event("restore", _params, socket), do: {:noreply, assign(socket, restored: true)}
  def handle_event("undo", _params, socket), do: {:noreply, assign(socket, restored: false)}

  attr :from, :string, required: true
  slot :inner_block, required: true

  defp turn(assigns) do
    ~H"""
    <.message align={if @from == "user", do: "end", else: "start"}>
      <.message_content>
        <.bubble variant={if @from == "user", do: "muted", else: "ghost"}>
          <.bubble_content>{render_slot(@inner_block)}</.bubble_content>
        </.bubble>
      </.message_content>
    </.message>
    """
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-72 w-full max-w-md flex-col gap-5">
      <.turn from="user">Put the price list in order of price.</.turn>
      <.turn from="assistant">Done: 32 items, the cheapest first.</.turn>
      <.marker variant="separator">
        <.marker_content class="flex items-center gap-2">
          Price list in order
          <.button
            id={"#{@id}-restore"}
            variant="outline"
            size="xs"
            phx-click={if @restored, do: "undo", else: "restore"}
            phx-target={@myself}
          >
            {if @restored, do: "Undo", else: "Restore"}
          </.button>
        </.marker_content>
      </.marker>
      <.turn :if={!@restored} from="user">
        Now raise every price by 5%.
      </.turn>
      <.turn :if={!@restored} from="assistant">
        All 32 prices are 5% higher, rounded to whole shillings.
      </.turn>
      <p role="status" class="text-sm text-muted-foreground">
        {if @restored,
          do: "Back at this point: the prices are as they were."}
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add marker button
```

## Matumizi

```heex
<.marker variant="separator">
  <.marker_content class="flex items-center gap-2">
    Orodha ya bei imepangwa
    <.button variant="outline" size="xs" phx-click="restore" phx-value-id="42">Rejesha</.button>
  </.marker_content>
</.marker>
```

Upe mahali hapo jina la kilichofikiwa, si namba wala muda.

Tunza kilichoondolewa hadi ujumbe unaofuata utumwe, ili bonyezo la makosa liweze kutenduliwa.

## Muundo

```text
marker
└── marker_content
    └── button
```

## Ufikikaji

Si kila mtu huona ujumbe ukitoweka. Sema katika `role="status"` kwamba mazungumzo yamerudi nyuma.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `marker` na `button`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
