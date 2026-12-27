# Date Input

Tarehe inayoandikwa sehemu kwa sehemu, siku kwanza, yenye kalenda pembeni ukitaka.

```elixir
defmodule MyAppWeb.DateInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label id={"#{@id}-birth-label"} for={"#{@id}-birth"}>
          Date of birth
        </.label>
        <.date_input id={"#{@id}-birth"} name="birth" value="1994-03-08" />
      </div>
      <div class="grid gap-2">
        <.label id={"#{@id}-issued-label"} for={"#{@id}-issued"}>
          Date of issue
        </.label>
        <.date_input id={"#{@id}-issued"} name="issued" />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add date_input
```

## Matumizi

```heex
<.date_input id="born" name="born" label="Tarehe ya kuzaliwa" />
```

Thamani inayotumwa ni tarehe ya ISO.

## Ufikikaji

Kila sehemu ya tarehe inaandikwa peke yake na kutangazwa kwa jina.

## Date input au date picker

Andika kwa `date_input` tarehe ikijulikana. Chagua kwa `date_picker` siku ya wiki ikiwa muhimu.

## Mifano

### Pamoja na kalenda

Sehemu ya kuandika yenye kalenda kando yake.

```elixir
defmodule MyAppWeb.DateInputCalendar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-travel-label"} for={"#{@id}-travel"}>
        Travel date
      </.label>
      <.date_input id={"#{@id}-travel"} name="travel" value="2026-12-22" calendar />
    </div>
    """
  end
end
```

### Ndani ya kipindi

Tarehe za ndani ya kipindi tu zinakubaliwa.

```elixir
defmodule MyAppWeb.DateInputBounds do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-delivery-label"} for={"#{@id}-delivery"}>
        Delivery date
      </.label>
      <.date_input
        id={"#{@id}-delivery"}
        name="delivery"
        min="2027-01-04"
        max="2027-03-31"
        calendar
      />
      <p class="text-sm text-muted-foreground">
        From 4 January to 31 March 2027.
      </p>
    </div>
    """
  end
end
```

### Ndani ya fomu

Inatumwa na fomu na kukaguliwa.

```elixir
defmodule MyAppWeb.DateInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Field

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"on" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["on"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"on" => ""}), do: [on: {"can't be blank", []}]
  defp errors(_params), do: []

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:on]}
          label="Appointment date"
          description="The day you would like to come."
        >
          <.date_input {c} calendar />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweka tarehe.

```elixir
defmodule MyAppWeb.DateInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"date" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-date-label"} for={"#{@id}-date"}>
          Due date
        </.label>
        <.date_input id={"#{@id}-date"} name="date" value={@value} calendar />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="2027-02-15"
          phx-target={@myself}
        >
          Set a date
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Lebo inaanzia kulia.

```elixir
defmodule MyAppWeb.DateInputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="grid w-full max-w-xs gap-2 p-6">
      <.label for="date-input-rtl">Delivery date</.label>
      <.date_input
        id="date-input-rtl"
        name="date"
        value="2027-03-10"
        label="Delivery date"
      />
    </div>
    """
  end
end
```

## Kuhusu

Sehemu ni zile za `time_input` (hook yetu), na `calendar` huongeza kitufe kinachofungua `calendar` ndani ya `popover`.

```heex
<.field :let={c} field={@form[:born_on]} label="Tarehe ya kuzaliwa">
  <.date_input {c} calendar />
</.field>
```

Mpangilio wa sehemu unafuata lugha ya ukurasa. `order="mdy"` au `"ymd"` huchagua mpangilio kwa uga mmoja.

Seva hupokea tarehe ya ISO (`"2026-12-22"`) kupitia `<input hidden>`. Tarehe isiyokamilika, isiyokuwepo, au iliyo nje ya `min` na `max` hutumwa kama `""`; kijenzi hueleza tatizo chini ya kisanduku na fomu haitumwi nayo. Unaweza pia kubandika tarehe.

Kisanduku ni kundi linalopewa jina na `"<id>-label"`. Sehemu ya kwanza ina `id` unayotoa.

## Marejeo ya API

### `<.date_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kwanza. Inahitajika kama hakuna `field`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | uga wa fomu, unatoa id, jina, thamani na makosa. |
| `name` | `string` | `nil` | jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | tarehe, `"2026-12-22"` au `Date`; `nil` kama hakuna. |
| `min` | `any` | `nil` | tarehe ya mapema kabisa. |
| `max` | `any` | `nil` | tarehe ya mwisho kabisa. |
| `order` | `nil \| "dmy" \| "mdy" \| "ymd"` | `nil` | mpangilio wa sehemu. Chaguo-msingi ni wa lugha ya ukurasa, siku kwanza. |
| `calendar` | `boolean` | `false` | huongeza kitufe cha kufungua kalenda. |
| `caption` | `"label" \| "dropdown"` | `"dropdown"` | kichwa cha kalenda, kama kwenye `calendar`. |
| `size` | `"default" \| "sm"` | `"default"` | `default` au `sm`. |
| `disabled` | `boolean` | `false` | huzima sehemu na kitufe. |
| `required` | `boolean` | `false` | sehemu lazima zijazwe. |
| `label` | `string` | `nil` | jina la kundi pale ambapo hakuna lebo inayoonekana. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku. |
| `rest` | `global` | `—` | sifa nyingine za kipengele cha nje. |

## Kibodi

Mtindo: Spin Button

| Kitufe | Kitendo |
| --- | --- |
| `ArrowUp`, `ArrowDown` | Huongeza au hupunguza sehemu kwa moja, ikizunguka mwishoni |
| `ArrowLeft`, `ArrowRight` | Huhamia sehemu iliyotangulia au inayofuata |
| `Home`, `End` | Huweka thamani ya chini au ya juu ya sehemu |
| `0` to `9` | Huandika sehemu, kisha huendelea ikikamilika |
| `/` | Huhamia sehemu inayofuata |
| `Backspace` | Hufuta tarakimu ya mwisho; kwenye sehemu tupu, hurudi nyuma |
| `Delete` | Hufuta sehemu |
| `Enter`, `Space` | Kwenye kitufe cha kalenda: hufungua kalenda; kwenye siku: huichagua |
| `Escape` | Hufunga kalenda na kurudi kwenye kitufe chake |
