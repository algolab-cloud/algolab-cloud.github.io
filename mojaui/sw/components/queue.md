# Queue

Ambayo msaidizi bado hajafanya na aliyomaliza, kama orodha mbili zinazokunjika.

```elixir
defmodule MyAppWeb.QueueDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, done: 2)}

  @impl true
  def handle_event("finish", _params, socket),
    do: {:noreply, update(socket, :done, &min(&1 + 1, length(items())))}

  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, done: 2)}

  defp items do
    [
      {"Read the new price list", nil},
      {"Find the prices that changed", nil},
      {"Correct the shelf labels",
       "19 labels, all in the first two rows."},
      {"Tell the shop floor", nil},
      {"Check the tills",
       "Sell one item of each new price as a test."}
    ]
  end

  attr :id, :string, required: true
  attr :items, :list, required: true
  attr :status, :string, required: true

  defp entries(assigns) do
    ~H"""
    <.trace>
      <%= for {{title, note}, i} <- @items do %>
        <.trace_step :if={note} id={"#{@id}-#{i}"} title={title} status={@status}>{note}</.trace_step>
        <.trace_step :if={!note} title={title} status={@status} />
      <% end %>
    </.trace>
    """
  end

  @impl true
  def render(assigns) do
    {done, todo} = items() |> Enum.with_index() |> Enum.split(assigns.done)
    assigns = assign(assigns, finished: done, todo: todo)

    ~H"""
    <div id={@id} class="flex min-h-64 w-full max-w-md flex-col gap-4">
      <.trace label="The assistant's list">
        <.trace_step
          :if={@todo != []}
          id={"#{@id}-todo"}
          icon="scroll-text"
          status="pending"
          title="To do"
          duration={to_string(length(@todo))}
          open
        >
          <.entries id={"#{@id}-item"} items={@todo} status="pending" />
        </.trace_step>
        <.trace_step
          id={"#{@id}-done"}
          icon="list-checks"
          title="Done"
          duration={to_string(length(@finished))}
        >
          <.entries id={"#{@id}-item"} items={@finished} status="done" />
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click={if @todo == [], do: "reset", else: "finish"}
        phx-target={@myself}
      >
        {if @todo == [],
          do: "Start over",
          else: "Finish the next one"}
      </.button>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add trace button
```

## Matumizi

```heex
<.trace label="Orodha ya msaidizi">
  <.trace_step id="todo" status="pending" title="Za kufanya" duration="2" open>
    <.trace>
      <.trace_step :for={item <- @todo} title={item} status="pending" />
    </.trace>
  </.trace_step>
  <.trace_step id="done" title="Zilizokamilika" duration="1">
    <.trace>
      <.trace_step :for={item <- @done} title={item} />
    </.trace>
  </.trace_step>
</.trace>
```

Zipe orodha `id`. Hapo hubaki wazi au zimefungwa kitu kinapohama kutoka moja kwenda nyingine.

## Muundo

```text
trace
└── trace_step (moja kwa kila orodha)
    └── trace
        └── trace_step (moja kwa kila kitu)
```

## Ufikikaji

Idadi ya vitu ni maandishi kando ya kichwa, kwa hiyo husomwa pamoja nacho.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `button`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
