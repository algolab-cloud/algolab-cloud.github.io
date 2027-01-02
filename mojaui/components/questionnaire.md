# Questionnaire

A short series of questions, asked one step at a time, with one answer, several answers or free text.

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

## Installation

```bash
mix moja_ui.add questionnaire
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

The server owns the step: `on_step` asks for another one and `on_submit` receives all the answers.

```heex
<.questionnaire id="setup" for={@form} step={@step} on_change="change" on_step="step" on_submit="save">
  <:question field={:role} title="What do you work on?" options={[{"Design", "design"}]} required />
  <:question field={:notes} type="text" title="Anything else?" />
</.questionnaire>
```

## Composition

```text
questionnaire
└── question (field, title, description, type, options)
```

## Checking answers

Check the current answer when `on_step` arrives. To stop the person, keep the step and put an error on the form.

## Examples

### In a card

The questions inside a card with a title.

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

### Multiple choice

A question that accepts several answers.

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

### Free text answer

A question answered in the person's own words.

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

### Optional question

A question that is not required can be skipped, and its answer is dropped.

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

### Validated on the server

The server keeps the step until the answer is good, and says why.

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

### Conditional questions

A question appears only when an earlier answer calls for it.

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

### Resume where you left off

Saved answers and the step are given back, so the person carries on.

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

### In a dialog

A short survey opened from a button.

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

### With a bar

A bar moves with the step, and each question rises into its place.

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

## About

Markup plus a colocated hook (`phx-hook=".Questionnaire"`), no UI SDK.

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
        title="What do you do?"
        options={[{"Design", "design"}, {"Build", "build"}]}
        required
      />
      <:question field={:tools} type="multiple" title="Which tools?" options={@tools} />
      <:question field={:notes} type="text" title="Anything else?" />
    </.questionnaire>

`progress="bar"` draws a bar that moves with the step beside its "Question 2 of 5", and
`animate` lets each question rise into its place as it comes.

### The answers are form fields

The component is one `<form>`. Every question stays in the page, and the ones
that are not on screen are `hidden`, so each event carries all the answers. A
`single` question sends a string, `multiple` a list, `text` a string. A
question without an answer sends `""` (`[""]` for `multiple`, which Ecto's
`cast/4` turns into an empty list).

### The server holds the step

`step` counts from 1 and the component never changes it by itself:

- `on_change` is the form's `phx-change`. Store the answers.
- `on_step` asks for another step: `%{"step" => "2"}`. Next sends the answers
  with it, so check the current one there and keep the step when it is wrong.
  Previous and Skip send no answers, and Skip adds `"skip" => "role"`, the
  field to clear.
- `on_submit` is the last step's submit, with all the answers.

After a lost connection LiveView sends the form back through `on_step`, with
the answers and the step the person was on. A handler that stores the answers
when they are there and then sets the step needs no code for a reconnect:

    def handle_event("step", %{"step" => step} = params, socket) do
      answers = Map.get(params, "setup", socket.assigns.form.params)
      {:noreply, assign(socket, form: to_form(answers, as: "setup"), step: String.to_integer(step))}
    end

Store the answers as they came, do not merge them into the old ones: a change
marks untouched fields with `_unused_` keys, and one left behind hides an error.

A `required` question has no Skip button. The server decides what a missing
answer means: give the form an error for the field, and the question shows it.

After a step the hook moves focus to the new question, so a screen reader
reads its number, title and description.

## API Reference

### `<.questionnaire>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The form's id. The ids of the parts derive from it. |
| `for` (Required) | `Phoenix.HTML.Form` | `—` | The form that holds the answers, from `to_form/2`. |
| `step` | `integer` | `1` | The question on screen, from 1. The server owns it. |
| `on_change` (Required) | `any` | `—` | `phx-change` of the form: an answer changed. |
| `on_step` (Required) | `string` | `—` | Event name for Next, Previous and Skip, and for LiveView's form recovery after a reconnect. Receives `step`, the step asked for. |
| `on_submit` (Required) | `any` | `—` | `phx-submit` of the last step. |
| `target` | `any` | `nil` | `phx-target` for the three events. |
| `progress` | `"text" \| "bar"` | `"text"` | How far one is: in words, or in words with a bar. |
| `animate` | `boolean` | `false` | Each question rises into its place. |
| `submit_label` | `string` | `nil` | The last step's button. Defaults to the translated word for "Submit". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `question` (Required) | `field`, `title`, `description`, `type`, `options`, `placeholder`, `required` | One step. |

## API Reference (Go)

### `ui.Questionnaire`

`Questionnaire(p QuestionnaireProps)`

Questionnaire renders a short series of questions, one step at a time.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The form's id. The ids of the parts derive from it. |
| `FormName` | `string` | FormName prefixes input names as FormName[field] when non-empty. |
| `Step` | `int` | Step is the 1-based current question index, owned by the server. |
| `OnChange` | `moja.JS` | OnChange runs when an answer changes. |
| `OnStep` | `string` | OnStep is the event name for Next, Previous, Skip and form recovery. |
| `OnSubmit` | `moja.JS` | OnSubmit runs when the last step is submitted. |
| `Progress` | `string` | text (default) or bar. |
| `Animate` | `bool` | Animate lets each question rise into place. |
| `SubmitLabel` | `string` | SubmitLabel replaces the default "Submit" on the last step. |
| `Questions` | `[]QuestionnaireQuestion` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.QuestionnaireQuestion`

QuestionnaireQuestion is one step in a Questionnaire.

| Field | Type | Description |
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

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Description` | `string` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab`, `Shift+Tab` | Moves between the question's answers and the buttons |
| `ArrowDown`, `ArrowUp` | Moves to another answer and chooses it, in a `single` question |
| `Space` | Chooses the focused answer, or removes it in a `multiple` question |
| `Enter` | On a choice, goes to the next question, or submits the last one. In a `text` question, starts a new line |
