# How Tool Calling Works

This guide explains how CAAL discovers, understands, and executes n8n workflows as voice-callable tools.

## Overview

CAAL transforms n8n workflows into LLM tools via the Model Context Protocol (MCP). Any n8n workflow with a webhook trigger and MCP enabled becomes a tool the voice assistant can call.

## The Complete Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        Voice Request                            │
│                   "What's the weather?"                         │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       1. Tool Discovery                         │
│                                                                 │
│  On startup (or /reload-tools):                                 │
│  • CAAL calls n8n's MCP server                                  │
│  • search_workflows → list of MCP-enabled workflows             │
│  • get_workflow_details → extracts webhook node notes           │
│  • Creates tool definitions for LLM                             │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    2. LLM Sees Tool                             │
│                                                                 │
│  Tool Name: weather_get_forecast                                │
│                                                                 │
│  Description (from webhook notes):                              │
│  "Get current weather for a location.                           │
│                                                                 │
│   Parameters:                                                   │
│   - location (required): City name or zip code                  │
│   - units (optional): metric or imperial, defaults to imperial" │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   3. LLM Decides to Call Tool                   │
│                                                                 │
│  User said: "What's the weather in Seattle?"                    │
│  LLM extracts: location = "Seattle"                             │
│  LLM decides to call: weather_get_forecast({"location": "Seattle"}) │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      4. CAAL Executes Tool                      │
│                                                                 │
│  POST http://n8n:5678/webhook/weather_get_forecast             │
│  Content-Type: application/json                                │
│  Body: {"location": "Seattle"}                                 │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   5. n8n Workflow Executes                      │
│                                                                 │
│  Webhook → HTTP Request (weather API) → Code (format) → Respond │
│                                                                 │
│  Returns: {                                                     │
│    "message": "Seattle is 52 degrees and cloudy",               │
│    "weather": {"temp": 52, "condition": "cloudy"}               │
│  }                                                              │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    6. CAAL Speaks Response                      │
│                                                                 │
│  • Reads the "message" field aloud                              │
│  • Caches the "weather" data for follow-up questions            │
│                                                                 │
│  Voice Output: "Seattle is 52 degrees and cloudy"               │
└─────────────────────────────────────────────────────────────────┘
```

## Key Question: How Does CAAL Know What Parameters to Send?

**Answer: The webhook node's `notes` field.**

This is the critical piece that makes everything work. The webhook node's notes become the tool description the LLM sees.

### Example Webhook Notes

```
Get current weather for a location.

Parameters:
- location (required): City name or zip code
- units (optional): "metric" or "imperial", defaults to imperial

Returns current temperature and conditions.
```

### What the LLM Sees

When CAAL discovers this workflow, it creates a tool definition:

```json
{
  "name": "weather_get_forecast",
  "description": "Get current weather for a location.\n\nParameters:\n- location (required): City name or zip code\n- units (optional): \"metric\" or \"imperial\", defaults to imperial\n\nReturns current temperature and conditions.",
  "parameters": {
    "type": "object",
    "properties": {
      "location": {"type": "string"},
      "units": {"type": "string"}
    },
    "required": ["location"]
  }
}
```

The LLM reads this description and learns:
- What the tool does
- What parameters it accepts
- Which parameters are required
- What format to use

When the user says "What's the weather in Seattle in celsius?", the LLM:
1. Identifies "Seattle" maps to `location` parameter
2. Identifies "celsius" means `units: "metric"`
3. Calls the tool with `{"location": "Seattle", "units": "metric"}`

## Response Format

Workflows **must** return both a voice message and structured data:

```javascript
return {
  message: "Brief voice response here",  // Spoken aloud
  data: [...]  // Enables follow-up questions
};
```

### Why Both?

- **`message`** - Read aloud by the voice assistant
- **`data`** - Cached in conversation context for follow-up questions

### Example

```javascript
return {
  message: "Bills 20, Browns 10. Seahawks beat Rams 38-37.",
  games: [
    { away: "BUF", awayScore: 20, home: "CLE", homeScore: 10, status: "live" },
    { away: "SEA", awayScore: 38, home: "LAR", homeScore: 37, status: "final" }
  ]
};
```

Now if the user asks "What about the Cowboys game?", the LLM can check the cached `games` array without re-calling the tool.

**Never return just `{ message: "..." }` - always include the data.**

## Tool Discovery Process

### When CAAL Starts

1. **Connect to n8n MCP Server**
   - Configured in CAAL settings: n8n URL + MCP token
   - MCP protocol allows programmatic workflow discovery

2. **Search for MCP-Enabled Workflows**
   ```python
   workflows = await mcp_client.call_tool("search_workflows", {})
   ```
   - Returns list of workflows with `settings.availableInMCP: true`

3. **Get Workflow Details**
   ```python
   for workflow in workflows:
       details = await mcp_client.call_tool("get_workflow_details", {
           "workflowId": workflow.id
       })
   ```
   - Extracts webhook node
   - Reads webhook path (becomes tool name)
   - Reads webhook notes (becomes tool description)

4. **Register with LLM**
   - Each workflow becomes a callable tool
   - LLM sees tool name + description
   - LLM can now decide when to call it

### Reload Tools

To refresh tool cache after creating/modifying workflows:

```bash
curl -X POST http://localhost:8889/reload-tools
```

Or say "reload tools" to the voice assistant.

## Workflow Naming Convention

Pattern: `service_action_object` (snake_case)

| Workflow Name | Webhook Path | Tool Name (LLM sees) |
|---------------|--------------|----------------------|
| `weather_get_forecast` | `/webhook/weather_get_forecast` | `weather_get_forecast` |
| `calendar_get_events` | `/webhook/calendar_get_events` | `calendar_get_events` |
| `radarr_search_movies` | `/webhook/radarr_search_movies` | `radarr_search_movies` |
| `espn_get_nfl_scores` | `/webhook/espn_get_nfl_scores` | `espn_get_nfl_scores` |

**Important:** The workflow name must match the webhook path exactly.

## Creating a Voice-Callable Workflow

### Step 1: Webhook Trigger

1. Add **Webhook** node as trigger
2. Set **HTTP Method** to `POST` (required!)
3. Set **Path** to your workflow name (e.g., `weather_get_forecast`)
4. Set **Response Mode** to "Using 'Respond to Webhook' Node"

### Step 2: Add Tool Description

In the webhook node's **Notes** field:

```
Get current weather for a location.

Parameters:
- location (required): City name or zip code
- units (optional): "metric" or "imperial", defaults to imperial

Returns current temperature and conditions.
```

**This is how CAAL knows what your tool does and what parameters to send.**

### Step 3: Build Logic

Add nodes to:
1. Call external APIs (HTTP Request node)
2. Process/filter data (Code node)
3. Format response for voice (Code node)

### Step 4: Format Response

In your final Code node:

```javascript
const data = $input.item.json;

// Format for voice - keep it brief and natural
const message = `${data.location} is ${data.temp} degrees and ${data.condition}`;

return {
  message: message,
  weather: {
    location: data.location,
    temp: data.temp,
    condition: data.condition
  }
};
```

### Step 5: Respond to Webhook

Add a **Respond to Webhook** node at the end.

### Step 6: Enable MCP

1. Go to **Workflow Settings** (gear icon)
2. Enable **"Available in MCP"**
3. Save and activate the workflow

## Voice Output Guidelines

All responses are read aloud. Follow these rules:

| Do | Don't |
|----|-------|
| Brief and conversational | Long detailed explanations |
| Plain text | Markdown, JSON, symbols |
| Natural language | Technical formats |
| Short names ("Falcons") | Full names ("Atlanta Falcons") |
| Limit lists (3-5 items) | Long enumerated lists |

**Good:** "Falcons 29, Bucs 28. Seahawks 16, Bears 7."

**Bad:** "Game 1: Atlanta Falcons versus Tampa Bay Buccaneers, final score 29 to 28..."

## Common Patterns

### Pattern 1: Simple API Query
```
Webhook → HTTP Request → Code (format) → Respond
```

### Pattern 2: Multi-Step Processing
```
Webhook → HTTP Request → Code (filter) → HTTP Request 2 → Code (format) → Respond
```

### Pattern 3: Async/Long-Running

For tasks taking >5 seconds, respond immediately then announce when done:

```
Webhook → Respond ("On it, I'll let you know")
    ↓
 [Long work]
    ↓
 HTTP Request → POST http://caal:8889/announce
```

The announce call:
```json
{
  "method": "POST",
  "url": "http://caal-agent:8889/announce",
  "body": {"message": "Your task is complete."}
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Tool not appearing | Check workflow is active and "Available in MCP" is enabled |
| Wrong parameters | Update webhook node notes with clear parameter docs |
| Empty response | Ensure Code node returns `{message: "...", data: ...}` |
| Webhook 404 | Verify workflow name matches webhook path exactly |
| Timeout | Use async pattern for long-running tasks |
| LLM doesn't call tool | Make webhook notes clearer, add example phrases |

## Further Reading

- [N8N-WORKFLOWS.md](https://github.com/CoreWorxLab/caal/blob/main/docs/N8N-WORKFLOWS.md) - Complete workflow integration guide
- [n8n-workflows/](https://github.com/CoreWorxLab/caal/tree/main/n8n-workflows) - Example workflows
- [caal-tools](https://github.com/CoreWorxLab/caal-tools) - Browse community-contributed tools
- [Contributing Guide](https://github.com/CoreWorxLab/caal-tools/blob/main/CONTRIBUTING.md) - Submit your tools
