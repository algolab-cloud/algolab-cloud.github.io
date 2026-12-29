# Questionnaire

Mfululizo mfupi wa maswali, yanayoulizwa hatua moja kwa wakati, yenye jibu moja, majibu kadhaa au maandishi huru.

```elixir
defmodule MyAppWeb.QuestionnaireBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Questionnaire

  @form "setup"

  @impl true
  def mount(socket), do: {:ok, start(socket)}

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  # Next, Previous, Skip, and the form's recovery after a reconnect.
  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    missing? = step > 1 and socket.assigns.form.params["role"] in [nil, ""]

    if missing?,
      do: {:noreply, role_error(socket)},
      else: {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  def handle_event("restart", _params, socket), do: {:noreply, start(socket)}

  defp start(socket), do: assign(socket, form: to_form(%{}, as: @form), step: 1, done: false)

  defp answer(socket, params) do
    answers = Map.get(params, @form, socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: @form))
  end

  defp role_error(socket) do
    errors = [role: "Choose an answer to continue."]
    assign(socket, form: to_form(socket.assigns.form.params, as: @form, errors: errors), step: 1)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id="setup-questions"
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:role}
          title="What do you work on most?"
          options={roles()}
          required
        />
        <:question
          field={:tools}
          type="multiple"
          title="Which tools do you use today?"
          description="Choose as many as you like."
          options={tools()}
        />
        <:question
          field={:notes}
          type="text"
          title="Is there anything else we should know?"
          placeholder="Type your answer"
        />
      </.questionnaire>
      <div :if={@done} id="setup-done" role="status" class="grid justify-items-start gap-4 text-sm">
        <p class="text-base font-medium">Thank you for your answers.</p>
        <dl class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1">
          <dt class="text-muted-foreground">Work</dt>
          <dd>{labels(roles(), @form.params["role"])}</dd>
          <dt class="text-muted-foreground">Tools</dt>
          <dd>{labels(tools(), @form.params["tools"])}</dd>
          <dt class="text-muted-foreground">Notes</dt>
          <dd>{labels([], @form.params["notes"])}</dd>
        </dl>
        <.button variant="outline" phx-click="restart" phx-target={@myself}>
          Start again
        </.button>
      </div>
    </div>
    """
  end

  defp roles do
    [
      %{
        label: "Design",
        value: "design",
        description: "Screens, flows and drawings"
      },
      %{
        label: "Engineering",
        value: "engineering",
        description: "Code and the systems it runs on"
      },
      %{
        label: "Support",
        value: "support",
        description: "Answers for customers"
      }
    ]
  end

  defp tools do
    [
      {"Spreadsheets", "spreadsheets"},
      {"Chat", "chat"},
      {"Calendar", "calendar"}
    ]
  end

  defp labels(options, answer) do
    names = Map.new(options, fn option -> pair(option) end)

    case answer |> List.wrap() |> Enum.reject(&(&1 == "")) do
      [] -> "–"
      values -> Enum.map_join(values, ", ", &Map.get(names, &1, &1))
    end
  end

  defp pair(%{label: label, value: value}), do: {value, label}
  defp pair({label, value}), do: {value, label}
end
```

## Usakinishaji

```bash
mix moja_ui.add questionnaire
```

## Matumizi

Seva inamiliki hatua: `on_step` inaomba nyingine na `on_submit` inapokea majibu yote.

```heex
<.questionnaire id="setup" for={@form} step={@step} on_change="change" on_step="step" on_submit="save">
  <:question field={:role} title="Unafanya kazi gani?" options={[{"Usanifu", "design"}]} required />
  <:question field={:notes} type="text" title="Kuna kingine?" />
</.questionnaire>
```

## Muundo

```text
questionnaire
└── question (field, title, description, type, options)
```

## Kukagua majibu

Kagua jibu la sasa `on_step` inapofika. Kumzuia mtu, baki kwenye hatua na uweke kosa kwenye fomu.

## Mifano

### Ndani ya kadi

Maswali ndani ya kadi yenye kichwa.

```elixir
defmodule MyAppWeb.QuestionnaireCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.card>
        <.card_header>
          <.card_title>Ask for a call back</.card_title>
          <.card_description>Two short questions.</.card_description>
        </.card_header>
        <.card_content>
          <.questionnaire
            :if={!@done}
            id={"#{@id}-q"}
            for={@form}
            step={@step}
            on_change="change"
            on_step="step"
            on_submit="save"
            target={@myself}
          >
            <:question
              field={:when}
              title="When should we call?"
              options={[
                {"Morning", "am"},
                {"Afternoon", "pm"},
                {"Evening", "eve"}
              ]}
            />
            <:question
              field={:note}
              title="Anything else we should know?"
              type="text"
              placeholder="Type your answer"
            />
          </.questionnaire>
          <p :if={@done} role="status" class="text-sm font-medium">
            Thank you for your answers.
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Chaguo nyingi

Swali linalokubali majibu kadhaa.

```elixir
defmodule MyAppWeb.QuestionnaireMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:topics}
          title="What is it about?"
          type="multiple"
          options={[
            {"Orders", "orders"},
            {"Payments", "payments"},
            {"Delivery", "delivery"}
          ]}
          description="Choose all that apply."
        />
        <:question
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Jibu la maandishi

Swali linalojibiwa kwa maneno ya mtu mwenyewe.

```elixir
defmodule MyAppWeb.QuestionnaireFreeform do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:note}
          title="Anything else we should know?"
          type="text"
          placeholder="Type your answer"
        />
        <:question
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Swali la hiari

Swali lisilo la lazima linaweza kurukwa, na jibu lake linaondolewa.

```elixir
defmodule MyAppWeb.QuestionnaireSkip do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
          required
        />
        <:question
          field={:note}
          title="Anything else we should know?"
          type="text"
          placeholder="Type your answer"
        />
        <:question
          field={:topics}
          title="What is it about?"
          type="multiple"
          options={[
            {"Orders", "orders"},
            {"Payments", "payments"},
            {"Delivery", "delivery"}
          ]}
          description="Choose all that apply."
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Inakaguliwa na seva

Seva inabaki kwenye hatua hadi jibu liwe sawa, na kusema kwa nini.

```elixir
defmodule MyAppWeb.QuestionnaireValidation do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:note}
          title="What is your order number?"
          type="text"
          required
          placeholder="1042"
        />
        <:question
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    errors = if step > socket.assigns.step, do: errors(socket.assigns.form.params), else: []

    if errors == [],
      do: {:noreply, assign(socket, step: step)},
      else:
        {:noreply,
         assign(socket, form: to_form(socket.assigns.form.params, as: "a", errors: errors))}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end

  defp errors(%{"note" => note}) do
    if note =~ ~r/\A\d{4}\z/,
      do: [],
      else: [note: "Use the four digits on your receipt."]
  end

  defp errors(_), do: [note: "Use the four digits on your receipt."]
end
```

### Maswali yenye masharti

Swali linatokea tu jibu la awali likilihitaji.

```elixir
defmodule MyAppWeb.QuestionnaireConditional do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:way}
          title="How should we reach you?"
          options={[
            {"Phone call", "call"},
            {"Text message", "sms"}
          ]}
          required
        />
        <:question
          :if={@form.params["way"] == "call"}
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
        />
        <:question
          field={:note}
          title="Anything else we should know?"
          type="text"
          placeholder="Type your answer"
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Endelea ulipoishia

Majibu yaliyohifadhiwa na hatua vinarudishwa, ili mtu aendelee.

```elixir
defmodule MyAppWeb.QuestionnaireResume do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{"when" => "pm"}, as: "a") end)
     |> assign_new(:step, fn -> 2 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        :if={!@done}
        id={"#{@id}-q"}
        for={@form}
        step={@step}
        on_change="change"
        on_step="step"
        on_submit="save"
        target={@myself}
      >
        <:question
          field={:when}
          title="When should we call?"
          options={[
            {"Morning", "am"},
            {"Afternoon", "pm"},
            {"Evening", "eve"}
          ]}
        />
        <:question
          field={:topics}
          title="What is it about?"
          type="multiple"
          options={[
            {"Orders", "orders"},
            {"Payments", "payments"},
            {"Delivery", "delivery"}
          ]}
          description="Choose all that apply."
        />
        <:question
          field={:note}
          title="Anything else we should know?"
          type="text"
          placeholder="Type your answer"
        />
      </.questionnaire>
      <p :if={@done} role="status" class="text-sm font-medium">
        Thank you for your answers.
      </p>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Ndani ya dirisha

Utafiti mfupi unaofunguliwa kwa kitufe.

```elixir
defmodule MyAppWeb.QuestionnaireDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "a") end)
     |> assign_new(:step, fn -> 1 end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.dialog id={"#{@id}-dialog"}>
        <.dialog_trigger for={"#{@id}-dialog"}>
          Ask for a call back
        </.dialog_trigger>
        <.dialog_content for={"#{@id}-dialog"}>
          <.dialog_header>
            <.dialog_title for={"#{@id}-dialog"}>
              Ask for a call back
            </.dialog_title>
            <.dialog_description for={"#{@id}-dialog"}>
              Two short questions.
            </.dialog_description>
          </.dialog_header>
          <.questionnaire
            :if={!@done}
            id={"#{@id}-q"}
            for={@form}
            step={@step}
            on_change="change"
            on_step="step"
            on_submit="save"
            target={@myself}
          >
            <:question
              field={:when}
              title="When should we call?"
              options={[
                {"Morning", "am"},
                {"Afternoon", "pm"},
                {"Evening", "eve"}
              ]}
            />
            <:question
              field={:note}
              title="Anything else we should know?"
              type="text"
              placeholder="Type your answer"
            />
          </.questionnaire>
          <p :if={@done} role="status" class="text-sm font-medium">
            Thank you for your answers.
          </p>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket) do
    socket = answer(socket, params)
    step = String.to_integer(step)
    {:noreply, assign(socket, step: step)}
  end

  def handle_event("save", params, socket),
    do: {:noreply, socket |> answer(params) |> assign(done: true)}

  defp answer(socket, params) do
    answers = Map.get(params, "a", socket.assigns.form.params)
    answers = if field = params["skip"], do: Map.delete(answers, field), else: answers
    assign(socket, form: to_form(answers, as: "a"))
  end
end
```

### Na upau

Upau unasogea na hatua, na kila swali linapanda mahali pake.

```elixir
defmodule MyAppWeb.QuestionnaireBar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Questionnaire

  @impl true
  def mount(socket), do: {:ok, assign(socket, form: to_form(%{}, as: "visit"), step: 1)}

  @impl true
  def handle_event("change", params, socket), do: {:noreply, answer(socket, params)}

  def handle_event("step", %{"step" => step} = params, socket),
    do: {:noreply, socket |> answer(params) |> assign(:step, String.to_integer(step))}

  defp answer(socket, %{"visit" => answers}),
    do: assign(socket, :form, to_form(answers, as: "visit"))

  defp answer(socket, _params), do: socket

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.questionnaire
        id="visit-questions"
        for={@form}
        step={@step}
        progress="bar"
        animate
        on_change="change"
        on_step="step"
        on_submit="change"
        target={@myself}
      >
        <:question
          field={:work}
          title="What do you work on most?"
          options={[
            {"Design", "design"},
            {"Engineering", "engineering"}
          ]}
        />
        <:question
          field={:tools}
          type="multiple"
          title="Which tools do you use today?"
          options={[
            {"Spreadsheets", "spreadsheets"},
            {"Calendar", "calendar"}
          ]}
        />
        <:question
          field={:notes}
          type="text"
          title="Is there anything else we should know?"
        />
      </.questionnaire>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook iliyowekwa pamoja (`phx-hook=".Questionnaire"`),
hakuna UI SDK.

```heex
<.questionnaire
  id="setup"
  for={@form}
  step={@step}
  on_change="change"
  on_step="step"
  on_submit="save"
>
  <:question
    field={:role}
    title="Unafanya kazi gani?"
    options={[{"Ubunifu", "design"}, {"Ujenzi", "build"}]}
    required
  />
  <:question field={:tools} type="multiple" title="Zana zipi?" options={@tools} />
  <:question field={:notes} type="text" title="Kuna lingine?" />
</.questionnaire>
```

**Majibu ni sehemu za fomu.** Kijenzi ni `<form>` moja. Kila swali hubaki
kwenye ukurasa, na yasiyo kwenye skrini huwa `hidden`, kwa hiyo kila tukio
hubeba majibu yote. Swali la `single` hutuma maandishi, `multiple` hutuma orodha,
na `text` hutuma maandishi. Swali lisilo na jibu hutuma `""` (`[""]` kwa
`multiple`).

**Seva inashikilia hatua.** `step` huanza na 1, na kijenzi hakiibadilishi
chenyewe:

- `on_change` ni `phx-change` ya fomu. Hifadhi majibu.
- `on_step` huomba hatua nyingine: `%{"step" => "2"}`. Kitufe cha kuendelea hutuma majibu pamoja nayo, kwa hiyo kagua jibu la sasa hapo na ubaki kwenye hatua hiyo likiwa na kosa. Kurudi na kuruka havitumi majibu, na kuruka huongeza `"skip" => "role"`, sehemu ya kufuta.
- `on_submit` ni kuwasilisha kwa hatua ya mwisho, pamoja na majibu yote.

Muunganisho ukikatika, LiveView hurudisha fomu kupitia `on_step`, ikiwa na majibu
na hatua ambayo mtu alikuwa. Hifadhi majibu yakiwepo, kisha weka hatua; hakuna
msimbo mwingine unaohitajika. Yahifadhi kama yalivyokuja, usiyachanganye na ya
zamani: ufunguo wa `_unused_` uliobaki huficha kosa.

Swali la `required` halina kitufe cha kuruka. Seva huamua maana ya jibu
linalokosekana: ipe fomu kosa la sehemu hiyo, na swali litalionyesha.

Baada ya hatua, hook huhamisha kitovu hadi kwenye swali jipya, ili kisoma skrini
kisome namba, kichwa na maelezo yake.

## Marejeo ya API

### `<.questionnaire>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Id ya fomu. Id za sehemu zake hutokana nayo. |
| `for` (Inahitajika) | `Phoenix.HTML.Form` | `—` | Fomu inayoshikilia majibu, kutoka `to_form/2`. |
| `step` | `integer` | `1` | Swali lililo kwenye skrini, kuanzia 1. Ni la seva. |
| `on_change` (Inahitajika) | `any` | `—` | `phx-change` ya fomu: jibu limebadilika. |
| `on_step` (Inahitajika) | `string` | `—` | Jina la tukio la kuendelea, kurudi na kuruka, na la kurejesha fomu baada ya kuunganishwa tena. Hupokea `step`, hatua iliyoombwa. |
| `on_submit` (Inahitajika) | `any` | `—` | `phx-submit` ya hatua ya mwisho. |
| `target` | `any` | `nil` | `phx-target` ya matukio hayo matatu. |
| `progress` | `"text" \| "bar"` | `"text"` | umbali uliofikiwa: `text` (kwa maneno) au `bar` (kwa maneno na upau). |
| `animate` | `boolean` | `false` | kila swali linapanda mahali pake. |
| `submit_label` | `string` | `nil` | Kitufe cha hatua ya mwisho. Kawaida ni neno lililotafsiriwa la "Submit". |
| `class` | `any` | `nil` | Huunganishwa baada ya madarasa ya msingi. |
| `rest` | `global` | `—` | Huwekwa kwenye `<form>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `question` (Inahitajika) | `field`, `title`, `description`, `type`, `options`, `placeholder`, `required` | Hatua moja: `field`, `title`, `description`, `type` (`single`, `multiple` au `text`), `options`, `placeholder` na `required`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab`, `Shift+Tab` | Husogea kati ya majibu ya swali na vitufe |
| `ArrowDown`, `ArrowUp` | Husogea hadi jibu lingine na kulichagua, katika swali la `single` |
| `Space` | Huchagua jibu lenye kitovu, au huliondoa katika swali la `multiple` |
| `Enter` | Kwenye chaguo, huenda swali linalofuata, au huwasilisha la mwisho. Katika swali la `text`, huanza mstari mpya |
