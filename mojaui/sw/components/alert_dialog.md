# Alert Dialog

Swali juu ya ukurasa linalopaswa kujibiwa kabla mtumiaji hajaendelea, kama kuthibitisha kufuta.

```elixir
defmodule MyAppWeb.AlertDialogBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.alert_dialog id="alert-basic">
        <.alert_dialog_trigger for="alert-basic" variant="outline">
          Delete account
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-basic">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-basic">
              Are you absolutely sure?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-basic">
              This action cannot be undone. This will permanently delete your account and remove your data from our servers.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-basic">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-basic">
              <.button variant="destructive">Delete</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add alert_dialog
```

## Matumizi

```heex
<.alert_dialog id="delete">
  <.alert_dialog_trigger for="delete" variant="destructive">Futa</.alert_dialog_trigger>
  <.alert_dialog_content for="delete">
    <.alert_dialog_header>
      <.alert_dialog_title for="delete">Ufute faili hili?</.alert_dialog_title>
      <.alert_dialog_description for="delete">Hili haliwezi kutenduliwa.</.alert_dialog_description>
    </.alert_dialog_header>
    <.alert_dialog_footer>
      <.alert_dialog_cancel for="delete"><.button variant="outline">Ghairi</.button></.alert_dialog_cancel>
      <.alert_dialog_action for="delete"><.button variant="destructive">Futa</.button></.alert_dialog_action>
    </.alert_dialog_footer>
  </.alert_dialog_content>
</.alert_dialog>
```

## Muundo

```text
alert_dialog
├─ alert_dialog_trigger
└─ alert_dialog_content
   ├─ alert_dialog_header
   │  ├─ alert_dialog_title
   │  └─ alert_dialog_description
   └─ alert_dialog_footer
      ├─ alert_dialog_cancel
      └─ alert_dialog_action
```

## Ufikikaji

Kitovu kinaanzia kwenye Ghairi, kwa hiyo kubonyeza `Enter` kwa mazoea hakuleti madhara. Taja kitu kinachobadilishwa kwenye kichwa.

## Alert dialog au dialog

Alert dialog huuliza swali moja na haiwezi kufungwa kwa kubofya nje. Kwa fomu na chochote mtu anaweza kuachana nacho, tumia `dialog`.

## Mifano

### Ya hatari

Ikoni nyekundu na kitendo chekundu kwa kufuta.

```elixir
defmodule MyAppWeb.AlertDialogDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-destructive">
        <.alert_dialog_trigger for="alert-destructive" variant="destructive">
          Delete conversation
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-destructive" size="sm">
          <.alert_dialog_header>
            <div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-destructive/10 text-destructive">
              <.icon name="triangle-alert" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-destructive">
              Delete this conversation?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-destructive">
              The messages and their files are removed for good.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-destructive">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-destructive">
              <.button variant="destructive">Delete</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

### Ndogo

size="sm" hutoa dirisha jembamba lenye vitufe viwili vinavyolingana, linafaa kwa ndiyo au hapana.

```elixir
defmodule MyAppWeb.AlertDialogSmall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-small">
        <.alert_dialog_trigger for="alert-small" variant="outline">
          Allow notifications
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-small" size="sm">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-small">
              Allow notifications?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-small">
              We tell you when a call is waiting.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-small">
              <.button variant="outline">Not now</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-small">
              <.button>Allow</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

### Na aikoni

Ikoni juu ya kichwa inaonyesha mara moja kinachoulizwa.

```elixir
defmodule MyAppWeb.AlertDialogMedia do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-media">
        <.alert_dialog_trigger for="alert-media" variant="outline">
          Share file
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-media">
          <.alert_dialog_header>
            <div class="mb-2 flex size-12 items-center justify-center justify-self-center rounded-lg bg-muted sm:justify-self-start">
              <.icon name="file-text" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-media">
              Share this file?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-media">
              Everyone in the team will be able to read it.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-media">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-media">
              <.button>Share</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

### Ndogo yenye ikoni

Dirisha jembamba lenye ikoni katikati.

```elixir
defmodule MyAppWeb.AlertDialogSmallMedia do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-small-media">
        <.alert_dialog_trigger for="alert-small-media" variant="outline">
          Sign out
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-small-media" size="sm">
          <.alert_dialog_header>
            <div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-muted">
              <.icon name="log-out" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-small-media">
              Sign out?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-small-media">
              You will need your password to come back.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-small-media">
              <.button variant="outline">Stay</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-small-media">
              <.button>Sign out</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

### Kitendo kinachofanyika kwenye seva

Kitendo kinafanyika kwenye seva na kinawashwa tu jina la mradi likiandikwa.

```elixir
defmodule MyAppWeb.AlertDialogLiveAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @project "garden"

  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, typed: "", deleted: 0, project: @project)}
  end

  def handle_event("open-change", %{"open" => open}, socket) do
    # A fresh question each time it opens. Not on close: the action's own
    # click and the close may reach the server in either order.
    {:noreply, assign(socket, open: open, typed: if(open, do: "", else: socket.assigns.typed))}
  end

  def handle_event("type", %{"confirm" => %{"name" => typed}}, socket) do
    {:noreply, assign(socket, :typed, typed)}
  end

  def handle_event("delete", _params, socket) do
    if socket.assigns.typed == socket.assigns.project do
      {:noreply, assign(socket, deleted: socket.assigns.deleted + 1)}
    else
      {:noreply, socket}
    end
  end

  def render(assigns) do
    assigns = assign(assigns, :matches, assigns.typed == assigns.project)

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.alert_dialog id="alert-live" open={@open} on_open_change="open-change" target={@myself}>
        <.alert_dialog_trigger for="alert-live" variant="destructive">
          Delete project
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-live">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-live">
              {gettext("Delete the project %{name}?", name: @project)}
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-live">
              Its files are deleted for everyone. Type its name to confirm.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <form id="alert-live-form" phx-change="type" phx-target={@myself}>
            <.field
              :let={c}
              id="alert-live-name"
              name="confirm[name]"
              value={@typed}
              label="Project name"
            >
              <.input {c} autocomplete="off" />
            </.field>
          </form>
          <p id="alert-live-tick" class="text-xs text-muted-foreground">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-live">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-live">
              <.button
                id="alert-live-delete"
                variant="destructive"
                disabled={!@matches}
                phx-click="delete"
                phx-target={@myself}
              >
                Delete
              </.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
      <p id="alert-live-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p id="alert-live-deleted" class="text-sm text-muted-foreground">
        {gettext("Deleted on the server: %{count}", count: @deleted)}
      </p>
    </div>
    """
  end
end
```

### Limefunguliwa na seva

Seva inafungua swali kwa kuweka open.

```elixir
defmodule MyAppWeb.AlertDialogServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="alert-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="alert-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#alert-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.alert_dialog id="alert-server" open={@open} on_open_change="open-change" target={@myself}>
        <.alert_dialog_trigger for="alert-server" variant="outline">
          Open
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-server">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-server">
              Leave without saving?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-server">
              {gettext("Server updates: %{count}", count: @tick)}
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-server">
              <.button variant="outline">Stay</.button>
            </.alert_dialog_cancel>
            <.button
              id="alert-server-close"
              variant="outline"
              phx-click="server-close"
              phx-target={@myself}
            >
              Close from the server
            </.button>
            <.button id="alert-server-close-client" phx-click={MojaUI.JS.close("#alert-server")}>
              Close in the browser
            </.button>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
      <p id="alert-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p id="alert-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Maandishi yanaanzia kulia na vitufe vinapangwa kinyume.

```elixir
defmodule MyAppWeb.AlertDialogRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.alert_dialog id="alert-rtl">
        <.alert_dialog_trigger for="alert-rtl" variant="outline">
          Cancel the order
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-rtl" dir="rtl">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-rtl">
              Cancel the order?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-rtl">
              The kitchen has not started on it yet.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-rtl">
              <.button variant="outline">Keep it</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-rtl">
              <.button>Cancel the order</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya dirisha la tahadhari la UI SDK (`import "moja_ui/alert_dialog"`). Maudhui yake yanabaki hai, kama `dialog`. Tofauti na dirisha la kawaida, lina jukumu `alertdialog`, kubofya nje hakulifungi kamwe, na linafunguka kitovu kikiwa kwenye kitufe cha kughairi, jibu lisilo na madhara.

```heex
<.alert_dialog id="delete-account" open={@confirming} on_open_change="confirming">
  <.alert_dialog_trigger for="delete-account" variant="destructive">
    Futa akaunti
  </.alert_dialog_trigger>
  <.alert_dialog_content for="delete-account">
    <.alert_dialog_header>
      <.alert_dialog_title for="delete-account">Ufute akaunti yako?</.alert_dialog_title>
      <.alert_dialog_description for="delete-account">
        Hili haliwezi kutenduliwa.
      </.alert_dialog_description>
    </.alert_dialog_header>
    <.alert_dialog_footer>
      <.alert_dialog_cancel for="delete-account">
        <.button variant="outline">Ghairi</.button>
      </.alert_dialog_cancel>
      <.alert_dialog_action for="delete-account">
        <.button variant="destructive" phx-click="delete">Futa</.button>
      </.alert_dialog_action>
    </.alert_dialog_footer>
  </.alert_dialog_content>
</.alert_dialog>
```

Kila sehemu inapokea `for`, yaani `id` ya `alert_dialog` yake, na kutengeneza `id` yake kutoka kwake (`delete-account-content`, `delete-account-title`…), kwa sababu UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu.

`alert_dialog_cancel` na `alert_dialog_action` zinafunika kitufe chako, kama `asChild` ya shadcn. Zote mbili hufunga dirisha. Kitufe cha kitendo kinabaki na `phx-click` yake, kwa hiyo kitendo ni tukio la kawaida la LiveView; kufungwa kunakofuata kunafika kwa `on_open_change` kama `open: false`. Kitovu huanzia kwenye kitufe cha kughairi popote kilipo chini ya dirisha.

`alert_dialog_title` inahitajika ndani ya `alert_dialog_content`: UI SDK inaelekeza `aria-labelledby` ya maudhui kwake. `alert_dialog_description` inakuwa `aria-describedby`; iweke, kwa sababu swali linahitaji matokeo yake.

### Kufungua na kufunga

- Mtumiaji hulifungua kwa kitufe cha kufungua, na hulifunga kwa Escape, kitufe cha kughairi au kitufe cha kitendo. Kubofya nje hakufanyi chochote.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, dirisha hufunguka au hufungwa bila tukio lolote kurudi. `MojaUI.JS.open("#delete-account")` na `MojaUI.JS.close("#delete-account")` hufanya hivyo hivyo kwenye kivinjari tu.
- Mtumiaji akilifungua au kulifunga, `on_open_change` inapokea `%{"id" => "delete-account", "open" => false}`.

## Marejeo ya API

### `<.alert_dialog>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya dirisha. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `open` | `boolean` | `false` | kama dirisha liko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za dirisha. |

### `<.alert_dialog_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"default"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `destructive`, `outline`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.alert_dialog_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ni dirisha jembamba ambalo vitufe vyake viwili vinagawana upana wa sehemu ya chini. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya dirisha. |

### `<.alert_dialog_cancel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-cancel"`. Kitovu huanzia kwenye kitufe kilicho ndani yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button variant="outline">` au `<button>`), kinachofunga dirisha. |

### `<.alert_dialog_action>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-action"`. Kila kitendo kingine ndani ya dirisha moja kipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja, kinachofunga dirisha. `phx-click` yake (au `type="submit"` yenye `form`) ndiyo hufanya kazi. |

### `<.alert_dialog_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.alert_dialog_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe vya majibu. |

### `<.alert_dialog_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | swali. |

### `<.alert_dialog_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `alert_dialog` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kinachotokea mtumiaji akikubali. |

## Kibodi

Mtindo: Alert Dialog

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamishia kitovu kwenye kipengele kinachofuata ndani ya dirisha; kutoka cha mwisho, hurudi cha kwanza |
| `Shift + Tab` | Huhamishia kitovu kwenye kipengele kilichotangulia ndani ya dirisha; kutoka cha kwanza, huenda cha mwisho |
| `Escape` | Hufunga dirisha na kurudisha kitovu kwenye kitufe cha kufungua |
