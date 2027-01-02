# App Settings

Ukurasa wa mipangilio: sehemu zake pembeni, mistari yenye kidhibiti kimoja kila mmoja, na upau wa kuhifadhi.

```elixir
defmodule MyAppWeb.AppSettingsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppSettings
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Switch

  @saved %{
    "name" => "Asha K.",
    "email" => "asha@example.com",
    "language" => "en",
    "day" => "true",
    "news" => "false"
  }

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saved: @saved, values: @saved)}

  @impl true
  def handle_event("change", %{"prefs" => params}, socket),
    do: {:noreply, update(socket, :values, &Map.merge(&1, Map.take(params, Map.keys(@saved))))}

  # An example only: a host saves the values here.
  def handle_event("save", _params, socket),
    do: {:noreply, assign(socket, saved: socket.assigns.values)}

  def handle_event("discard", _params, socket),
    do: {:noreply, assign(socket, values: socket.assigns.saved)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "profile")

    ~H"""
    <div id={@id} class="w-full">
      <.app_settings
        id={"#{@id}-block"}
        sections={sections()}
        section={@page}
        description="Your account, and how the app works for you."
        class="min-h-160"
      >
        <.form
          :let={f}
          for={to_form(@values, as: "prefs", id: "#{@id}-prefs")}
          id={"#{@id}-form"}
          phx-change="change"
          phx-submit="save"
          phx-target={@myself}
          class="flex flex-1 flex-col gap-10"
        >
          <.settings_group
            :if={@page == "profile"}
            title="Profile"
            description="The people you work with see this."
          >
            <.setting label="Name" for={f[:name].id} stacked>
              <.input field={f[:name]} autocomplete="name" />
            </.setting>
            <.setting
              label="Email"
              description="Receipts go here too."
              for={f[:email].id}
              stacked
            >
              <.input field={f[:email]} type="email" autocomplete="email" />
            </.setting>
            <.setting label="Language" for={f[:language].id} stacked>
              <.native_select field={f[:language]} options={[{"English", "en"}, {"Kiswahili", "sw"}]} />
            </.setting>
          </.settings_group>

          <.settings_group
            :if={@page in ["profile", "alerts"]}
            title="Notifications"
            description="What we tell you by email."
          >
            <.setting
              label="Daily summary"
              description="One email every evening."
              for={f[:day].id}
            >
              <.switch field={f[:day]} />
            </.setting>
            <.setting
              label="News about the app"
              description="A few times a year."
              for={f[:news].id}
            >
              <.switch field={f[:news]} />
            </.setting>
          </.settings_group>

          <.settings_group
            :if={@page == "profile"}
            title="Close the account"
            danger
          >
            <.setting
              label="Delete everything"
              description={
                "Orders, customers and files. This cannot be undone."
              }
            >
              <.button type="button" variant="destructive" size="sm" class="max-sm:h-10">
                Delete
              </.button>
            </.setting>
          </.settings_group>

          <p :if={@page not in ["profile", "alerts"]} class="text-sm text-muted-foreground">
            The fields of this section go here.
          </p>

          <.save_bar
            :if={@values != @saved}
            form={"#{@id}-form"}
            on_discard="discard"
            target={@myself}
          />
        </.form>
      </.app_settings>
    </div>
    """
  end

  defp sections do
    [
      %{
        id: "profile",
        label: "Profile",
        icon: "user",
        patch: "?page=profile"
      },
      %{
        id: "alerts",
        label: "Notifications",
        icon: "bell",
        patch: "?page=alerts"
      },
      %{
        id: "look",
        label: "Appearance",
        icon: "palette",
        patch: "?page=look"
      },
      %{
        id: "members",
        label: "Members",
        icon: "users",
        patch: "?page=members"
      },
      %{
        id: "billing",
        label: "Billing",
        icon: "credit-card",
        patch: "?page=billing"
      }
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

func openAppSettingsBasic() Example {
	initial := appSettingsPrefs{
		name:     "Asha K.",
		email:    "asha@example.com",
		language: "en",
		day:      true,
		news:     false,
	}
	return &appSettingsBasic{page: "profile", saved: initial, values: initial}
}

type appSettingsPrefs struct {
	name, email, language string
	day, news             bool
}

type appSettingsBasic struct {
	page   string
	saved  appSettingsPrefs
	values appSettingsPrefs
}

func (a *appSettingsBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		a.page = p
	} else {
		a.page = "profile"
	}
}

func (a *appSettingsBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("prefs[name]") {
			a.values.name = e.get("prefs[name]")
		}
		if e.has("prefs[email]") {
			a.values.email = e.get("prefs[email]")
		}
		if e.has("prefs[language]") {
			a.values.language = e.get("prefs[language]")
		}
		if e.has("prefs[day]") {
			a.values.day = e.get("prefs[day]") == "true"
		}
		if e.has("prefs[news]") {
			a.values.news = e.get("prefs[news]") == "true"
		}
	case "save":
		a.saved = a.values
	case "discard":
		a.values = a.saved
	}
}

templ (a *appSettingsBasic) view() {
	<div id="example" class="w-full">
		@ui.AppSettings(ui.AppSettingsProps{
			ID:          "example-block",
			Sections:    appSettingsSections(ctx),
			Section:     a.page,
			Description: "Your account, and how the app works for you.",
			Class:       "min-h-160",
		}) {
			<form
				id="example-form"
				{ moja.On("change", moja.Post("change"))... }
				{ moja.On("submit", moja.Post("save"))... }
				class="flex flex-1 flex-col gap-10"
			>
				if a.page == "profile" {
					@ui.SettingsGroup(ui.SettingsGroupProps{
						Title:       "Profile",
						Description: "The people you work with see this.",
					}) {
						@ui.Setting(ui.SettingProps{Label: "Name", For: "example-form_name", Stacked: true}) {
							@ui.Input(ui.InputProps{
								Control: ui.Control{ID: "example-form_name", Name: "prefs[name]", Value: a.values.name},
								Attrs:   templ.Attributes{"autocomplete": "name"},
							})
						}
						@ui.Setting(ui.SettingProps{
							Label:       "Email",
							Description: "Receipts go here too.",
							For:         "example-form_email",
							Stacked:     true,
						}) {
							@ui.Input(ui.InputProps{
								Control: ui.Control{ID: "example-form_email", Name: "prefs[email]", Value: a.values.email},
								Type:    "email",
								Attrs:   templ.Attributes{"autocomplete": "email"},
							})
						}
						@ui.Setting(ui.SettingProps{Label: "Language", For: "example-form_language", Stacked: true}) {
							@ui.NativeSelect(ui.NativeSelectProps{
								Control: ui.Control{ID: "example-form_language", Name: "prefs[language]", Value: a.values.language},
								Options: []ui.SelectOption{
									{Label: "English", Value: "en"},
									{Label: "Kiswahili", Value: "sw"},
								},
							})
						}
					}
				}
				if a.page == "profile" || a.page == "alerts" {
					@ui.SettingsGroup(ui.SettingsGroupProps{
						Title:       "Notifications",
						Description: "What we tell you by email.",
					}) {
						@ui.Setting(ui.SettingProps{
							Label:       "Daily summary",
							Description: "One email every evening.",
							For:         "example-form_day",
						}) {
							@ui.Switch(ui.SwitchProps{
								Control: ui.Control{ID: "example-form_day", Name: "prefs[day]"},
								Checked: a.values.day,
							})
						}
						@ui.Setting(ui.SettingProps{
							Label:       "News about the app",
							Description: "A few times a year.",
							For:         "example-form_news",
						}) {
							@ui.Switch(ui.SwitchProps{
								Control: ui.Control{ID: "example-form_news", Name: "prefs[news]"},
								Checked: a.values.news,
							})
						}
					}
				}
				if a.page == "profile" {
					@ui.SettingsGroup(ui.SettingsGroupProps{
						Title:  "Close the account",
						Danger: true,
					}) {
						@ui.Setting(ui.SettingProps{
							Label:       "Delete everything",
							Description: "Orders, customers and files. This cannot be undone.",
						}) {
							@ui.Button(ui.ButtonProps{Type: "button", Variant: "destructive", Size: "sm", Class: "max-sm:h-10"}) {
								Delete
							}
						}
					}
				}
				if a.page != "profile" && a.page != "alerts" {
					<p class="text-sm text-muted-foreground">
						The fields of this section go here.
					</p>
				}
				if a.values != a.saved {
					@ui.SaveBar(ui.SaveBarProps{
						Form:      "example-form",
						OnDiscard: moja.Post("discard"),
					})
				}
			</form>
		}
	</div>
}

func appSettingsSections(ctx context.Context) []ui.AppSettingsSection {
	return []ui.AppSettingsSection{
		{ID: "profile", Label: "Profile", Icon: "user", Patch: "?page=profile"},
		{ID: "alerts", Label: "Notifications", Icon: "bell", Patch: "?page=alerts"},
		{ID: "look", Label: "Appearance", Icon: "palette", Patch: "?page=look"},
		{ID: "members", Label: "Members", Icon: "users", Patch: "?page=members"},
		{ID: "billing", Label: "Billing", Icon: "credit-card", Patch: "?page=billing"},
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add app_settings
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Wakati sehemu inapakia

```elixir
defmodule MyAppWeb.AppSettingsLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppSettings

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "profile")

    ~H"""
    <div id={@id} class="w-full">
      <.app_settings id={"#{@id}-block"} sections={sections()} section={@page} loading>
        <span></span>
      </.app_settings>
    </div>
    """
  end

  defp sections do
    [
      %{
        id: "profile",
        label: "Profile",
        icon: "user",
        patch: "?page=profile"
      },
      %{
        id: "alerts",
        label: "Notifications",
        icon: "bell",
        patch: "?page=alerts"
      },
      %{
        id: "look",
        label: "Appearance",
        icon: "palette",
        patch: "?page=look"
      },
      %{
        id: "members",
        label: "Members",
        icon: "users",
        patch: "?page=members"
      },
      %{
        id: "billing",
        label: "Billing",
        icon: "credit-card",
        patch: "?page=billing"
      }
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openAppSettingsLoading() Example { return &appSettingsLoading{page: "profile"} }

type appSettingsLoading struct {
	page string
}

func (a *appSettingsLoading) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		a.page = p
	} else {
		a.page = "profile"
	}
}

templ (a *appSettingsLoading) view() {
	<div id="example" class="w-full">
		@ui.AppSettings(ui.AppSettingsProps{
			ID:       "example-block",
			Sections: appSettingsSections(ctx),
			Section:  a.page,
			Loading:  true,
		}) {
			<span></span>
		}
	</div>
}

func appSettingsSections(ctx context.Context) []ui.AppSettingsSection {
	return []ui.AppSettingsSection{
		{ID: "profile", Label: "Profile", Icon: "user", Patch: "?page=profile"},
		{ID: "alerts", Label: "Notifications", Icon: "bell", Patch: "?page=alerts"},
		{ID: "look", Label: "Appearance", Icon: "palette", Patch: "?page=look"},
		{ID: "members", Label: "Members", Icon: "users", Patch: "?page=members"},
		{ID: "billing", Label: "Billing", Icon: "credit-card", Patch: "?page=billing"},
	}
}
```

## Kuhusu

Sehemu tayari. Sehemu za mipangilio ni viungo, kwa hiyo kila moja ina anwani yake. Pale nafasi ni nyembamba kuliko 48rem ni mstari mmoja unaosogea.

Sehemu ni `%{id: …, label: …, icon: …}` yenye `navigate`, `patch` au `href`.

`settings_group` ni kundi moja la mistari na kichwa chake; `danger` inaonyesha kundi la mambo yasiyoweza kurudishwa. `setting` ni mstari mmoja: ni nini mwanzoni, na kidhibiti chake mwishoni. `save_bar` inabaki chini ya kinachosogea wakati kuna cha kuhifadhi; mfumo wako unasema lini.

## Marejeo ya API

### `<.app_settings>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `sections` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`. |
| `section` (Inahitajika) | `any` | `—` | `id` ya sehemu inayoonyeshwa. |
| `title` | `string` | `nil` | kichwa cha ukurasa. Chaguo-msingi ni "Mipangilio". |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa sehemu. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `actions` |  | vitufe kando ya kichwa. |
| `inner_block` (Inahitajika) |  | sehemu yenyewe: `settings_group`. |

### `<.settings_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | kichwa cha kundi. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `danger` | `boolean` | `false` | kwa mambo yasiyoweza kurudishwa. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | mistari: `setting`. |

### `<.setting>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` (Inahitajika) | `string` | `—` | jina la mpangilio. |
| `description` | `string` | `nil` | mstari kuhusu mpangilio. |
| `for` | `string` | `nil` | id ya kidhibiti, ambayo inafanya jina kuwa lebo yake. |
| `stacked` | `boolean` | `false` | kidhibiti chini ya jina pale nafasi ni ndogo, kwa sehemu ya kuandika. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kidhibiti. |

### `<.save_bar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `form` | `string` | `nil` | id ya fomu inayotumwa na "Hifadhi". |
| `text` | `string` | `nil` | chaguo-msingi ni "Una mabadiliko ambayo hayajahifadhiwa." |
| `on_discard` | `any` | `nil` | inaonyesha "Acha mabadiliko" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya `on_discard`. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |

## Marejeo ya API (Go)

### `ui.AppSettings`

`AppSettings(p AppSettingsProps)`

AppSettings renders a settings page with side navigation and a content area.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `Sections` | `[]AppSettingsSection` |  |
| `Section` | `string` | `id` ya sehemu inayoonyeshwa. |
| `Title` | `string` | kichwa cha ukurasa. Chaguo-msingi ni "Mipangilio". |
| `Description` | `string` | mstari chini ya kichwa. |
| `Loading` | `bool` | vishika-nafasi mahali pa sehemu. |
| `Actions` | `templ.Component` | vitufe kando ya kichwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SettingsGroup`

`SettingsGroup(p SettingsGroupProps)`

SettingsGroup groups Setting rows under a heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Title` | `string` | kichwa cha kundi. |
| `Description` | `string` | mstari chini ya kichwa. |
| `Danger` | `bool` | kwa mambo yasiyoweza kurudishwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Setting`

`Setting(p SettingProps)`

Setting renders one setting row with its label, description, and control.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | jina la mpangilio. |
| `Description` | `string` | mstari kuhusu mpangilio. |
| `For` | `string` | id ya kidhibiti, ambayo inafanya jina kuwa lebo yake. |
| `Stacked` | `bool` | kidhibiti chini ya jina pale nafasi ni ndogo, kwa sehemu ya kuandika. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |

### `ui.SaveBar`

`SaveBar(p SaveBarProps)`

SaveBar renders a sticky bar at the bottom of the scroll area with Discard and Save buttons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Form` | `string` | id ya fomu inayotumwa na "Hifadhi". |
| `Text` | `string` | chaguo-msingi ni "Una mabadiliko ambayo hayajahifadhiwa." |
| `OnDiscard` | `moja.JS` | inaonyesha "Acha mabadiliko" na kutuma tukio hili. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |

### `ui.AppSettingsSection`

AppSettingsSection is one link in the AppSettings navigation rail.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Icon` | `string` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` inapita sehemu na vidhibiti.
