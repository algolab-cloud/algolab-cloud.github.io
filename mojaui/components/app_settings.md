# App Settings

A settings page: its sections at the side, rows with one control each, and a bar to save.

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

## Installation

```bash
mix moja_ui.add app_settings
```

## Examples

### While a section loads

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

## About

A block. The sections are links, so each has an address of its own. Where the
block is narrower than 48rem they are one row that scrolls.

    <.app_settings id="settings" sections={@sections} section={@section}>
      <.settings_group title="Notifications" description="What we tell you, and where.">
        <.setting label="Email" description="Once a day." for="prefs_email">
          <.switch field={@form[:email]} />
        </.setting>
      </.settings_group>
      <.save_bar :if={@dirty} form="prefs-form" on_discard="discard" />
    </.app_settings>

A section is `%{id: …, label: …, icon: …}` with `navigate`, `patch` or `href`.

`settings_group` is one group of rows with its heading; `danger` marks the
group of the things that cannot be undone. `setting` is one row: what it is at
the start, its control at the end. `save_bar` stays at the bottom of what
scrolls while there is something to save; the host says when.

## API Reference

### `<.app_settings>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `sections` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`. |
| `section` (Required) | `any` | `—` | The `id` of the section being shown. |
| `title` | `string` | `nil` | The page's heading. Defaults to "Settings". |
| `description` | `string` | `nil` | A line under the title. |
| `loading` | `boolean` | `false` | Placeholders in place of the section. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `actions` |  | Buttons beside the title. |
| `inner_block` (Required) |  | The section: `settings_group`s. |

### `<.settings_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `title` (Required) | `string` | `—` |  |
| `description` | `string` | `nil` |  |
| `danger` | `boolean` | `false` | For what cannot be undone. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The rows: `setting`s. |

### `<.setting>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` (Required) | `string` | `—` |  |
| `description` | `string` | `nil` |  |
| `for` | `string` | `nil` | The control's id, which makes the name its label. |
| `stacked` | `boolean` | `false` | The control under the name where there is little room, for a field. |
| `class` | `any` | `nil` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The control. |

### `<.save_bar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `string` | `nil` | The id of the form that "Save" submits. |
| `text` | `string` | `nil` | Defaults to "You have changes that are not saved." |
| `on_discard` | `any` | `nil` | Shows "Discard" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for `on_discard`. |
| `loading` | `boolean` | `false` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves through the sections and the controls.
