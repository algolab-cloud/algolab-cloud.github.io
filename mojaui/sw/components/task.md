# Task

Anachofanyia kazi msaidizi, hatua kwa hatua, pamoja na faili alizogusa.

```elixir
defmodule MyAppWeb.TaskDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @last 3

  @impl true
  def mount(socket), do: {:ok, assign(socket, step: @last)}

  @impl true
  def update(%{step: step}, socket), do: {:ok, go(socket, step)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("replay", _params, %{assigns: %{step: @last}} = socket),
    do: {:noreply, go(socket, 1)}

  def handle_event("replay", _params, socket), do: {:noreply, socket}

  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1500)
    assign(socket, :step, step)
  end

  defp steps(step) do
    [
      {"Looked for the invoice page",
       "Looking for the invoice page", ~w(invoice_live.ex invoice_pdf.ex)},
      {"Put the tax on its own line",
       "Putting the tax on its own line", ~w(invoice_live.ex)}
    ]
    |> Enum.with_index(1)
    |> Enum.take(step)
    |> Enum.map(fn {{done, doing, files}, n} ->
      if n < step,
        do: %{n: n, title: done, status: "done", files: files},
        else: %{n: n, title: doing, status: "running", files: files}
    end)
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :steps, steps(assigns.step))

    ~H"""
    <div id={@id} class="flex min-h-64 w-full max-w-md flex-col gap-4">
      <.trace label="What the assistant did">
        <.trace_step
          :for={step <- @steps}
          id={"#{@id}-step-#{step.n}"}
          title={step.title}
          status={step.status}
          open={step.n == 1}
        >
          <ul class="flex flex-wrap gap-1.5">
            <li :for={file <- step.files}>
              <.badge variant="secondary" class="font-mono font-normal">{file}</.badge>
            </li>
          </ul>
        </.trace_step>
      </.trace>
      <p :if={@step == 3} class="text-sm leading-relaxed">
        The invoice now shows the tax on a line of its own, on the page and in the PDF.
      </p>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click="replay"
        phx-target={@myself}
      >
        Play again
      </.button>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add trace badge
```

## Matumizi

```heex
<.trace label="Alichofanya msaidizi">
  <.trace_step id="find" title="Alitafuta ukurasa wa ankara" open>
    <ul class="flex flex-wrap gap-1.5">
      <li><.badge variant="secondary">invoice_live.ex</.badge></li>
    </ul>
  </.trace_step>
  <.trace_step title="Anabadilisha jumla" status="running" />
</.trace>
```

Ongeza hatua inapoanza, si kabla. Kwa hatua zinazojulikana mapema, angalia [plan](/mojaui/sw/components/plan/).

## Muundo

```text
trace
└── trace_step (moja kwa kila sehemu ya kazi)
    └── badge (moja kwa kila faili)
```

## Ufikikaji

Faili ni orodha. Kama faili inaweza kufunguliwa, ifanye kiungo, si badge.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `badge`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
