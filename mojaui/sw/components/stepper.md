# Stepper

Hatua zenye namba za kazi ndefu, kwa upana au kwa kushuka, zikionyesha kilichokamilika, mtu alipo na kinachohitaji marekebisho.

```elixir
defmodule MyAppWeb.StepperBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Stepper

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, step: 2)}

  @impl true
  def handle_event("move", %{"by" => by}, socket) do
    {:noreply,
     assign(socket, step: (socket.assigns.step + String.to_integer(by)) |> max(1) |> min(6))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-6">
      <.stepper id="stepper-basic" value={@step} label="New clinic visit">
        <:step label="Patient" />
        <:step label="Symptoms" />
        <:step label="Tests" />
        <:step label="Medicine" />
        <:step label="Payment" />
      </.stepper>
      <div class="flex gap-2">
        <.button variant="outline" phx-click="move" phx-value-by="-1" phx-target={@myself}>
          Back
        </.button>
        <.button phx-click="move" phx-value-by="1" phx-target={@myself}>
          Continue
        </.button>
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add stepper
```

## Matumizi

`value` inasema mtu yuko hatua gani. Seva inaimiliki.

```heex
<.stepper label="Oda mpya" value="address">
  <:step value="items" label="Bidhaa" />
  <:step value="address" label="Anwani" />
  <:step value="pay" label="Malipo" />
</.stepper>
```

## Muundo

```text
stepper
└── step (value, label, description, optional, error, done, navigate, patch, href)
```

## Stepper, progress au tabs

Stepper inaonyesha mpangilio wa kazi. `progress/1` inaonyesha kiasi. `tabs/1` haina mpangilio.

## Mifano

### Kwa kushuka chini

Hatua kwenda chini, kila moja na mstari wa maelezo.

```elixir
defmodule MyAppWeb.StepperVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.stepper
        id="stepper-vertical"
        orientation="vertical"
        value={3}
        label="Delivery"
      >
        <:step
          label="Order received"
          description="Monday, 09:12"
        />
        <:step
          label="Packed"
          description="Monday, 11:40"
        />
        <:step
          label="On the way"
          description="The rider has left the shop."
        />
        <:step label="Delivered" />
      </.stepper>
    </div>
    """
  end
end
```

### Hatua ambazo ni viungo

Hatua zilizokamilika zinaweza kufunguliwa tena.

```elixir
defmodule MyAppWeb.StepperLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns) |> assign_new(:step, fn -> "details" end)

    case assigns do
      %{params: %{"step" => step}} -> {:ok, assign(socket, :step, step)}
      _ -> {:ok, socket}
    end
  end

  defp step_name("time"), do: "Time"
  defp step_name("confirm"), do: "Confirm"
  defp step_name(_), do: "Details"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4">
      <.stepper id="stepper-links" value={@step} label="Booking">
        <:step value="details" label="Details" patch="?step=details" />
        <:step value="time" label="Time" patch="?step=time" />
        <:step value="confirm" label="Confirm" patch="?step=confirm" />
      </.stepper>
      <p id="stepper-links-step" class="text-sm text-muted-foreground">
        {gettext("Open step: %{step}", step: step_name(@step))}
      </p>
    </div>
    """
  end
end
```

### Hitilafu na hatua zisizo za lazima

Hatua inayohitaji kuangaliwa, na nyingine inayoweza kurukwa.

```elixir
defmodule MyAppWeb.StepperStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-3xl">
      <.stepper id="stepper-states" value={3} label="Loan request">
        <:step label="Applicant" href="#applicant" />
        <:step
          label="Documents"
          description="A file is missing"
          error
          href="#documents"
        />
        <:step label="Guarantor" optional />
        <:step label="Review" />
      </.stepper>
    </div>
    """
  end
end
```

## Kuhusu

Alama tu, hakuna JavaScript. `:step` moja kwa kila hatua, kwa mpangilio:

```heex
<.stepper value={@step} label="Usanidi">
  <:step label="Akaunti" patch="?step=1" />
  <:step label="Anwani" patch="?step=2" />
  <:step label="Maelezo" optional patch="?step=3" />
</.stepper>
```

`value` ni hatua ya sasa: namba yake, ukianzia 1, au `value` yake. Hatua zilizo kabla yake zimekamilika na zilizo baada yake bado. `value` iliyopita hatua ya mwisho ina maana zote zimekamilika. Hatua inaweza pia kusema `done` yenyewe, mpangilio ukiwa huru, na `error` inapohitaji marekebisho.

Hatua yenye `navigate`, `patch` au `href` ni kiungo; bila hizo ni maandishi tu. Stepper ya mlalo kwenye skrini nyembamba (chini ya 640 px) huwa "2 kati ya 5" pamoja na jina la hatua ya sasa na mstari mwembamba; ya wima hubaki ilivyo.

## Marejeo ya API

### `<.stepper>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | `id` ya kipengele, si lazima. |
| `label` | `string` | `nil` | jina la orodha ya hatua. Bila hiyo ni neno "Hatua". |
| `value` | `any` | `1` | hatua ya sasa: namba yake ukianzia 1, au `value` ya `:step` yake. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` huweka hatua kwa upana, `vertical` kwa kushuka. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `step` (Inahitajika) | `label`, `value`, `description`, `optional`, `error`, `done`, `navigate`, `patch`, `href` | hatua moja, yenye `label`, `value`, `description`, `optional`, `error`, `done`, `navigate`, `patch` na `href`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` husogea kati ya hatua ambazo ni viungo na `Enter` hufuata kiungo.
