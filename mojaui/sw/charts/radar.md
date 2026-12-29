# Chati za rada

## Rada

```elixir
defmodule MyAppWeb.ChartRadarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada kwenye duara

```elixir
defmodule MyAppWeb.ChartRadarCircle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            shape: "circle",
            radius: "78%"
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada kwenye duara zenye rangi

```elixir
defmodule MyAppWeb.ChartRadarCircleFilled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            shape: "circle",
            radius: "78%",
            splitArea: %{show: true, areaStyle: %{color: ["var(--muted)", "var(--card)"]}}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada kwenye duara pekee

```elixir
defmodule MyAppWeb.ChartRadarCirclePlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            shape: "circle",
            radius: "78%",
            axisLine: %{show: false}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye vitone

```elixir
defmodule MyAppWeb.ChartRadarDots do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "circle",
                  symbolSize: 8,
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye gridi yenye rangi

```elixir
defmodule MyAppWeb.ChartRadarFilled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "78%",
            splitArea: %{show: true, areaStyle: %{color: ["var(--muted)", "var(--card)"]}}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye mng'ao

```elixir
defmodule MyAppWeb.ChartRadarGlow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 92, 60, 65]
    staff = [74, 88, 55, 93, 80]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "58%",
            center: ["50%", "46%"]
          },
          series: [
            %{
              type: "radar",
              data: [
                %{name: "Assistant", value: assistant},
                %{name: "Staff", value: staff}
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-72"
            fill="outline"
            dots="diamond"
            glow
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye ufunguo

```elixir
defmodule MyAppWeb.ChartRadarLegend do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "70%",
            center: ["50%", "47%"]
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye mistari pekee

```elixir
defmodule MyAppWeb.ChartRadarLines do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  lineStyle: %{width: 2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  lineStyle: %{width: 2}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye mfululizo miwili

```elixir
defmodule MyAppWeb.ChartRadarMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye namba

```elixir
defmodule MyAppWeb.ChartRadarNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator:
              Enum.zip_with(skills, assistant, fn skill, mark ->
                %{name: "#{skill}\n#{mark}", max: 100}
              end),
            radius: "66%",
            axisName: %{color: "var(--foreground)", lineHeight: 16}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks for the assistant, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye michoro

```elixir
defmodule MyAppWeb.ChartRadarPatterns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 92, 60, 65]
    staff = [74, 88, 55, 93, 80]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "58%",
            center: ["50%", "46%"]
          },
          # One series for each shape, so each has a fill of its own.
          series: [
            %{
              type: "radar",
              fill: "hatched",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  itemStyle: %{color: "var(--chart-1)"}
                }
              ]
            },
            %{
              type: "radar",
              fill: "dots",
              data: [
                %{
                  name: "Staff",
                  value: staff,
                  itemStyle: %{color: "var(--chart-2)"}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-72"
            dots="none"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada isiyo na gridi

```elixir
defmodule MyAppWeb.ChartRadarPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "78%",
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Rada yenye kipimo

```elixir
defmodule MyAppWeb.ChartRadarScale do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            splitNumber: 4,
            indicator:
              Enum.with_index(skills, fn skill, i ->
                %{
                  name: skill,
                  max: 100,
                  axisLabel: %{show: i == 0, color: "var(--foreground)", fontSize: 10}
                }
              end),
            radius: "78%"
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
