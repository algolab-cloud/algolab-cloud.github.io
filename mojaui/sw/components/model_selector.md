# Model Selector

Menyu za kuchagua modeli inayojibu na kiasi cha kufikiri kwake.

```elixir
defmodule MyAppWeb.ModelSelectorDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, model: "balanced", effort: "medium", sent: nil)}

  @impl true
  def handle_event("model", %{"value" => model}, socket),
    do: {:noreply, assign(socket, model: model)}

  def handle_event("effort", %{"value" => effort}, socket),
    do: {:noreply, assign(socket, effort: effort)}

  def handle_event("ask", _params, socket) do
    %{model: model, effort: effort} = socket.assigns

    sent =
      gettext("Sent to %{model}, effort: %{effort}.",
        model: name(models(), model),
        effort: name(efforts(), effort)
      )

    {:noreply, assign(socket, sent: sent)}
  end

  defp models do
    [
      {"quick", "Quick", "Short questions"},
      {"balanced", "Balanced", "Most work"},
      {"deep", "Deep", "Long and hard problems"}
    ]
  end

  defp efforts do
    [
      {"low", "Low", nil},
      {"medium", "Medium", nil},
      {"high", "High", nil}
    ]
  end

  defp name(choices, value) do
    {_, name, _} = List.keyfind(choices, value, 0)
    name
  end

  attr :id, :string, required: true
  attr :label, :string, required: true
  attr :event, :string, required: true
  attr :value, :string, required: true
  attr :choices, :list, required: true
  attr :target, :any, required: true

  defp choice(assigns) do
    ~H"""
    <.dropdown_menu id={@id}>
      <.dropdown_menu_trigger>
        <.input_group_button size="sm">
          <span class="sr-only">{@label}:</span>
          {name(@choices, @value)}
          <.icon name="chevron-down" />
        </.input_group_button>
      </.dropdown_menu_trigger>
      <.dropdown_menu_content align="end" class="w-52">
        <.dropdown_menu_label>{@label}</.dropdown_menu_label>
        <.dropdown_menu_radio_group name={@event} value={@value} on_change={@event} target={@target}>
          <.dropdown_menu_radio_item :for={{value, name, note} <- @choices} value={value}>
            <span class="grid">
              {name}
              <span :if={note} class="text-xs text-muted-foreground">{note}</span>
            </span>
          </.dropdown_menu_radio_item>
        </.dropdown_menu_radio_group>
      </.dropdown_menu_content>
    </.dropdown_menu>
    """
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself}>
        <:tools>
          <div class="flex">
            <.choice
              id={"#{@id}-model"}
              label="Model"
              event="model"
              value={@model}
              choices={models()}
              target={@myself}
            />
            <.choice
              id={"#{@id}-effort"}
              label="Effort"
              event="effort"
              value={@effort}
              choices={efforts()}
              target={@myself}
            />
          </div>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm text-muted-foreground">{@sent}</p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openModelSelectorDemo() Example {
	return &modelSelectorDemo{model: "balanced", effort: "medium"}
}

type modelSelectorDemo struct {
	model  string
	effort string
	sent   string
}

func (m *modelSelectorDemo) handle(e *Event) {
	switch e.Name {
	case "model":
		if v := e.get("value"); v != "" {
			m.model = v
		}
	case "effort":
		if v := e.get("value"); v != "" {
			m.effort = v
		}
	case "ask":
		m.sent = fmt.Sprintf("Sent to %v, effort: %v.", modelSelectorName(modelSelectorModels(e.ctx), m.model), modelSelectorName(modelSelectorEfforts(e.ctx), m.effort))
	}
}

templ (m *modelSelectorDemo) view() {
	<div id="example" class="grid w-full max-w-lg gap-3">
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-ask"},
			OnSubmit: moja.Post("ask"),
			Tools:    modelSelectorTools(m.model, m.effort),
		})
		<p role="status" class="min-h-5 text-sm text-muted-foreground">{ m.sent }</p>
	</div>
}

type modelSelectorChoice struct {
	value string
	name  string
	note  string
}

func modelSelectorModels(ctx context.Context) []modelSelectorChoice {
	return []modelSelectorChoice{
		{value: "quick", name: "Quick", note: "Short questions"},
		{value: "balanced", name: "Balanced", note: "Most work"},
		{value: "deep", name: "Deep", note: "Long and hard problems"},
	}
}

func modelSelectorEfforts(ctx context.Context) []modelSelectorChoice {
	return []modelSelectorChoice{
		{value: "low", name: "Low"},
		{value: "medium", name: "Medium"},
		{value: "high", name: "High"},
	}
}

func modelSelectorName(choices []modelSelectorChoice, value string) string {
	for _, c := range choices {
		if c.value == value {
			return c.name
		}
	}
	return ""
}

templ modelSelectorMenu(id, label, event, value string, choices []modelSelectorChoice) {
	@ui.DropdownMenu(ui.DropdownMenuProps{ID: id}) {
		@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
			@ui.InputGroupButton(ui.InputGroupButtonProps{Size: "sm"}) {
				<span class="sr-only">{ label }:</span>
				{ modelSelectorName(choices, value) }
				@ui.Icon(ui.IconProps{Name: "chevron-down"})
			}
		}
		@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end", Class: "w-52"}) {
			@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
				{ label }
			}
			@ui.DropdownMenuRadioGroup(ui.DropdownMenuRadioGroupProps{
				Name:     event,
				Value:    value,
				OnChange: moja.Post(event),
			}) {
				for _, c := range choices {
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: c.value}) {
						<span class="grid">
							{ c.name }
							if c.note != "" {
								<span class="text-xs text-muted-foreground">{ c.note }</span>
							}
						</span>
					}
				}
			}
		}
	}
}

templ modelSelectorTools(model, effort string) {
	<div class="flex">
		@modelSelectorMenu("example-model", "Model", "model", model, modelSelectorModels(ctx))
		@modelSelectorMenu("example-effort", "Effort", "effort", effort, modelSelectorEfforts(ctx))
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add dropdown_menu dropdown_menu_extras prompt_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.dropdown_menu id="model">
  <.dropdown_menu_trigger>
    <.button variant="ghost" size="sm">Ya wastani</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_radio_group name="model" value={@model} on_change="model">
      <.dropdown_menu_radio_item value="quick">Ya haraka</.dropdown_menu_radio_item>
      <.dropdown_menu_radio_item value="balanced">Ya wastani</.dropdown_menu_radio_item>
    </.dropdown_menu_radio_group>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Sema kwa maneno machache kila modeli inafaa nini. Kagua kwenye seva kwamba mtu anaruhusiwa kutumia aliyoichagua.

## Muundo

```text
prompt_input
└── dropdown_menu (ndani ya slot tools)
    ├── dropdown_menu_trigger
    └── dropdown_menu_content
        └── dropdown_menu_radio_group
            └── dropdown_menu_radio_item
```

## Ufikikaji

Kitufe huonyesha kilichochaguliwa; jina lake liseme pia ni chaguo la nini, kama "Modeli: Ya wastani".

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `dropdown_menu`, `dropdown_menu_extras` na `prompt_input`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
