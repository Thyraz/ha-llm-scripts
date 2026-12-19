# Hot Water Circulation

`script.llmtool_dhw_circulation` requests a timed domestic hot-water circulation
run. It takes no parameters and returns immediately. No Python Helper or
additional Home Assistant Helper is required.

## Installation contract

The installation supplies the automation that owns the pump's timed run.
Before exposing this LLM Tool Script to Assist:

1. Copy `custom_llm_tools/llm_scripts/dhw_circulation.yaml` into the existing
   included script directory and reload scripts.
2. Add this trigger to the existing timed circulation automation:

   ```yaml
   - alias: Warmwasserzirkulation über Sprache anfordern
     trigger: event
     event_type: llmtool_dhw_circulation_request
     id: voice
   ```

3. Route `voice` through the same start/extend conditions and action sequence as
   the wall button. For an existing button trigger ID `button`, those trigger
   conditions accept `[button, voice]`. Update every button-only gate,
   including any gate that skips the daily-run check for button requests.
4. Keep duration, shutdown, manual-setting priority, and restart recovery in
   that automation. The LLM Tool Script emits no direct pump command and does
   not call `automation.trigger`, which provides no wall-button trigger context.
5. Validate both configurations, then expose only
   `script.llmtool_dhw_circulation` to Assist. Optional spoken aliases include
   `Warmwasserzirkulation starten` and `Zirkulation starten`.

The event name is a new installation contract, not a built-in Home Assistant
event. The script does not check whether a listener is installed or enabled.
A submitted request cannot start circulation without the configured listener.

## Response

```yaml
success: true
answer: Timed hot-water circulation requested.
data:
  request_status: submitted
meta:
  tool: llmtool_dhw_circulation
```

The response confirms submission, not pump activation or completion. It must not
be presented as evidence that water is already warm. Device actions and their
confirmation belong to the timed automation's trace.

## Validation

- Validate the script actions with Home Assistant's configuration validator.
- Confirm the automation has the event trigger and every required `voice`
  condition before exposing the tool.
- With device testing authorized, verify start, automatic shutdown, repeated
  requests, and preservation of manual settings through the automation trace.
- A repeated request must extend the same timed run, including one initially
  started by a wall button or the daily minimum-run check.
