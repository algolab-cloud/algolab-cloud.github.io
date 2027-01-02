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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireBasic() Example { return &questionnaireBasic{step: 1} }

type questionnaireBasic struct {
	step      int
	done      bool
	role      string
	tools     []string
	notes     string
	roleError bool
}

func (q *questionnaireBasic) answer(e *Event) {
	if e.has("setup[role]") {
		q.role = e.get("setup[role]")
	}
	if e.has("setup[tools][]") {
		q.tools = questionnaireNonEmpty(e.all("setup[tools][]"))
	}
	if e.has("setup[notes]") {
		q.notes = e.get("setup[notes]")
	}
	switch e.get("skip") {
	case "role":
		q.role = ""
	case "tools":
		q.tools = nil
	case "notes":
		q.notes = ""
	}
	q.roleError = false
}

func (q *questionnaireBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		q.answer(e)
	case "step":
		q.answer(e)
		step := e.int("step")
		if step > 1 && q.role == "" {
			q.roleError = true
			q.step = 1
		} else {
			q.step = step
		}
	case "save":
		q.answer(e)
		q.done = true
	case "restart":
		q.step = 1
		q.done = false
		q.role = ""
		q.tools = nil
		q.notes = ""
		q.roleError = false
	}
}

templ (q *questionnaireBasic) view() {
	{{
		roles := questionnaireBasicRoles(ctx)
		tools := questionnaireBasicTools(ctx)
		var roleErrors []string
		if q.roleError {
			roleErrors = []string{"Choose an answer to continue."}
		}
	}}
	<div id="example" class="w-full max-w-md">
		if !q.done {
			@ui.Questionnaire(ui.QuestionnaireProps{
				ID:       "setup-questions",
				FormName: "setup",
				Step:     q.step,
				OnChange: moja.Post("change"),
				OnStep:   "step",
				OnSubmit: moja.Post("save"),
				Questions: []ui.QuestionnaireQuestion{
					{
						Field:    "role",
						Title:    "What do you work on most?",
						Options:  roles,
						Required: true,
						Value:    q.role,
						Errors:   roleErrors,
					},
					{
						Field:       "tools",
						Type:        "multiple",
						Title:       "Which tools do you use today?",
						Description: "Choose as many as you like.",
						Options:     tools,
						Values:      q.tools,
					},
					{
						Field:       "notes",
						Type:        "text",
						Title:       "Is there anything else we should know?",
						Placeholder: "Type your answer",
						Value:       q.notes,
					},
				},
			})
		}
		if q.done {
			<div id="setup-done" role="status" class="grid justify-items-start gap-4 text-sm">
				<p class="text-base font-medium">Thank you for your answers.</p>
				<dl class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1">
					<dt class="text-muted-foreground">Work</dt>
					<dd>{ questionnaireLabels(roles, []string{q.role}) }</dd>
					<dt class="text-muted-foreground">Tools</dt>
					<dd>{ questionnaireLabels(tools, q.tools) }</dd>
					<dt class="text-muted-foreground">Notes</dt>
					<dd>{ questionnaireLabels(nil, []string{q.notes}) }</dd>
				</dl>
				@ui.Button(ui.ButtonProps{Variant: "outline", Attrs: moja.OnClick(moja.Post("restart"))}) {
					Start again
				}
			</div>
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireLabels(options []ui.QuestionnaireOption, values []string) string {
	names := make(map[string]string, len(options))
	for _, o := range options {
		names[o.Value] = o.Label
	}
	cleaned := questionnaireNonEmpty(values)
	if len(cleaned) == 0 {
		return "–"
	}
	out := make([]string, len(cleaned))
	for i, v := range cleaned {
		if lbl, ok := names[v]; ok {
			out[i] = lbl
		} else {
			out[i] = v
		}
	}
	return strings.Join(out, ", ")
}

func questionnaireBasicRoles(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Design", Value: "design", Description: "Screens, flows and drawings"},
		{Label: "Engineering", Value: "engineering", Description: "Code and the systems it runs on"},
		{Label: "Support", Value: "support", Description: "Answers for customers"},
	}
}

func questionnaireBasicTools(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Spreadsheets", Value: "spreadsheets"},
		{Label: "Chat", Value: "chat"},
		{Label: "Calendar", Value: "calendar"},
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add questionnaire
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireCard() Example { return &questionnaireSimple{kind: "card", step: 1} }

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireMultiple() Example { return &questionnaireSimple{kind: "multiple", step: 1} }

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireFreeform() Example { return &questionnaireSimple{kind: "freeform", step: 1} }

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireSkip() Example { return &questionnaireSimple{kind: "skip", step: 1} }

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"regexp"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireValidation() Example { return &questionnaireValidation{step: 1} }

type questionnaireValidation struct {
	step      int
	done      bool
	note      string
	when      string
	noteError bool
}

func (q *questionnaireValidation) answer(e *Event) {
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	switch e.get("skip") {
	case "note":
		q.note = ""
	case "when":
		q.when = ""
	}
	q.noteError = false
}

func (q *questionnaireValidation) handle(e *Event) {
	switch e.Name {
	case "change":
		q.answer(e)
	case "step":
		q.answer(e)
		next := e.int("step")
		if next > q.step && !questionnaireOrderRe.MatchString(q.note) {
			q.noteError = true
		} else {
			q.step = next
		}
	case "save":
		q.answer(e)
		q.done = true
	}
}

templ (q *questionnaireValidation) view() {
	{{
		var errs []string
		if q.noteError {
			errs = []string{"Use the four digits on your receipt."}
		}
	}}
	<div id="example" class="w-full max-w-md">
		if !q.done {
			@ui.Questionnaire(ui.QuestionnaireProps{
				ID:       "example-q",
				FormName: "a",
				Step:     q.step,
				OnChange: moja.Post("change"),
				OnStep:   "step",
				OnSubmit: moja.Post("save"),
				Questions: []ui.QuestionnaireQuestion{
					{
						Field:       "note",
						Type:        "text",
						Title:       "What is your order number?",
						Required:    true,
						Placeholder: "1042",
						Value:       q.note,
						Errors:      errs,
					},
					{
						Field:   "when",
						Title:   "When should we call?",
						Options: questionnaireWhenOptions(ctx),
						Value:   q.when,
					},
				},
			})
		}
		if q.done {
			<p role="status" class="text-sm font-medium">
				Thank you for your answers.
			</p>
		}
	</div>
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

var questionnaireOrderRe = regexp.MustCompile(`^\d{4}$`)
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireConditional() Example {
	return &questionnaireSimple{kind: "conditional", step: 1}
}

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireResume() Example {
	return &questionnaireSimple{kind: "resume", step: 2, when: "pm"}
}

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireDialog() Example { return &questionnaireSimple{kind: "dialog", step: 1} }

type questionnaireSimple struct {
	kind   string
	step   int
	done   bool
	when   string
	way    string
	note   string
	topics []string
}

func (q *questionnaireSimple) answer(e *Event) {
	if e.has("a[when]") {
		q.when = e.get("a[when]")
	}
	if e.has("a[way]") {
		q.way = e.get("a[way]")
	}
	if e.has("a[note]") {
		q.note = e.get("a[note]")
	}
	if e.has("a[topics][]") {
		q.topics = questionnaireNonEmpty(e.all("a[topics][]"))
	}
	switch e.get("skip") {
	case "when":
		q.when = ""
	case "way":
		q.way = ""
	case "note":
		q.note = ""
	case "topics":
		q.topics = nil
	}
}

func (q *questionnaireSimple) handle(e *Event) {
	q.answer(e)
	switch e.Name {
	case "step":
		q.step = e.int("step")
	case "save":
		q.done = true
	}
}

func (q *questionnaireSimple) questions(ctx context.Context) []ui.QuestionnaireQuestion {
	whenQ := ui.QuestionnaireQuestion{
		Field:   "when",
		Title:   "When should we call?",
		Options: questionnaireWhenOptions(ctx),
		Value:   q.when,
	}
	topicsQ := ui.QuestionnaireQuestion{
		Field:       "topics",
		Type:        "multiple",
		Title:       "What is it about?",
		Description: "Choose all that apply.",
		Options:     questionnaireTopicsOptions(ctx),
		Values:      q.topics,
	}
	noteQ := ui.QuestionnaireQuestion{
		Field:       "note",
		Type:        "text",
		Title:       "Anything else we should know?",
		Placeholder: "Type your answer",
		Value:       q.note,
	}
	switch q.kind {
	case "multiple":
		return []ui.QuestionnaireQuestion{topicsQ, whenQ}
	case "freeform":
		return []ui.QuestionnaireQuestion{noteQ, whenQ}
	case "conditional":
		out := []ui.QuestionnaireQuestion{
			{
				Field: "way",
				Title: "How should we reach you?",
				Options: []ui.QuestionnaireOption{
					{Label: "Phone call", Value: "call"},
					{Label: "Text message", Value: "sms"},
				},
				Required: true,
				Value:    q.way,
			},
		}
		if q.way == "call" {
			out = append(out, whenQ)
		}
		return append(out, noteQ)
	case "skip":
		whenQ.Required = true
		return []ui.QuestionnaireQuestion{whenQ, noteQ, topicsQ}
	case "resume":
		return []ui.QuestionnaireQuestion{whenQ, topicsQ, noteQ}
	default: // card, dialog
		return []ui.QuestionnaireQuestion{whenQ, noteQ}
	}
}

templ (q *questionnaireSimple) body() {
	if !q.done {
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:        "example-q",
			FormName:  "a",
			Step:      q.step,
			OnChange:  moja.Post("change"),
			OnStep:    "step",
			OnSubmit:  moja.Post("save"),
			Questions: q.questions(ctx),
		})
	}
	if q.done {
		<p role="status" class="text-sm font-medium">
			Thank you for your answers.
		</p>
	}
}

templ (q *questionnaireSimple) view() {
	<div id="example" class="w-full max-w-md">
		if q.kind == "card" {
			@ui.Card(ui.CardProps{}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Ask for a call back
					}
					@ui.CardDescription(ui.PartProps{}) {
						Two short questions.
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					@q.body()
				}
			}
		} else if q.kind == "dialog" {
			@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
				@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
					Ask for a call back
				}
				@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Ask for a call back
						}
						@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
							Two short questions.
						}
					}
					@q.body()
				}
			}
		} else {
			@q.body()
		}
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}

func questionnaireWhenOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Morning", Value: "am"},
		{Label: "Afternoon", Value: "pm"},
		{Label: "Evening", Value: "eve"},
	}
}

func questionnaireTopicsOptions(ctx context.Context) []ui.QuestionnaireOption {
	return []ui.QuestionnaireOption{
		{Label: "Orders", Value: "orders"},
		{Label: "Payments", Value: "payments"},
		{Label: "Delivery", Value: "delivery"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQuestionnaireBar() Example { return &questionnaireBar{step: 1} }

type questionnaireBar struct {
	step  int
	work  string
	tools []string
	notes string
}

func (q *questionnaireBar) answer(e *Event) {
	if e.has("visit[work]") {
		q.work = e.get("visit[work]")
	}
	if e.has("visit[tools][]") {
		q.tools = questionnaireNonEmpty(e.all("visit[tools][]"))
	}
	if e.has("visit[notes]") {
		q.notes = e.get("visit[notes]")
	}
}

func (q *questionnaireBar) handle(e *Event) {
	q.answer(e)
	if e.Name == "step" {
		q.step = e.int("step")
	}
}

templ (q *questionnaireBar) view() {
	<div id="example" class="w-full max-w-md">
		@ui.Questionnaire(ui.QuestionnaireProps{
			ID:       "visit-questions",
			FormName: "visit",
			Step:     q.step,
			Progress: "bar",
			Animate:  true,
			OnChange: moja.Post("change"),
			OnStep:   "step",
			OnSubmit: moja.Post("change"),
			Questions: []ui.QuestionnaireQuestion{
				{
					Field: "work",
					Title: "What do you work on most?",
					Options: []ui.QuestionnaireOption{
						{Label: "Design", Value: "design"},
						{Label: "Engineering", Value: "engineering"},
					},
					Value: q.work,
				},
				{
					Field: "tools",
					Type:  "multiple",
					Title: "Which tools do you use today?",
					Options: []ui.QuestionnaireOption{
						{Label: "Spreadsheets", Value: "spreadsheets"},
						{Label: "Calendar", Value: "calendar"},
					},
					Values: q.tools,
				},
				{
					Field: "notes",
					Type:  "text",
					Title: "Is there anything else we should know?",
					Value: q.notes,
				},
			},
		})
	</div>
}

func questionnaireNonEmpty(vals []string) []string {
	var out []string
	for _, v := range vals {
		if v != "" {
			out = append(out, v)
		}
	}
	return out
}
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

## Marejeo ya API (Go)

### `ui.Questionnaire`

`Questionnaire(p QuestionnaireProps)`

Questionnaire renders a short series of questions, one step at a time.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya fomu. Id za sehemu zake hutokana nayo. |
| `FormName` | `string` | FormName prefixes input names as FormName[field] when non-empty. |
| `Step` | `int` | Swali lililo kwenye skrini, kuanzia 1. Ni la seva. |
| `OnChange` | `moja.JS` | OnChange runs when an answer changes. |
| `OnStep` | `string` | Jina la tukio la kuendelea, kurudi na kuruka, na la kurejesha fomu baada ya kuunganishwa tena. Hupokea `step`, hatua iliyoombwa. |
| `OnSubmit` | `moja.JS` | OnSubmit runs when the last step is submitted. |
| `Progress` | `string` | umbali uliofikiwa: `text` (kwa maneno) au `bar` (kwa maneno na upau). |
| `Animate` | `bool` | kila swali linapanda mahali pake. |
| `SubmitLabel` | `string` | Kitufe cha hatua ya mwisho. Kawaida ni neno lililotafsiriwa la "Submit". |
| `Questions` | `[]QuestionnaireQuestion` |  |
| `Class` | `string` | Huunganishwa baada ya madarasa ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.QuestionnaireQuestion`

QuestionnaireQuestion is one step in a Questionnaire.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Field` | `string` | Field is the form field name (e.g. "role"). |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Type` | `string` | single (default), multiple or text. |
| `Options` | `[]QuestionnaireOption` |  |
| `Placeholder` | `string` |  |
| `Required` | `bool` | Required hides the Skip button for this question. |
| `Value` | `string` | Value holds the current answer for single or text questions. |
| `Values` | `[]string` | Values holds the chosen answers for multiple questions. |
| `Errors` | `[]string` | Errors holds translated error messages to show under the question. |

### `ui.QuestionnaireOption`

QuestionnaireOption is one choice in a single or multiple question.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Description` | `string` |  |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab`, `Shift+Tab` | Husogea kati ya majibu ya swali na vitufe |
| `ArrowDown`, `ArrowUp` | Husogea hadi jibu lingine na kulichagua, katika swali la `single` |
| `Space` | Huchagua jibu lenye kitovu, au huliondoa katika swali la `multiple` |
| `Enter` | Kwenye chaguo, huenda swali linalofuata, au huwasilisha la mwisho. Katika swali la `text`, huanza mstari mpya |
