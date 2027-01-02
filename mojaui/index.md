# mojaui

> Components for Phoenix LiveView in the look of shadcn/ui. Copy them into your app and make them your own.

Pre-alpha. Names may still change.

## Sections

- [Introduction](/mojaui/docs/introduction.md): mojaui is a set of components for Phoenix LiveView, in the look of shadcn/ui. You copy the components you want into your own app, and from then on they are your code. A small package stays behind them for the parts that must be easy to upgrade.
- [Components](/mojaui/components.md)
- [AI chat](/mojaui/docs/ai-chat.md)
- [Installation](/mojaui/docs/installation.md): From an empty folder to a first screen, and the same for an app you already have.
- [Theming](/mojaui/docs/theming.md): Colours, corners, space, shadows and fonts are CSS variables in one file, `assets/css/moja_ui.css`. Change a value there and every component follows. The names are those of shadcn/ui, so a palette made for it fits here.
- [Commands](/mojaui/docs/cli.md): mojaui has seven Mix tasks. Run them from the root of your app, or from the web app of an umbrella. `mix help moja_ui.add` prints the full text of one.
- [Blocks](/mojaui/docs/blocks.md): A block is a finished section of a screen, built from components: a sign-in form, a sidebar with its page, a dashboard. You add it like a component, and it is just as much your code.
- [The registry](/mojaui/docs/registry.md): The registry is the list that `mix moja_ui.add` reads: a folder with the components, their texts, and one `registry.json` that describes them. You can make one of your own, to share components between the apps of your company.
- [AI tools](/mojaui/docs/ai.md): Coding assistants do well with mojaui for a simple reason: the components are in your repository, where the tool can read them. A few lines make it better still.
- [Changelog](/mojaui/docs/changelog.md): What has changed, in short. Nothing is released yet, so all of this is work towards the first version.

## Components

- [Accordion](/mojaui/components/accordion.md): A stack of headings that each open and close a section of content, one at a time or several, on native details elements.
- [Alert](/mojaui/components/alert.md): A short message that stands out from the page, with a title, a description and an optional icon, in five variants.
- [Alert Dialog](/mojaui/components/alert_dialog.md): A question over the page that must be answered before the person goes on, such as confirming a deletion.
- [Animated Number](/mojaui/components/animated_number.md): A number whose digits roll to their new value when the server changes it.
- [Aspect Ratio](/mojaui/components/aspect_ratio.md): A box that keeps a width-to-height ratio, such as 16/9, for an image or a video.
- [Attachment](/mojaui/components/attachment.md): A file, image or link attached to a message or a form, with its size, orientation and state: idle, uploading, processing, error or done.
- [Audio Player](/mojaui/components/audio_player.md): A sound player with play and pause, a position slider, the time, speed and download, and a compact row for lists. One plays at a time.
- [Avatar](/mojaui/components/avatar.md): A round picture of a person, with initials that show when there is no picture or it fails to load.
- [Badge](/mojaui/components/badge.md): A small label in ten variants, which becomes a link with navigate, patch or href.
- [Bar List](/mojaui/components/bar_list.md): A ranked list of horizontal bars with the value and the share of each row, open by default.
- [Breadcrumb](/mojaui/components/breadcrumb.md): The path to the current page: links, separators, an ellipsis for hidden levels and the current page.
- [Bubble](/mojaui/components/bubble.md): The coloured box a chat message is written on, with variants and reactions.
- [Button](/mojaui/components/button.md): A button, or a link that looks like one, in six variants and eight sizes, with a loading state and labels that report back.
- [Button Group](/mojaui/components/button_group.md): Buttons, inputs and text joined into one control, horizontal or vertical, with merged borders and corners.
- [Calendar](/mojaui/components/calendar.md): A month grid to choose a date, several dates or a range from.
- [Card](/mojaui/components/card.md): A bordered surface with a header, title, description, action, content and footer.
- [Carousel](/mojaui/components/carousel.md): Slides that scroll and snap, with previous and next buttons, in a row or a column, that can go round and move by themselves.
- [Cascader](/mojaui/components/cascader.md): A choice through several levels, such as a region, a district and a ward, with a way back and a search through all of them.
- [Cell Chart](/mojaui/components/cell_chart.md): Very small charts for the cells of a table: a line, a bar with a target, a ring, a change, a score and a heat.
- [Chart](/mojaui/components/chart.md): An interactive chart drawn by Apache ECharts and themed with the chart tokens. Optional: the host adds echarts.
- [Checkbox](/mojaui/components/checkbox.md): A native checkbox in shadcn's box, with the form field's id, name, state and error state.
- [Code Block](/mojaui/components/code_block.md): A block of code with a title and buttons, line numbers, marked and changed lines, a button for the rest, text that streams in, and colours made on the server.
- [Collapsible](/mojaui/components/collapsible.md): A section that one trigger shows and hides, on a native details element.
- [Color Picker](/mojaui/components/color_picker.md): A field for a colour: an area and sliders to drag, a text field in four formats, swatches and the browser's eyedropper.
- [Combobox](/mojaui/components/combobox.md): A searchable list of options, opened from a button or typed into directly, filtered in the browser or searched on the server.
- [Command](/mojaui/components/command.md): A search field over a list of commands, filtered while typing; inline or in a dialog as a command palette.
- [Context Menu](/mojaui/components/context_menu.md): A menu that opens at the pointer on a right-click or a long press, or from the keyboard, with checkbox items, radio items, sub-menus and shortcuts.
- [Copy Button](/mojaui/components/copy_button.md): A button that copies a text, turns its icon into a tick and says that it did.
- [Data List](/mojaui/components/data_list.md): A stacked list of records for a narrow screen, with a title, a value, pairs of facts and a footer.
- [Data Table](/mojaui/components/data_table.md): A table with sorting, selection, bulk actions and pages, which becomes cards on a narrow screen.
- [Date Input](/mojaui/components/date_input.md): A date typed by its parts, day first, with a calendar beside it when wanted.
- [Date Picker](/mojaui/components/date_picker.md): A field that opens a calendar in a popup to choose a date, a range of dates or a date and time.
- [Date Range Filter](/mojaui/components/date_range_filter.md): A preset select with from and to date pickers for a custom range, in one toolbar row.
- [Dialog](/mojaui/components/dialog.md): A window over the page for a focused task, such as a short form, that keeps its content live while it is open.
- [Drawer](/mojaui/components/drawer.md): A sheet that slides in from an edge of the screen, can be dragged away, rests at the heights you choose, and keeps its content live while it is open.
- [Dropdown Menu](/mojaui/components/dropdown_menu.md): A menu of actions opened from a button, with labels, groups, separators, shortcuts, links and destructive items.
- [Dropdown Menu Extras](/mojaui/components/dropdown_menu_extras.md): Checkbox items, radio items and sub-menus for the dropdown menu, with the server able to set what is checked.
- [Emoji Picker](/mojaui/components/emoji_picker.md): All emoji with search, groups, skin tones and your own pictures, a button that opens them, and reactions with their counts.
- [Empty](/mojaui/components/empty.md): What to show when a list or a page has nothing in it yet: an icon, a title, a line of text and an action.
- [Event Calendar](/mojaui/components/event_calendar.md): Events in a month, a week, a day, a list or lanes, which a person can choose, move, stretch and draw.
- [Field](/mojaui/components/field.md): A form control with its label, description and error text, wired with for, aria-describedby and aria-invalid.
- [File Type](/mojaui/components/file_type.md): An icon for a kind of file, found from its name or its MIME type, in the colours of the theme.
- [File Upload](/mojaui/components/file_upload.md): A drop area and button for a LiveView upload, listing the files with progress, cancel, retry, sizes, refusals and picture previews.
- [Filter Builder](/mojaui/components/filter_builder.md): Filters that a person puts together from a field, an operator and a value, shown as chips and sent as plain data.
- [Filter Chip](/mojaui/components/filter_chip.md): A button that shows one filter and its value, and the list of filters in force as removable chips.
- [Form](/mojaui/components/form.md): How Phoenix forms, field and the form controls work together, with validation and translations.
- [Funnel Chart](/mojaui/components/funnel_chart.md): A funnel of stages that taper into each other, drawn on the server, with a hidden table for screen readers.
- [Gantt](/mojaui/components/gantt.md): A plan on a time line: tasks and their parts, progress, milestones, what waits for what, and planned against real dates.
- [Hold Button](/mojaui/components/hold_button.md): A button that acts only after it has been held, for something that is hard to undo.
- [Hover Card](/mojaui/components/hover_card.md): A preview of what a link leads to, shown on hover and keyboard focus after a short delay.
- [Icon](/mojaui/components/icon.md): An inline Lucide icon for the names the library itself uses, or a host icon class such as hero-x-mark.
- [Icon Tile](/mojaui/components/icon_tile.md): A small square that gives an icon the same size and surface in rows, cards and empty states.
- [Image Cropper](/mojaui/components/image_cropper.md): A picture that is cut to size before it is uploaded: moved, zoomed, straightened, turned and flipped behind a frame.
- [Input](/mojaui/components/input.md): A single-line text field in shadcn's box, with the form field's id, name, value and error state.
- [Input Group](/mojaui/components/input_group.md): A text field with icons, text or buttons inside its border, built on input, textarea and button.
- [Input OTP](/mojaui/components/input_otp.md): A one-time code field: one real input drawn as a row of slots, with groups, paste of a whole code and a completion event.
- [Item](/mojaui/components/item.md): A flexible row with media, a title, a description and actions, which can be a link.
- [Kanban](/mojaui/components/kanban.md): A board of columns whose cards a person moves within a column and to another one.
- [Kbd](/mojaui/components/kbd.md): A key on the keyboard, alone or in a combination, as written in a hint or a menu.
- [Label](/mojaui/components/label.md): The text that names a form control, dimmed next to a disabled one.
- [List State](/mojaui/components/list_state.md): The three states of a list without rows: nothing to show, failed to load with a retry, and loading.
- [Marker](/mojaui/components/marker.md): A separator inside a chat: a date, a status line, an icon row.
- [Menubar](/mojaui/components/menubar.md): A bar of menus, as in a desktop application, with one tab stop, arrow keys between menus, shortcuts, checkbox and radio items and sub-menus.
- [Message](/mojaui/components/message.md): One turn in a conversation: an optional avatar, header, bubble and footer.
- [Message Scroller](/mojaui/components/message_scroller.md): A scrollable list of messages that follows the newest one, keeps its place when older messages land on top, and offers a jump-to-end button.
- [Meter](/mojaui/components/meter.md): A gauge for a level inside a known range, such as lines in use or storage used, with warning and limit states.
- [Native Select](/mojaui/components/native_select.md): The browser's own select in shadcn's box, with a Lucide chevron and the form field's id, name, value and error state.
- [Navigation Menu](/mojaui/components/navigation_menu.md): A row of site links grouped into panels that open from buttons, with the current page marked by the server, an optional shared viewport, and the disclosure navigation keys.
- [Number Input](/mojaui/components/number_input.md): A number field with a button to step down and one to step up, bounded by min and max, with the arrow and page keys.
- [Pagination](/mojaui/components/pagination.md): Links to the pages of a list, with previous, next, the current page and an ellipsis.
- [Panel](/mojaui/components/panel.md): A page section with a header, body and footer, boxed or open, with a band, a facts list and a muted frame.
- [Password Input](/mojaui/components/password_input.md): A password field with show and hide, a Caps Lock notice and an optional strength line whose level the server gives.
- [Phone Input](/mojaui/components/phone_input.md): A phone number with a searchable country list, shown in groups and sent in the international E.164 form.
- [Popover](/mojaui/components/popover.md): Rich content in a box beside its trigger, opened with a press, that keeps its content live while it is open.
- [Progress](/mojaui/components/progress.md): A bar that shows how far a task has got, or that it is working when its length is not known.
- [Questionnaire](/mojaui/components/questionnaire.md): A short series of questions, asked one step at a time, with one answer, several answers or free text.
- [Radio Group](/mojaui/components/radio_group.md): A group of native radio buttons in shadcn's shape, with the form field's id, name, chosen value and error state.
- [Rating](/mojaui/components/rating.md): A row of stars to give a rating with native radios and a clear button, or to show one in half stars.
- [Resizable](/mojaui/components/resizable.md): Panels that the person resizes with a drag or the arrow keys, side by side or stacked.
- [Rich Text](/mojaui/components/rich_text.md): A text editor with headings, lists, links, pictures, tables, a / menu and mentions, and the part that shows what was written.
- [Scheduler](/mojaui/components/scheduler.md): A planning board: people, rooms or vehicles in rows and time across, with bookings to move, stretch and draw, and jobs that wait to be planned.
- [Scroll Area](/mojaui/components/scroll_area.md): A region that scrolls its content, keyboard-focusable and named, with a thin scrollbar in the theme colours.
- [Scroll Spy](/mojaui/components/scroll_spy.md): A list of links to the sections of a page that marks the one in view, with a mark that slides.
- [Segmented](/mojaui/components/segmented.md): Choices on a muted track as links or buttons, a group of range buttons, and a pulsing live dot.
- [Select](/mojaui/components/select.md): A button that opens a list of options to choose one from.
- [Separator](/mojaui/components/separator.md): A thin horizontal or vertical line that divides content, decorative unless you say it carries meaning.
- [Sheet](/mojaui/components/sheet.md): A panel that slides over the page from one of its edges and keeps its content live while it is open.
- [Sidebar](/mojaui/components/sidebar.md): An app's side navigation, with groups, counts and the current page, that collapses to an icon rail or off the page, keeps its state in a cookie, and becomes a sheet on phones.
- [Signature Pad](/mojaui/components/signature_pad.md): A field that is signed with a finger, a pen or the mouse, or by typing a name, and sent as an SVG path or a PNG.
- [Skeleton](/mojaui/components/skeleton.md): A pulsing placeholder that holds the place of content that is still loading.
- [Slider](/mojaui/components/slider.md): A slider for one number, or two or more, flat or upright, on native range inputs that a form reads.
- [Sonner](/mojaui/components/sonner.md): Toasts: short notices in a corner of the screen from the flash or from push_event, which hide by themselves.
- [Sortable](/mojaui/components/sortable.md): Rows, tiles or nested items that a person puts in another order, by pointer, touch or keys.
- [Spinner](/mojaui/components/spinner.md): A spinning ring that says something is loading, read out as a status with a translated label.
- [Spreadsheet](/mojaui/components/spreadsheet.md): A grid of cells to type, copy, paste, fill and undo in, as in a spreadsheet.
- [Stat](/mojaui/components/stat.md): A figure with a label, a change, a note and a small inline graph, open by default and framed on request.
- [Stepper](/mojaui/components/stepper.md): The numbered steps of a longer task, across or down, showing what is done, where the person is and what needs attention.
- [Swap](/mojaui/components/swap.md): One of several contents in one place, with a small movement when it changes.
- [Switch](/mojaui/components/switch.md): A native switch (a checkbox with role switch) in shadcn's box, with the form field's id, name, state and error state.
- [Table](/mojaui/components/table.md): A plain table in shadcn's parts: header, body, footer, rows, heads, cells and a caption.
- [Tabs](/mojaui/components/tabs.md): Panels of content in one place, shown one at a time by a row of tabs, with panels the server keeps patching; and links in the same shape for tabs that change the URL.
- [Tags Input](/mojaui/components/tags_input.md): A field for a list of tags: add with Enter, a comma or a pasted list, remove with a button or Backspace, with a limit and server suggestions.
- [Textarea](/mojaui/components/textarea.md): A multi-line text field in shadcn's box, with the form field's id, name, value and error state.
- [Time Chart](/mojaui/components/time_chart.md): A stacked-column chart over time drawn on the server, with a limit line and a hidden table for screen readers.
- [Time Input](/mojaui/components/time_input.md): A time typed by its parts, on a 24 or 12 hour clock, with a minute step, a lowest and a highest time.
- [Timeline](/mojaui/components/timeline.md): Events in order of time, grouped by day, each with an icon or an avatar, a time and text; works with a stream.
- [Toggle](/mojaui/components/toggle.md): A two-state button with aria-pressed, in two variants and three sizes.
- [Toggle Group](/mojaui/components/toggle_group.md): A row of toggle buttons that share one value, single or multiple, with optional icons.
- [Toolbar](/mojaui/components/toolbar.md): A one-row filter form with a search field, range buttons, actions and a window for the filters that do not fit.
- [Tooltip](/mojaui/components/tooltip.md): A short hint on hover and keyboard focus that names or describes a control, with an arrow.
- [Trace](/mojaui/components/trace.md): A nested, collapsible list of steps with their status and duration, such as what an assistant did.
- [Tree](/mojaui/components/tree.md): A nested list whose branches open and close, with one choice, several with their parents, or links, and children sent by the server.
- [Typography](/mojaui/components/typography.md): Styled text for an article: four headings, a paragraph, a quote, a list, inline code and small text styles.

## AI

- [Chain of Thought](/mojaui/components/chain_of_thought.md): One line that sums up what an assistant did, and opens to the steps behind it.
- [Chat](/mojaui/components/chat.md): A conversation with an assistant whose answers stream in from the server, with a stop button.
- [Checkpoint](/mojaui/components/checkpoint.md): A point in a conversation that a person can go back to.
- [Confirmation](/mojaui/components/confirmation.md): Asks a person to allow or refuse something before an assistant does it.
- [Context](/mojaui/components/context.md): Shows how much of what an assistant can keep in mind is used.
- [File Tree](/mojaui/components/file_tree.md): The files an assistant changed, as folders, with the chosen one beside them.
- [Inline Citation](/mojaui/components/inline_citation.md): A number in the text that shows the source of a sentence.
- [Model Selector](/mojaui/components/model_selector.md): Menus to choose the model that answers and how hard it thinks.
- [Plan](/mojaui/components/plan.md): The steps an assistant means to take, and how far it has come.
- [Prompt Input](/mojaui/components/prompt_input.md): A field for writing to an assistant: Enter sends, it grows with the text, and the send button stops the answer.
- [Queue](/mojaui/components/queue.md): What an assistant still has to do and what is done, as two lists that fold.
- [Reasoning](/mojaui/components/reasoning.md): What an assistant thinks before it answers: open while it comes, folded after.
- [Sources](/mojaui/components/sources.md): The pages an assistant used for an answer.
- [Stack Trace](/mojaui/components/stack_trace.md): An error with the places in the code that led to it.
- [Subagent](/mojaui/components/subagent.md): The work of a helper that an assistant called, with its steps and what it found.
- [Suggestion](/mojaui/components/suggestion.md): Short texts a person can send to an assistant with one press.
- [Task](/mojaui/components/task.md): What an assistant is working on, step by step, with the files it touched.
- [Terminal](/mojaui/components/terminal.md): A command an assistant runs, with its output as it comes.
- [Test Results](/mojaui/components/test_results.md): A run of tests, by file and by test, with the message of each failure.
- [Tool](/mojaui/components/tool.md): A call to a tool, from the moment it starts to its result or its failure.

## Blocks

- [App Inbox](/mojaui/components/app_inbox.md): An inbox: folders, a list of messages, and the open one beside it to read and answer.
- [App Settings](/mojaui/components/app_settings.md): A settings page: its sections at the side, rows with one control each, and a bar to save.
- [App Welcome](/mojaui/components/app_welcome.md): The first page of a new account: a few steps, how far the person is, and where to find help.
- [Dashboard Full](/mojaui/components/dashboard_full.md): A whole dashboard: figures with their change, a chart with a choice of time, and a table to work in.
- [Dashboard Simple](/mojaui/components/dashboard_simple.md): A dashboard with figures, a chart over time, a searchable table and a short list, beside a sidebar.
- [Sidebar Both](/mojaui/components/sidebar_both.md): An app's page between a menu of pages and a day planner: a calendar and what is on that day.
- [Sidebar Calendar](/mojaui/components/sidebar_calendar.md): An app's page with a calendar and lists to tick in the sidebar, showing the chosen day.
- [Sidebar Columns](/mojaui/components/sidebar_columns.md): An app's page with a sidebar of two columns: the sections, and the list of the chosen one.
- [Sidebar Dialog](/mojaui/components/sidebar_dialog.md): A window of settings with a sidebar of sections inside it.
- [Sidebar Dropdown](/mojaui/components/sidebar_dropdown.md): An app's page with a short sidebar whose sections open as menus beside it.
- [Sidebar End](/mojaui/components/sidebar_end.md): An app's page between the main menu and a second sidebar with the details of what is open.
- [Sidebar Files](/mojaui/components/sidebar_files.md): An app's page with a tree of files in the sidebar, and a list of what changed.
- [Sidebar Floating](/mojaui/components/sidebar_floating.md): An app's page with a sidebar that floats beside it in a bordered panel.
- [Sidebar Grouped](/mojaui/components/sidebar_grouped.md): An app's page with a sidebar whose groups open and close, with counts.
- [Sidebar Icons](/mojaui/components/sidebar_icons.md): An app's page with a sidebar that collapses to a rail of icons with tooltips.
- [Sidebar Raised](/mojaui/components/sidebar_raised.md): An app's page raised as a sheet of paper on the sidebar's ground, with help at the bottom.
- [Sidebar Simple](/mojaui/components/sidebar_simple.md): An app's page with a sidebar, a header with a breadcrumb and an account menu.
- [Sidebar Submenus](/mojaui/components/sidebar_submenus.md): An app's page with a sidebar of two levels, and a search over it.
- [Sidebar Teams](/mojaui/components/sidebar_teams.md): An app's page with a sidebar for several teams: a team switcher, two levels, projects and an account menu.
- [Sidebar Topbar](/mojaui/components/sidebar_topbar.md): An app's page with one bar across the top, and the sidebar and the page under it.
- [Sign In Card](/mojaui/components/sign_in_card.md): A sign-in form and a picture together in one wide card, on a quiet page.
- [Sign In Code](/mojaui/components/sign_in_code.md): A page of its own for a one-time code, with where it went and a way to get another.
- [Sign In Email](/mojaui/components/sign_in_email.md): A sign-in form that asks for an email only, then says where to look for the link.
- [Sign In Muted](/mojaui/components/sign_in_muted.md): A sign-in form in a card on a quiet page, with the other ways in first.
- [Sign In Reset](/mojaui/components/sign_in_reset.md): A forgotten password from start to end: ask for a link, choose a new password, done.
- [Sign In Simple](/mojaui/components/sign_in_simple.md): A sign-in form in one narrow column, with a second step for a one-time code, errors and other ways in.
- [Sign In Split](/mojaui/components/sign_in_split.md): A sign-in form beside a picture or a message, in one column where the space is narrow.
- [Sign Up Card](/mojaui/components/sign_up_card.md): A form that makes an account and a picture together in one wide card.
- [Sign Up Email](/mojaui/components/sign_up_email.md): A form that starts an account with an email only, then says where to look for the link.
- [Sign Up Muted](/mojaui/components/sign_up_muted.md): A form that makes an account, in a card on a quiet page.
- [Sign Up Simple](/mojaui/components/sign_up_simple.md): A form that makes an account: name, email, password and terms, with errors and other ways in.
- [Sign Up Split](/mojaui/components/sign_up_split.md): A form that makes an account beside a picture or a message.

## Guides

- [Go and htmx](/mojaui/docs/go.md): All the components of this site for a Go server, with templ and htmx in the place of LiveView.
- [Dark mode](/mojaui/docs/dark-mode.md): Every component has a dark look. You decide when it applies.
- [Right to left](/mojaui/docs/rtl.md): Arabic, Hebrew, Persian and Urdu are read from right to left, and the page is laid out that way too. The components follow the `dir` attribute. You set it once.
- [Languages](/mojaui/docs/languages.md): Every word a component says by itself goes through Gettext: "Close", "Loading", "Page 2 of 5", and what only a screen reader hears. mojaui ships them in English and Kiswahili. Other languages are yours to add.
- [Forms](/mojaui/docs/forms.md): A form in mojaui is a Phoenix form. Phoenix has `<.form>`, `to_form/2`, the params and the validation. mojaui has the controls, and ties each one to its label, its help text and its error.
- [Data table](/mojaui/docs/data-table.md): This guide builds one screen in steps: a plain list of orders, then sorting, pages, filters, a selection with an action, and an address that can be shared. Stop at the step that is enough for you.
- [Charts](/mojaui/docs/charts.md): There are two ways. Small charts are drawn by the server in plain HTML. Larger ones, with a tooltip that follows the pointer, are drawn in the browser by Apache ECharts.
- [JavaScript and hooks](/mojaui/docs/javascript.md): Most components send no JavaScript at all. This page is about the rest: where the scripts come from, how the server and the browser speak, and how to join in with your own hook.
- [Testing](/mojaui/docs/testing.md): Test screens with mojaui as any LiveView. Two things are different: `form/3` does not see the widgets, and what happens only in the browser needs a browser. The package has helpers for the first.
- [Accessibility](/mojaui/docs/accessibility.md): The components follow the patterns of the W3C's ARIA Authoring Practices, and their page says which one and lists the keys. That is half of an accessible screen. The other half is yours, and this page says what it is.
- [Browser support](/mojaui/docs/browser-support.md)
- [Updating](/mojaui/docs/updating.md): There are two things to update: the package, and your copies. They move apart on purpose. The package can be new while a component stays as you like it.
- [Questions and answers](/mojaui/docs/faq.md)

## Charts

- [Area charts](/mojaui/charts/area.md)
- [Bar charts](/mojaui/charts/bar.md)
- [Line charts](/mojaui/charts/line.md)
- [Mixed charts](/mojaui/charts/composed.md)
- [Pie charts](/mojaui/charts/pie.md)
- [Radar charts](/mojaui/charts/radar.md)
- [Radial charts](/mojaui/charts/radial.md)
- [Heatmaps](/mojaui/charts/heatmap.md)
- [Flow charts](/mojaui/charts/sankey.md)
- [Chart looks](/mojaui/charts/looks.md)
- [Chart tooltips](/mojaui/charts/tooltip.md)
