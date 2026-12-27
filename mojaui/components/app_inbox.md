# App Inbox

An inbox: folders, a list of messages, and the open one beside it to read and answer.

```elixir
defmodule MyAppWeb.AppInboxBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppInbox
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, q: "", unread: false, sent: nil, read: [])}

  @impl true
  def update(assigns, socket) do
    # An open message is read.
    id = get_in(assigns, [:query, "message"])

    {:ok,
     socket |> assign(assigns) |> update(:read, &if(id && id not in &1, do: [id | &1], else: &1))}
  end

  @impl true
  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}

  def handle_event("unread", %{"value" => value}, socket),
    do: {:noreply, assign(socket, unread: value == "unread")}

  # An example only: a host sends the answer here.
  def handle_event("reply", _params, socket),
    do: {:noreply, assign(socket, sent: socket.assigns.query["message"])}

  @impl true
  def render(assigns) do
    folder = assigns[:query]["folder"] || "inbox"
    all = messages(folder)

    assigns =
      assign(assigns,
        folder: folder,
        found: found(all, assigns.q, assigns.unread, assigns.read),
        message: Enum.find(all, &(&1.id == assigns[:query]["message"]))
      )

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.app_inbox
        id={"#{@id}-block"}
        folders={folders()}
        folder={@folder}
        messages={@found}
        message={@message}
        back={"?folder=" <> @folder}
        search={@q}
        on_search="search"
        unread={@unread}
        on_unread="unread"
        target={@myself}
        class="h-full"
      >
        <:folders_top>
          <.button size="sm" class="w-full max-sm:h-10">
            <.icon name="plus" />Write
          </.button>
        </:folders_top>
        <:body :let={m}>
          <p :for={line <- m.text}>{line}</p>
        </:body>
        <:actions>
          <.button
            variant="ghost"
            size="icon"
            label="Archive"
            title="Archive"
          >
            <.icon name="archive" />
          </.button>
          <.button
            variant="ghost"
            size="icon"
            label="Delete"
            title="Delete"
          >
            <.icon name="trash-2" />
          </.button>
        </:actions>
        <:reply :let={m}>
          <form id={"#{@id}-reply-#{m.id}"} phx-submit="reply" phx-target={@myself} class="grid gap-3">
            <.textarea
              id={"#{@id}-reply-text-#{m.id}"}
              name="text"
              value=""
              rows="3"
              required
              aria-label="Your answer"
              placeholder={gettext("Answer %{name}", name: m.from)}
            />
            <div class="flex items-center justify-between gap-4">
              <p role="status" class="text-sm text-muted-foreground">
                {if @sent == m.id, do: "Sent."}
              </p>
              <.button type="submit" size="sm" class="max-sm:h-10">
                <.icon name="reply" />Answer
              </.button>
            </div>
          </form>
        </:reply>
      </.app_inbox>
    </div>
    """
  end

  defp folders do
    [
      %{
        id: "inbox",
        label: "Inbox",
        icon: "inbox",
        patch: "?folder=inbox",
        count: 2
      },
      %{
        id: "starred",
        label: "Starred",
        icon: "star",
        patch: "?folder=starred"
      },
      %{id: "sent", label: "Sent", icon: "send", patch: "?folder=sent"},
      %{
        id: "archive",
        label: "Archive",
        icon: "archive",
        patch: "?folder=archive"
      },
      %{id: "bin", label: "Bin", icon: "trash-2", patch: "?folder=bin"}
    ]
  end

  defp found(messages, q, unread, read) do
    q = String.downcase(q)

    for message <- messages,
        message = Map.update!(message, :unread, &(&1 and message.id not in read)),
        message.unread or not unread,
        String.contains?(String.downcase(message.from <> " " <> message.subject), q),
        do: message
  end

  defp messages("inbox") do
    [
      message("1", "Asha K.", "Order A-1041 is ready?", "10:42", true, [
        "Hello, I ordered two chairs on Monday.",
        "Are they ready? I can come for them this afternoon, before five.",
        "Thank you."
      ])
      |> Map.put(:tags, ["Orders"]),
      message("2", "Neema J.", "Receipt for yesterday", "09:15", true, [
        "Good morning. I paid in cash yesterday and forgot the receipt.",
        "Can you send it to this address?"
      ]),
      message(
        "3",
        "Juma R.",
        "New delivery address",
        "Yesterday",
        false,
        [
          "We have moved. Please bring the next order to the new shop, beside the post office.",
          "The phone number is the same."
        ]
      )
      |> Map.put(:tags, ["Delivery", "Orders"]),
      message(
        "4",
        "Rehema S.",
        "Price for twenty chairs",
        "Yesterday",
        false,
        [
          "We are opening a small restaurant and need twenty chairs and five tables.",
          "What is your best price, and how long does it take?"
        ]
      ),
      message(
        "5",
        "Daudi L.",
        "Thank you",
        "Monday",
        false,
        [
          "The table came on time and looks very good."
        ]
      )
    ]
  end

  defp messages(_folder), do: []

  defp message(id, from, subject, time, unread, text) do
    %{
      id: id,
      from: from,
      email: String.downcase(hd(String.split(from))) <> "@example.com",
      subject: subject,
      preview: Enum.join(text, " "),
      time: time,
      unread: unread,
      text: text,
      patch: "?folder=inbox&message=" <> id
    }
  end
end
```

## Installation

```bash
mix moja_ui.add app_inbox
```

## Examples

### Nothing in the folder

```elixir
defmodule MyAppWeb.AppInboxEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppInbox

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.app_inbox
        id={"#{@id}-block"}
        folders={folders()}
        folder="inbox"
        messages={[]}
        class="h-full"
      >
        <:body></:body>
      </.app_inbox>
    </div>
    """
  end

  defp folders do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox", patch: "?folder=inbox"},
      %{
        id: "starred",
        label: "Starred",
        icon: "star",
        patch: "?folder=starred"
      },
      %{id: "sent", label: "Sent", icon: "send", patch: "?folder=sent"},
      %{
        id: "archive",
        label: "Archive",
        icon: "archive",
        patch: "?folder=archive"
      },
      %{id: "bin", label: "Bin", icon: "trash-2", patch: "?folder=bin"}
    ]
  end
end
```

### When they do not load

```elixir
defmodule MyAppWeb.AppInboxError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppInbox

  @impl true
  def mount(socket), do: {:ok, assign(socket, :loading, false)}

  @impl true
  # An example only: the second try fails too.
  def handle_event("again", _params, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, loading: false], 1000)
    {:noreply, assign(socket, :loading, true)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.app_inbox
        id={"#{@id}-block"}
        folders={folders()}
        folder="inbox"
        messages={[]}
        loading={@loading}
        error={!@loading}
        on_retry="again"
        target={@myself}
        class="h-full"
      >
        <:body></:body>
      </.app_inbox>
    </div>
    """
  end

  defp folders do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox", patch: "?folder=inbox"},
      %{
        id: "starred",
        label: "Starred",
        icon: "star",
        patch: "?folder=starred"
      },
      %{id: "sent", label: "Sent", icon: "send", patch: "?folder=sent"},
      %{
        id: "archive",
        label: "Archive",
        icon: "archive",
        patch: "?folder=archive"
      },
      %{id: "bin", label: "Bin", icon: "trash-2", patch: "?folder=bin"}
    ]
  end
end
```

### While the messages load

```elixir
defmodule MyAppWeb.AppInboxLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppInbox

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.app_inbox
        id={"#{@id}-block"}
        folders={folders()}
        folder="inbox"
        messages={[]}
        loading
        class="h-full"
      >
        <:body></:body>
      </.app_inbox>
    </div>
    """
  end

  defp folders do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox", patch: "?folder=inbox"},
      %{
        id: "starred",
        label: "Starred",
        icon: "star",
        patch: "?folder=starred"
      },
      %{id: "sent", label: "Sent", icon: "send", patch: "?folder=sent"},
      %{
        id: "archive",
        label: "Archive",
        icon: "archive",
        patch: "?folder=archive"
      },
      %{id: "bin", label: "Bin", icon: "trash-2", patch: "?folder=bin"}
    ]
  end
end
```

## About

A block. It follows the width it is given: from 64rem the folders stand at the
side, from 48rem the list and the message share the page, and below that
one shows at a time, with a button back to the list.

    <.app_inbox id="inbox" folders={@folders} folder={@folder} messages={@messages}
      message={@message} back="/inbox" search={@q} on_search="search">
      <:body :let={m}>{m.text}</:body>
      <:actions :let={m}><.button …>Archive</.button></:actions>
      <:reply :let={m}>…a form…</:reply>
    </.app_inbox>

A folder is `%{id: …, label: …, icon: …}` with an optional `count`. A message is
`%{id: …, from: …, subject: …, time: …}`, with an optional `preview`, `email`,
`unread` and `tags` (a list of words). Both take `navigate`, `patch` or
`href`, so each has an address and the browser's back button works.

Give the block a height: the list and the message each scroll in their own
place.

## API Reference

### `<.app_inbox>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `folders` | `list` | `[]` | The folders, or none. |
| `folder` | `any` | `nil` | The `id` of the open folder. |
| `messages` (Required) | `list` | `—` | The messages of the list, in order. |
| `message` | `map` | `nil` | The open message, as one of `messages`. |
| `back` | `string` | `nil` | The list's path, patched by the button back to it where only one shows. |
| `search` | `string` | `nil` | What is typed in the search. `nil` draws no search. |
| `on_search` | `any` | `nil` | The search's `phx-change`. Sends `q`. |
| `unread` | `boolean` | `false` | Whether only the unread messages show. |
| `on_unread` | `any` | `nil` | Shows the choice "All" or "Unread". Sends `value`: `all` or `unread`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `loading` | `boolean` | `false` | Placeholders in place of the list. |
| `error` | `any` | `nil` | A message in place of the list, or `true`. |
| `on_retry` | `any` | `nil` | Shows "Try again" beside `error`. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `folders_top` |  | Over the folders, such as a button to write. |
| `body` (Required) |  | The open message's text. `:let` gives the message. |
| `actions` |  | Buttons over the open message. `:let` gives it. |
| `reply` |  | Under the open message, such as a form. `:let` gives it. |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves through the folders, the search, the messages
