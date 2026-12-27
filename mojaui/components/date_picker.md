# Date Picker

A field that opens a calendar in a popup to choose a date, a range of dates or a date and time.

```elixir
defmodule MyAppWeb.DatePickerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-basic"
        name="due"
        value={@value}
        label="Due date"
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      />
      <span id="date-picker-basic-value" class="sr-only">{@value}</span>
      <span id="date-picker-basic-changes" class="sr-only">{@changes}</span>
      <span id="date-picker-basic-tick" class="sr-only">{@tick}</span>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add date_picker
```

## Usage

```heex
<.date_picker id="due" name="due" label="Due date" />
```

Add `:preset` slots for common choices.

## Range

```heex
<.date_picker id="stay" name="stay" mode="range" periods={~w(this_month last_month)} label="Stay" />
```

The form sends `stay[from]` and `stay[to]`. With a changeset, give each end its own field: `field={@form[:starts_on]} end_field={@form[:ends_on]}`. The popup closes once the last day is chosen.

## Date and time

```heex
<.date_picker id="at" name="at" time label="Delivery" />
```

The value is `"2026-10-16T14:30"`, which a `:naive_datetime` field takes as it is.

## Composition

```text
date_picker
└─ :preset
```

## Accessibility

Give it a `label`; the button reads the chosen date.

## Examples

### Range

A first and a last day from two months. The popup closes when the last day is chosen.

```elixir
defmodule MyAppWeb.DatePickerRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: {~D[2026-10-12], ~D[2026-10-16]})}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def handle_event("extend", _params, socket),
    do: {:noreply, assign(socket, :value, {~D[2026-10-12], ~D[2026-11-02]})}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6" data-tick={@tick}>
      <div class="flex flex-wrap items-center gap-2">
        <.date_picker
          id="date-picker-range"
          mode="range"
          name="stay"
          value={@value}
          label="Dates of the stay"
          on_change="changed"
          target={@myself}
          class="w-[280px]"
        />
        <.button
          id="date-picker-range-extend"
          variant="outline"
          phx-click="extend"
          phx-target={@myself}
        >
          Stay until November 2
        </.button>
      </div>
      <span id="date-picker-range-value" class="sr-only">{inspect(@value)}</span>
    </div>
    """
  end
end
```

### Ready-made periods

The periods a report asks for most, counted from today, with one of your own at the end.

```elixir
defmodule MyAppWeb.DatePickerPeriods do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil)}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-periods"
        mode="range"
        name="period"
        value={@value}
        label="Report period"
        periods={~w(today last_7_days last_30_days this_month last_month this_year)}
        today="2026-10-16"
        on_change="changed"
        target={@myself}
        class="w-[280px]"
      >
        <:preset value={{~D[2026-07-01], ~D[2026-09-30]}}>
          Third quarter
        </:preset>
      </.date_picker>
      <span id="date-picker-periods-value" class="sr-only">{inspect(@value)}</span>
    </div>
    """
  end
end
```

### With presets

Shortcuts for the common choices.

```elixir
defmodule MyAppWeb.DatePickerPresets do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil)}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, :value, value)}
  end

  def render(assigns) do
    assigns = assign(assigns, :today, Date.utc_today())

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-presets"
        name="due"
        value={@value}
        label="Due date"
        show_today
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      >
        <:preset value={Date.add(@today, 1)}>Tomorrow</:preset>
        <:preset value={Date.add(@today, 3)}>In 3 days</:preset>
        <:preset value={Date.add(@today, 7)}>In a week</:preset>
      </.date_picker>
      <span id="date-picker-presets-value" class="sr-only">{@value}</span>
    </div>
    """
  end
end
```

### Month and year lists

Month and year lists for dates far back.

```elixir
defmodule MyAppWeb.DatePickerBirthday do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("changed", %{"born_on" => value}, socket),
    do: {:noreply, socket |> assign(:value, value) |> update(:changes, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <form id="birthday-lists-form" phx-change="changed" phx-target={@myself}>
        <.date_picker
          id="birthday"
          name="born_on"
          value={@value}
          min="1925-03-10"
          max="2008-10-16"
          caption="dropdown"
          label="Date of birth"
          class="w-[240px]"
        />
      </form>
      <p id="birthday-changes" class="text-sm text-muted-foreground">{@changes}</p>
    </div>
    """
  end
end
```

### Two pickers that limit each other

The end cannot be before the start.

```elixir
defmodule MyAppWeb.DatePickerLinked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, from: "2026-10-05", to: "2026-10-25")}

  def handle_event("range", %{"start" => from, "end" => to}, socket),
    do: {:noreply, assign(socket, from: date(from), to: date(to))}

  def handle_event("move", _params, socket), do: {:noreply, assign(socket, :from, "2026-10-20")}

  # What a form sends need not be a date.
  defp date(value) do
    case Date.from_iso8601(value) do
      {:ok, _date} -> value
      {:error, _} -> nil
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <form id="linked-form" phx-change="range" phx-target={@myself} class="flex flex-wrap gap-2">
        <.date_picker
          id="linked-start"
          name="start"
          value={@from}
          max={@to}
          label="From"
          class="w-[240px]"
        />
        <.date_picker
          id="linked-end"
          name="end"
          value={@to}
          min={@from}
          label="To"
          class="w-[240px]"
        />
      </form>
      <.button
        variant="outline"
        size="sm"
        id="linked-move"
        phx-click="move"
        phx-target={@myself}
      >
        Start on October 20
      </.button>
      <p id="linked-state" data-tick={@tick} class="text-sm text-muted-foreground">{@from} {@to}</p>
    </div>
    """
  end
end
```

### Date and time

One value for the day and the time, as a NaiveDateTime takes it.

```elixir
defmodule MyAppWeb.DatePickerDateTime do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "2026-10-16T14:30")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.field :let={c} id="date-picker-time" name="at" label="Delivery">
        <.date_picker
          {c}
          time
          value={@value}
          on_change="changed"
          target={@myself}
          class="w-[260px]"
        />
      </.field>
      <p class="text-sm text-muted-foreground">
        Sent to the server:
        <code id="date-picker-time-value" class="font-mono text-foreground">{@value}</code>
      </p>
    </div>
    """
  end
end
```

### In a form

Inside a form, with validation.

```elixir
defmodule MyAppWeb.DatePickerForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: person_form(%{}))}
  end

  def handle_event("validate", %{"person" => params}, socket) do
    {:noreply, assign(socket, :form, person_form(params))}
  end

  def handle_event("save", %{"person" => params}, socket) do
    {:noreply, assign(socket, :form, person_form(params))}
  end

  # "can't be blank" from the host's `errors` domain, as Ecto would give it.
  # The params keep LiveView's `_unused_` keys, so the field shows the error
  # only once the date picker was used or the form submitted.
  defp person_form(params) do
    errors =
      if params != %{} and params["birthday"] in [nil, ""],
        do: [birthday: {"can't be blank", [validation: :required]}],
        else: []

    to_form(params, as: :person, errors: errors)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="birthday-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} placeholder="Your name" />
        </.field>
        <.field
          :let={c}
          field={@form[:birthday]}
          label="Date of birth"
          description="Your date of birth is used to calculate your age."
        >
          <.date_picker {c} max={~D[2026-12-31]} />
        </.field>
        <div>
          <.button type="submit" id="birthday-save">Save</.button>
        </div>
        <p class="text-sm text-muted-foreground">
          Date on the server:
          <span id="birthday-chosen" class="font-medium text-foreground">
            {@form[:birthday].value}
          </span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Range in a form

The first and the last day are two fields of the form.

```elixir
defmodule MyAppWeb.DatePickerRangeForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, form: form(%{}, nil), saved: nil)}

  def handle_event("validate", %{"leave" => params}, socket),
    do: {:noreply, assign(socket, form: form(params, :validate), saved: nil)}

  def handle_event("save", %{"leave" => params}, socket) do
    form = form(params, :validate)
    saved = if form.errors == [], do: {params["starts_on"], params["ends_on"]}
    {:noreply, assign(socket, form: form, saved: saved)}
  end

  defp form(params, action) do
    errors =
      if action && params["starts_on"] in [nil, ""],
        do: [starts_on: {"Choose the days you are away.", []}],
        else: []

    to_form(params, as: :leave, errors: errors)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="range-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="flex w-full max-w-sm flex-col gap-6"
      >
        <.field
          :let={c}
          field={@form[:starts_on]}
          label="Leave"
          description="At most 21 days at a time."
        >
          <.date_picker {c} mode="range" end_field={@form[:ends_on]} max_days={21} />
        </.field>
        <.button type="submit" id="range-form-save" class="self-start">
          Ask for leave
        </.button>
        <p :if={@saved} id="range-form-saved" role="status" class="text-sm text-muted-foreground">
          {elem(@saved, 0)} – {elem(@saved, 1)}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Value set by the server

The server sets the date.

```elixir
defmodule MyAppWeb.DatePickerServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "2026-10-16", changes: 0)}

  def handle_event("set", %{"date" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # on_change: the person's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-server"
        name="due"
        value={@value}
        label="Due date"
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-set"
          phx-click="set"
          phx-value-date="2026-10-31"
          phx-target={@myself}
        >
          Choose October 31
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-december"
          phx-click="set"
          phx-value-date="2026-12-05"
          phx-target={@myself}
        >
          Choose December 5
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-clear"
          phx-click="set"
          phx-value-date=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="date-picker-server-value" class="font-medium text-foreground">{@value}</span>
        <span id="date-picker-server-changes" class="sr-only">{@changes}</span>
        <span id="date-picker-server-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Right to left

The calendar and its button follow the direction.

```elixir
defmodule MyAppWeb.DatePickerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.date_picker
        id="date-picker-rtl"
        name="due"
        value="2027-03-10"
        label="Due date"
        class="w-60"
      />
    </div>
    """
  end
end
```

## About

shadcn/ui's date picker is a popover around a calendar, and so is this one: UI
SDK's `ui-popover` (the popup, Escape, a press outside, focus return) around
UI SDK's `ui-calendar` (the grid and its keys), with the calendar's classes
and names from `calendar`.

    <.date_picker id="due" name="due" value={@due} />

In a form, pass `field={@form[:due]}`, or spread what `field` yields:

    <.field :let={c} field={@form[:due]} label="Due date">
      <.date_picker {c} />
    </.field>

The value is an ISO date string (`"2026-10-16"`). It is carried by an
`<input hidden>` with the field's name, so `phx-change` and submit receive
it with no hook, and `Phoenix.LiveViewTest`'s `form/3` can set it like any
other field. Choosing a date sends an `input` event from that input. With
`on_change`, the server is also sent `%{"id" => id, "value" => value}`.

The trigger has the box of an `input` (`h-9 rounded-md border`, the same
width and padding), shows the chosen date in the page's language
("16 Oktoba 2026") or the placeholder, and draws Lucide `calendar`. The
popup opens under it, start-aligned, 4 px away. The trigger has the `id`
you give. Its accessible name is the field's label followed by what it
shows ("Due date, 16 October 2026"), through `aria-labelledby` on
`"<id>-label"` (the `label` of `field`, or the `label` attribute, rendered
visually hidden) and `"<id>-text"`, so the visible text is always part of
the name.

The server owns the value. A new `value` reaches the open page through
`data-moja-value` and is not sent back. The inside is rendered once and then
left to UI SDK (`phx-update="ignore"`); the bounds reach it the same way as
the value. When the placeholder, the errors or the presets change, the
wrapper's id changes with them and the picker mounts again.

### Presets

`show_today` adds a "Today" button above the calendar (today in the
browser). Each `:preset` slot adds a button for a date of your own:

    <.date_picker id="due" name="due" show_today>
      <:preset value={Date.add(Date.utc_today(), 7)}>In a week</:preset>
    </.date_picker>

### A range

`mode="range"` chooses a first and a last day, on two months side by side:

    <.date_picker id="stay" mode="range" name="stay" value={{~D[2026-10-12], ~D[2026-10-16]}} />

The popup closes when the last day is chosen, and the server hears once. The
form sends `stay[from]` and `stay[to]`; `end_field` or `end_name` gives the
last day a field of its own, and the name you gave stays the first day's.
`on_change` receives `["2026-10-12", "2026-10-16"]`. `value` takes what the
calendar's range takes, a map with `from` and `to` among them.

`periods` adds ready-made ones beside the calendar, counted from today in the
browser: `today`, `yesterday`, `last_7_days`, `last_30_days`, `this_month`,
`last_month`, `this_year`. Their names are translated. A `:preset` of your own
takes a range as its value.

### A date with a time

`time` puts a time field under the calendar. The value is then a date and a
time, `"2026-10-16T14:30"`, as a `NaiveDateTime` or an `Ecto` field of that
type takes it. The popup stays open after a day is chosen, and its Close button
closes it. `default_time` is the time a first chosen day gets.

For a date years away, such as a date of birth, `caption="dropdown"` adds a
list of months and a list of years (see `calendar`).

## API Reference

### `<.date_picker>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The trigger button's id. The other ids are derived from it. A label whose id is `"<id>-label"` (as `field` renders) names it. |
| `mode` | `"single" \| "range"` | `"single"` | One date, or a range from a first to a last date. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:due]`): gives the name, the value and the errors. |
| `end_field` | `Phoenix.HTML.FormField` | `nil` | In a range, the form field of the last day; `field` is then the first day's. |
| `end_name` | `string` | `nil` | In a range, the name the last day submits under; `name` is then the first day's. |
| `name` | `string` | `nil` | The name the value submits under. |
| `value` | `any` | `nil` | The chosen date: `"2026-10-16"` or a `Date`; `nil` for none. With `time`, `"2026-10-16T14:30"` or a `NaiveDateTime`. In a range, `{from, to}`, `[from, to]` or a `Date.Range`. |
| `placeholder` | `string` | `nil` | Shown while no date is chosen. Defaults to the translated "Pick a date", or "Pick dates" in a range. |
| `label` | `string` | `nil` | The field's name for screen readers, when no visible label names it. Not shown. |
| `min` | `any` | `nil` | The earliest date that can be chosen. |
| `max` | `any` | `nil` | The latest date that can be chosen. |
| `unavailable` | `list` | `[]` | Dates that cannot be chosen (ISO strings, `Date`s or `Date.Range`s). |
| `months` | `integer` | `nil` | How many months are shown side by side. Defaults to 1, or 2 in a range. |
| `min_days` | `integer` | `nil` | The fewest days a range has, both ends counted. |
| `max_days` | `integer` | `nil` | The most days a range has, both ends counted. |
| `periods` | `list` | `[]` | Ready-made ranges beside the calendar: any of `today`, `yesterday`, `last_7_days`, `last_30_days`, `this_month`, `last_month`, `this_year`. |
| `time` | `boolean` | `false` | Adds a time to the date. Not with a range. |
| `default_time` | `string` | `"09:00"` | With `time`, the time a day gets when none was chosen. |
| `caption` | `"label" \| "dropdown"` | `"label"` | `dropdown` lets the person choose the month and the year from two lists, as `calendar`. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | The first day of the week, 0 for Sunday. Defaults to Sunday in English, Monday otherwise. |
| `locale` | `string` | `nil` | The language of the day labels screen readers hear. Defaults to the Gettext locale. |
| `today` | `any` | `nil` | Pins today's date. Defaults to today in the browser. |
| `show_today` | `boolean` | `false` | Adds a "Today" preset above the calendar. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The edge the popup opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How the popup lines up along that edge. `start` and `end` follow the page's direction. |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `on_open_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `class` | `any` | `nil` | Merged into the trigger's classes. |
| `content_class` | `any` | `nil` | Merged into the popup's classes. |
| `rest` | `global` | `—` | Spread on the wrapper, except `aria-describedby` and `aria-invalid`, which go on the trigger. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `preset` | `value` | A preset date, as a button above the calendar; in a range, beside it. |

## Keyboard

Pattern: Date Picker Dialog

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On the trigger: opens the calendar and focuses the chosen date, or today. On a date: chooses it, closes the calendar and returns focus to the trigger; in a range, the last date does |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or the next day |
| `ArrowUp`, `ArrowDown` | Moves to the same day of the previous or the next week |
| `Home`, `End` | Moves to the first or the last day of the week |
| `PageUp`, `PageDown` | Moves to the same day of the previous or the next month |
| `Shift + PageUp`, `Shift + PageDown` | Moves to the same day of the previous or the next year |
| `Escape` | Drops a range that is only begun; else closes the calendar without choosing and returns focus to the trigger |
| `Tab` | Moves between the presets, the month buttons, the grid and the time |
