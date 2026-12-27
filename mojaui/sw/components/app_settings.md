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

## Usakinishaji

```bash
mix moja_ui.add app_settings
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

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` inapita sehemu na vidhibiti.
