# Sidebar Dialog

A window of settings with a sidebar of sections inside it.

```elixir
defmodule MyAppWeb.SidebarDialogBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Switch

  @impl true
  def update(assigns, socket) do
    # `?open=1` opens it at once, for the gallery's preview.
    opened? = get_in(assigns, [:query, "open"]) == "1"

    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:open, fn -> opened? end)
     |> assign_new(:section, fn -> "alerts" end)}
  end

  @impl true
  def handle_event("open", %{"open" => open}, socket), do: {:noreply, assign(socket, open: open)}
  def handle_event("section", %{"id" => id}, socket), do: {:noreply, assign(socket, section: id)}
  def handle_event("save", _params, socket), do: {:noreply, assign(socket, open: false)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.sidebar_dialog
        id={"#{@id}-settings"}
        title="Settings"
        description="Change how the app looks and what it tells you."
        sections={sections()}
        section={@section}
        on_section="section"
        open={@open}
        on_open_change="open"
        target={@myself}
      >
        <:trigger>Open the settings</:trigger>
        <.fields section={@section} />
        <:footer>
          <.button size="sm" phx-click="save" phx-target={@myself}>
            Save
          </.button>
        </:footer>
      </.sidebar_dialog>
    </div>
    """
  end

  attr :section, :string, required: true

  defp fields(%{section: "alerts"} = assigns) do
    ~H"""
    <div class="divide-y">
      <.row
        :for={
          {name, text, note, on} <- [
            {"orders", "New orders",
             "As soon as one comes in.", true},
            {"stock", "Low stock",
             "When a product is nearly finished.", true},
            {"day", "Daily summary",
             "One email every evening.", false},
            {"news", "News about the app",
             "A few times a year.", false}
          ]
        }
        name={name}
        text={text}
        note={note}
      >
        <.switch id={"alerts-" <> name} name={name} checked={on} />
      </.row>
    </div>
    """
  end

  defp fields(%{section: "look"} = assigns) do
    ~H"""
    <div class="divide-y">
      <.row
        name="theme"
        text="Theme"
        note="Dark is easier on the eyes at night."
      >
        <.native_select
          id="look-theme"
          name="theme"
          value="auto"
          options={[
            {"As the computer", "auto"},
            {"Light", "light"},
            {"Dark", "dark"}
          ]}
        />
      </.row>
      <.row
        name="dense"
        text="Smaller rows"
        note="More of a list fits on the screen."
      >
        <.switch id="look-dense" name="dense" checked={false} />
      </.row>
    </div>
    """
  end

  defp fields(assigns) do
    ~H"""
    <p class="text-sm text-muted-foreground">
      The fields of this section go here.
    </p>
    """
  end

  attr :name, :string, required: true
  attr :text, :string, required: true
  attr :note, :string, required: true
  slot :inner_block, required: true

  defp row(assigns) do
    ~H"""
    <div class="flex items-center justify-between gap-6 py-4 text-sm first:pt-0">
      <div class="grid gap-0.5">
        <label for={field_id(@name)} class="font-medium">{@text}</label>
        <span class="text-muted-foreground">{@note}</span>
      </div>
      {render_slot(@inner_block)}
    </div>
    """
  end

  defp field_id(name) when name in ~w(theme dense), do: "look-" <> name
  defp field_id(name), do: "alerts-" <> name

  defp sections do
    [
      %{id: "alerts", label: "Notifications", icon: "bell"},
      %{id: "look", label: "Appearance", icon: "palette"},
      %{id: "region", label: "Language and region", icon: "globe"},
      %{id: "privacy", label: "Privacy", icon: "lock"},
      %{id: "audio", label: "Sound", icon: "play"},
      %{id: "advanced", label: "Advanced", icon: "settings"}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarDialogBasic() Example { return &sidebarDialogExample{section: "alerts"} }

type sidebarDialogExample struct {
	open    bool
	initSet bool
	section string
	loading bool
}

func (s *sidebarDialogExample) params(query url.Values) {
	if !s.initSet {
		s.initSet = true
		if query.Get("open") == "1" {
			s.open = true
		}
	}
}

func (s *sidebarDialogExample) handle(e *Event) {
	switch e.Name {
	case "open":
		s.open = e.get("open") == "true"
	case "section":
		s.section = e.get("id")
	case "save":
		s.open = false
	}
}

templ (s *sidebarDialogExample) view() {
	{{
		var footer templ.Component
		if !s.loading {
			footer = sidebarDialogFooter()
		}
	}}
	<div id="example" class="flex w-full justify-center p-6">
		@ui.SidebarDialog(ui.SidebarDialogProps{
			ID:           "example-settings",
			Title:        "Settings",
			Description:  "Change how the app looks and what it tells you.",
			Sections:     sidebarDialogSections(ctx),
			Section:      s.section,
			OnSection:    moja.Post("section"),
			Open:         s.open,
			OnOpenChange: moja.Post("open"),
			Loading:      s.loading,
			Trigger:      sidebarDialogTriggerLabel(),
			Footer:       footer,
		}) {
			if !s.loading {
				@sidebarDialogFields(s.section)
			}
		}
	</div>
}

func sidebarDialogSections(ctx context.Context) []ui.SidebarDialogSection {
	return []ui.SidebarDialogSection{
		{ID: "alerts", Label: "Notifications", Icon: "bell"},
		{ID: "look", Label: "Appearance", Icon: "palette"},
		{ID: "region", Label: "Language and region", Icon: "globe"},
		{ID: "privacy", Label: "Privacy", Icon: "lock"},
		{ID: "audio", Label: "Sound", Icon: "play"},
		{ID: "advanced", Label: "Advanced", Icon: "settings"},
	}
}

templ sidebarDialogTriggerLabel() {
	Open the settings
}

templ sidebarDialogFooter() {
	@ui.Button(ui.ButtonProps{Size: "sm", Attrs: moja.OnClick(moja.Post("save"))}) {
		Save
	}
}

templ sidebarDialogRow(forID, text, note string) {
	<div class="flex items-center justify-between gap-6 py-4 text-sm first:pt-0">
		<div class="grid gap-0.5">
			<label for={ forID } class="font-medium">{ text }</label>
			<span class="text-muted-foreground">{ note }</span>
		</div>
		{ children... }
	</div>
}

templ sidebarDialogFields(section string) {
	if section == "alerts" {
		{{
			rows := []struct {
				name, text, note string
				on               bool
			}{
				{"orders", "New orders", "As soon as one comes in.", true},
				{"stock", "Low stock", "When a product is nearly finished.", true},
				{"day", "Daily summary", "One email every evening.", false},
				{"news", "News about the app", "A few times a year.", false},
			}
		}}
		<div class="divide-y">
			for _, r := range rows {
				@sidebarDialogRow("alerts-"+r.name, r.text, r.note) {
					@ui.Switch(ui.SwitchProps{
						Control: ui.Control{ID: "alerts-" + r.name, Name: r.name},
						Checked: r.on,
					})
				}
			}
		</div>
	} else if section == "look" {
		<div class="divide-y">
			@sidebarDialogRow("look-theme", "Theme", "Dark is easier on the eyes at night.") {
				@ui.NativeSelect(ui.NativeSelectProps{
					Control: ui.Control{ID: "look-theme", Name: "theme", Value: "auto"},
					Options: []ui.SelectOption{
						{Label: "As the computer", Value: "auto"},
						{Label: "Light", Value: "light"},
						{Label: "Dark", Value: "dark"},
					},
				})
			}
			@sidebarDialogRow("look-dense", "Smaller rows", "More of a list fits on the screen.") {
				@ui.Switch(ui.SwitchProps{
					Control: ui.Control{ID: "look-dense", Name: "dense"},
				})
			}
		</div>
	} else {
		<p class="text-sm text-muted-foreground">
			The fields of this section go here.
		</p>
	}
}
```

## Installation

```bash
mix moja_ui.add sidebar_dialog
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### While a section loads

```elixir
defmodule MyAppWeb.SidebarDialogLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDialog

  @impl true
  def update(assigns, socket) do
    # `?open=1` opens it at once, for the gallery's preview.
    opened? = get_in(assigns, [:query, "open"]) == "1"

    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:open, fn -> opened? end)
     |> assign_new(:section, fn -> "alerts" end)}
  end

  @impl true
  def handle_event("open", %{"open" => open}, socket), do: {:noreply, assign(socket, open: open)}
  def handle_event("section", %{"id" => id}, socket), do: {:noreply, assign(socket, section: id)}
  def handle_event("save", _params, socket), do: {:noreply, assign(socket, open: false)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.sidebar_dialog
        id={"#{@id}-settings"}
        title="Settings"
        description="Change how the app looks and what it tells you."
        sections={sections()}
        section={@section}
        on_section="section"
        open={@open}
        on_open_change="open"
        target={@myself}
        loading
      >
        <:trigger>Open the settings</:trigger>
      </.sidebar_dialog>
    </div>
    """
  end

  defp sections do
    [
      %{id: "alerts", label: "Notifications", icon: "bell"},
      %{id: "look", label: "Appearance", icon: "palette"},
      %{id: "region", label: "Language and region", icon: "globe"},
      %{id: "privacy", label: "Privacy", icon: "lock"},
      %{id: "audio", label: "Sound", icon: "play"},
      %{id: "advanced", label: "Advanced", icon: "settings"}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarDialogLoading() Example {
	return &sidebarDialogExample{section: "alerts", loading: true}
}

type sidebarDialogExample struct {
	open    bool
	initSet bool
	section string
	loading bool
}

func (s *sidebarDialogExample) params(query url.Values) {
	if !s.initSet {
		s.initSet = true
		if query.Get("open") == "1" {
			s.open = true
		}
	}
}

func (s *sidebarDialogExample) handle(e *Event) {
	switch e.Name {
	case "open":
		s.open = e.get("open") == "true"
	case "section":
		s.section = e.get("id")
	case "save":
		s.open = false
	}
}

templ (s *sidebarDialogExample) view() {
	{{
		var footer templ.Component
		if !s.loading {
			footer = sidebarDialogFooter()
		}
	}}
	<div id="example" class="flex w-full justify-center p-6">
		@ui.SidebarDialog(ui.SidebarDialogProps{
			ID:           "example-settings",
			Title:        "Settings",
			Description:  "Change how the app looks and what it tells you.",
			Sections:     sidebarDialogSections(ctx),
			Section:      s.section,
			OnSection:    moja.Post("section"),
			Open:         s.open,
			OnOpenChange: moja.Post("open"),
			Loading:      s.loading,
			Trigger:      sidebarDialogTriggerLabel(),
			Footer:       footer,
		}) {
			if !s.loading {
				@sidebarDialogFields(s.section)
			}
		}
	</div>
}

func sidebarDialogSections(ctx context.Context) []ui.SidebarDialogSection {
	return []ui.SidebarDialogSection{
		{ID: "alerts", Label: "Notifications", Icon: "bell"},
		{ID: "look", Label: "Appearance", Icon: "palette"},
		{ID: "region", Label: "Language and region", Icon: "globe"},
		{ID: "privacy", Label: "Privacy", Icon: "lock"},
		{ID: "audio", Label: "Sound", Icon: "play"},
		{ID: "advanced", Label: "Advanced", Icon: "settings"},
	}
}

templ sidebarDialogTriggerLabel() {
	Open the settings
}

templ sidebarDialogFooter() {
	@ui.Button(ui.ButtonProps{Size: "sm", Attrs: moja.OnClick(moja.Post("save"))}) {
		Save
	}
}

templ sidebarDialogRow(forID, text, note string) {
	<div class="flex items-center justify-between gap-6 py-4 text-sm first:pt-0">
		<div class="grid gap-0.5">
			<label for={ forID } class="font-medium">{ text }</label>
			<span class="text-muted-foreground">{ note }</span>
		</div>
		{ children... }
	</div>
}

templ sidebarDialogFields(section string) {
	if section == "alerts" {
		{{
			rows := []struct {
				name, text, note string
				on               bool
			}{
				{"orders", "New orders", "As soon as one comes in.", true},
				{"stock", "Low stock", "When a product is nearly finished.", true},
				{"day", "Daily summary", "One email every evening.", false},
				{"news", "News about the app", "A few times a year.", false},
			}
		}}
		<div class="divide-y">
			for _, r := range rows {
				@sidebarDialogRow("alerts-"+r.name, r.text, r.note) {
					@ui.Switch(ui.SwitchProps{
						Control: ui.Control{ID: "alerts-" + r.name, Name: r.name},
						Checked: r.on,
					})
				}
			}
		</div>
	} else if section == "look" {
		<div class="divide-y">
			@sidebarDialogRow("look-theme", "Theme", "Dark is easier on the eyes at night.") {
				@ui.NativeSelect(ui.NativeSelectProps{
					Control: ui.Control{ID: "look-theme", Name: "theme", Value: "auto"},
					Options: []ui.SelectOption{
						{Label: "As the computer", Value: "auto"},
						{Label: "Light", Value: "light"},
						{Label: "Dark", Value: "dark"},
					},
				})
			}
			@sidebarDialogRow("look-dense", "Smaller rows", "More of a list fits on the screen.") {
				@ui.Switch(ui.SwitchProps{
					Control: ui.Control{ID: "look-dense", Name: "dense"},
				})
			}
		</div>
	} else {
		<p class="text-sm text-muted-foreground">
			The fields of this section go here.
		</p>
	}
}
```

## About

A block over `dialog` and the parts of `sidebar`. The sections stand at the
side; on a phone they are one row that scrolls, above the section itself.

    <.sidebar_dialog id="settings" title="Settings" sections={@sections} section={@section}
      on_section="section" open={@open} on_open_change="settings">
      <:trigger>Settings</:trigger>
      …the section's fields…
      <:footer><.button phx-click="save">Save</.button></:footer>
    </.sidebar_dialog>

A section is `%{id: "sound", label: "Sound", icon: "bell"}`. `on_section`
sends `id`; the host changes `section` and the content. The window keeps its
size, so it does not jump between sections.

## API Reference

### `<.sidebar_dialog>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The dialog's id. Part ids are derived from it. |
| `title` (Required) | `string` | `—` | The window's name, over the sections. |
| `description` | `string` | `nil` | Said to a screen reader after the title. |
| `sections` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps. |
| `section` (Required) | `any` | `—` | The `id` of the section being shown. |
| `on_section` | `any` | `nil` | Sends `id` when a section is pressed. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `open` | `boolean` | `false` | As on `dialog`. |
| `on_open_change` | `any` | `nil` | As on `dialog`. |
| `loading` | `boolean` | `false` | Placeholders in place of the section. |
| `class` | `any` | `nil` | Merged onto the window. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `trigger` | `variant` | What the button that opens it says. |
| `inner_block` (Required) |  | The section's content. |
| `footer` |  | Buttons that stay at the bottom while the content scrolls. |

## API Reference (Go)

### `ui.SidebarDialog`

`SidebarDialog(p SidebarDialogProps)`

SidebarDialog renders a modal settings window with a sidebar of sections.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID and Title are required. |
| `Title` | `string` | The window's name, over the sections. |
| `Description` | `string` | Said to a screen reader after the title. |
| `Sections` | `[]SidebarDialogSection` |  |
| `Section` | `string` | The `id` of the section being shown. |
| `OnSection` | `moja.JS` | Sends `id` when a section is pressed. |
| `Open` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Loading` | `bool` | Placeholders in place of the section. |
| `Trigger` | `templ.Component` | Trigger renders a DialogTrigger button; TriggerVariant defaults to "outline". |
| `TriggerVariant` | `string` |  |
| `Footer` | `templ.Component` | Buttons that stay at the bottom while the content scrolls. |
| `Class` | `string` | Merged onto the window. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarDialogSection`

SidebarDialogSection is one section button in a SidebarDialog.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Icon` | `string` |  |

## Keyboard

Pattern: Dialog (Modal)

| Key | Action |
| --- | --- |
| `Tab` | Moves through the sections, the content and the close button, and stays inside |
| `Enter`, `Space` | On a section, shows it |
| `Escape` | Closes the window and returns focus to the button that opened it |
