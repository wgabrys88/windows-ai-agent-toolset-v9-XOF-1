# TECHNICAL ANALYSIS REPORT: THREE-BODY HIERARCHY AGENT SYSTEM

## SYSTEM CLASSIFICATION
**Type:** Vision-Language Model Driven Desktop Automation Agent  
**Architecture:** Hierarchical Three-Tier Command Structure  
**Communication:** Stateless HTTP API (OpenAI /chat/completions)  
**Environment:** Windows 11 Pro, Python 3.12.10, LM Studio 0.3.39  
**Model:** Qwen3-VL-4B-Instruct (4B parameter vision-language model)  
**Operational Context:** Single 1080p display @ 125% DPI scaling

---

## ARCHITECTURAL OVERVIEW

### Three-Body Hierarchy Design Pattern

The system implements a military command structure with three distinct personas operating at different temporal and strategic scales:

```
STRATEGIST (General) 
    ↓ [Once: Doctrine Generation]
TACTICIAN (Field Commander)
    ↓ [Every N turns: Phase Management]
EXECUTOR (Operative)
    ↓ [Every turn: Action Execution]
```

**Invocation Schedule:**
- **Strategist**: Turn 0 only (strategic planning)
- **Tactician**: Turn 1, then every `TACTICIAN_INTERVAL` (5) turns, plus loop-detection triggers
- **Executor**: Every turn after initialization

---

## COMPONENT BREAKDOWN

### 1. STRATEGIST (General Persona)

**Function:** Strategic mission analysis and doctrine generation

**Input:**
- User mission description (text)
- Initial screenshot (PNG, base64-encoded)

**Output:** Structured 6-section doctrine:
1. Mission restatement (operational interpretation)
2. Phase 1: Reconnaissance objectives
3. Intermediate phase options (4-7 conditional execution paths)
4. Final phase: Verification criteria
5. Operational risks (context-specific hazards)
6. Field commander directives (high-level guidance)

**Model Configuration:**
- Temperature: 0.3 (deterministic strategic planning)
- Max tokens: 1200
- No tools (text-only output)

**Key Constraint:** Must produce exactly 6 sections with no conversational filler due to model's linguistic ambiguity sensitivity.

---

### 2. TACTICIAN (Field Commander Persona)

**Function:** Phase transition management and executor configuration

**Input:**
- Current screenshot (PNG, base64)
- Mission context + strategist doctrine
- Recent action history (8 actions max)
- Current phase status
- Loop warnings (if active)

**Output Modes:**
- **Passive monitoring:** Text status update (no tool calls)
- **Active intervention:** Tool calls for phase transition

**Available Tools:**
1. `spawn_executor_prompt`: Generate new executor system prompt for phase
   - Parameters: `prompt` (200-400 words), `phase` (string), `rationale` (50-100 words)
2. `update_phase_tools`: Define executor's tool subset
   - Parameters: `tool_names` (array of strings), `rationale` (50 words)

**Model Configuration:**
- Temperature: 0.4
- Max tokens: 800
- Tool choice: auto

**Critical Behavior:** When spawning new executor, MUST call both tools atomically (spawn_executor_prompt + update_phase_tools). System implements auto-heal if only one tool is called.

**Trigger Conditions:**
- Turn 1 (mandatory initialization)
- Every 5 turns (oversight)
- Loop detection (emergency intervention)

---

### 3. EXECUTOR (Operative Persona)

**Function:** Single-action execution per turn

**Input:**
- Current screenshot (PNG, base64)
- Phase-specific system prompt (from Tactician)
- Recent action history (8 actions max with loop warnings)
- Phase-filtered tool subset

**Output:** Single tool call with structured justification

**Available Action Tools:**
- `report_completion`: Mission completion signal (verification phase only)
- `click_element`: Single click at normalized coordinates
- `double_click_element`: Double click (for launching applications)
- `right_click_element`: Context menu invocation
- `drag_element`: Click-drag operation between two points
- `type_text`: Unicode text input
- `press_key`: Keyboard key/combo (VK codes or combo strings)
- `scroll_down`: Mouse wheel downward
- `scroll_up`: Mouse wheel upward

**Model Configuration:**
- Temperature: 0.5 baseline (1.5x multiplier during loop detection)
- Max tokens: 1024
- Tool choice: auto
- Single action enforcement: Only first tool call processed

**Coordinate System:**
- Normalized 0-1000 scale (independent of screen resolution)
- Origin: (0,0) = top-left, (1000,1000) = bottom-right
- Converted to physical pixels via `norm_to_px()` using actual screen dimensions

**Justification Requirements:**
- Minimum 30 words (enforced via tool parameter description)
- Must include: (1) visual observation, (2) action reasoning, (3) expected outcome

---

## STATE MANAGEMENT

### AgentState Class

**Core State Variables:**
- `task`: User mission string
- `screenshot`: Current PNG bytes
- `screen_dims`: Physical screen resolution tuple (sw, sh)
- `turn`: Current iteration counter
- `history`: Recent action records (pruned to `MAX_HISTORY_ITEMS=10`)
- `full_archive`: Complete action log (if `ENABLE_FULL_ARCHIVE=True`)

**Hierarchy State:**
- `strategist_doctrine`: Immutable strategic plan (set once)
- `tactician_prompt`: Field commander system prompt (set once)
- `current_executor_prompt`: Phase-specific operative instructions (mutable)
- `current_phase`: Normalized phase name (RECONNAISSANCE/EXECUTION/VERIFICATION)
- `current_tool_names`: Active tool subset (list of strings, not full definitions)

**Loop Recovery State:**
- `last_recovery_turn`: Turn number of last recovery action
- `last_recovery_reason`: Recovery trigger description

**State Transitions:**
- Phase transitions: Tactician → `apply_executor_updates()` → new executor configuration
- Screenshot updates: Every turn via `capture_png()` → `update_screenshot()`
- History updates: Every action via `add_history()` → `prune_history()`

---

## LOOP DETECTION & RECOVERY SYSTEM

### Detection Mechanism

**Algorithm:** Signature-based repetition analysis

**Signature Components:**
- Tool name (string)
- Position tuple (rounded to 1 decimal place)
- Label/target (string)

**Threshold:** 3 identical signatures in last 5 actions

**Implementation:**
```python
def sig(h):
    pos = h["args"].get("position")
    pos_sig = tuple(round(float(x), 1) for x in pos) if isinstance(pos, list) else None
    return (h["tool"], pos_sig, h["args"].get("label",""))
```

**Detection Points:**
- Pre-action check: Before screenshot capture
- History injection: Loop warning added to history text
- Tactician trigger: Forces oversight on loop detection

### Recovery Protocol

**Trigger Conditions:**
1. `detect_terminal_loop()` returns True
2. Cooldown expired (`LOOP_RECOVERY_COOLDOWN_TURNS=3` turns since last recovery)

**Recovery Sequence:**
1. `press_key("esc")` - Close transient UI (menus, dropdowns)
2. Mouse jiggle (4-point pattern around screen center) - Refresh hover state
3. Optional: Click bottom-left (Start button region) if `LOOP_RECOVERY_CLICK_START=True`
4. `press_key("windows")` - Open Start menu reliably
5. `press_key("ctrl+esc")` - Redundant Start invocation (anti-double-toggle)
6. Wait `TIMING_UI_RENDER` (2.5s)

**Screenshot Mode:** Low-resolution capture (`LOOP_IMAGE_W=512`, calculated height) during recovery turn for speed.

**History Marker:** System action injected into history:
```python
tool="system_loop_recovery"
args={"reason": "terminal_loop_detected", "capture": "512xH"}
justification="Automated recovery: ESC + mouse jiggle + Start/Win to break loop and refresh UI state."
```

---

## PHASE MANAGEMENT SYSTEM

### Phase Normalization

**Canonical Phases:**
- `RECONNAISSANCE`: Initial exploration, minimal tools
- `EXECUTION`: Active task execution, full toolset
- `VERIFICATION`: Final checks, includes `report_completion`

**Normalization Rules:**
```python
EXECUTION_NOTEPAD → EXECUTION
EXECUTION_* → EXECUTION
RECON* → RECONNAISSANCE
VERIFY*/VERIFICATION* → VERIFICATION
```

### Tool Floor Enforcement

**Minimum Tools by Phase:**
- **RECONNAISSANCE**: `[click_element, double_click_element, press_key, type_text]`
- **EXECUTION**: `[click_element, double_click_element, press_key, type_text, drag_element]`
- **VERIFICATION**: `[click_element, double_click_element, press_key, type_text, drag_element, report_completion]`

**Default Tools by Phase:**
- **RECONNAISSANCE**: 6 tools (no drag, no report)
- **EXECUTION**: 8 tools (no report)
- **VERIFICATION**: 9 tools (full suite)

**Enforcement Mechanism:**
- `apply_tool_floor()`: Union of requested tools + minimum tools
- `ensure_tools_for_phase()`: Auto-fill defaults if tool list empty
- Auto-heal: If Tactician omits `update_phase_tools`, system auto-fills phase defaults

---

## WINDOWS API INTERACTION LAYER

### Screen Capture Pipeline

**DPI Awareness:**
- Sets `DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2` (-4) at init
- Ensures accurate pixel measurements at 125% scaling

**Capture Process:**
1. `GetSystemMetrics()` - Query physical screen dimensions
2. `CreateCompatibleDC()` - Create memory device context
3. `CreateDIBSection()` - Allocate DIB bitmap (target dimensions)
4. `StretchBlt()` with `HALFTONE` mode - Scale screen to target resolution
5. `draw_cursor()` - Composite cursor via `GetCursorInfo()` + `DrawIconEx()`
6. BGRA to RGB conversion (strip alpha channel)
7. Custom PNG encoder (`rgb_to_png()`) - zlib compression, no external libs

**Capture Resolutions:**
- Standard: 1536x864 (`AGENT_IMAGE_W`, `AGENT_IMAGE_H`)
- Loop recovery: 512x288 (calculated aspect ratio match)

### Input Simulation

**Architecture:** `SendInput()` API with `INPUT` structure arrays

**Mouse Operations:**
- Absolute positioning: `SetCursorPos()` (not SendInput flags)
- Click: `MOUSEEVENTF_LEFTDOWN` + `MOUSEEVENTF_LEFTUP` sequence
- Drag: Move → `LEFTDOWN` → interpolated steps (20 points) → `LEFTUP`
- Scroll: `MOUSEEVENTF_WHEEL` with delta ±120

**Keyboard Operations:**
- Unicode text: `KEYEVENTF_UNICODE` flag with UTF-16 codepoint as `wScan`
- Key combos: Sequential down events, then reversed up events (e.g., Ctrl+C: Ctrl↓ C↓ C↑ Ctrl↑)
- VK code mapping: 27 predefined keys in `VK_MAP` dictionary

**Timing Constants (Critical for UI Stability):**
- `TIMING_CURSOR_SETTLE`: 0.12s (mouse move stabilization)
- `TIMING_UI_RENDER`: 2.5s (UI element visibility delay)
- `TIMING_INPUT_CHAR`: 0.005s (inter-character typing delay)
- `TIMING_SCREENSHOT_SETTLE`: 3.4s (post-screenshot wait)
- `TIMING_TURN_DELAY`: 3.5s (inter-turn delay)

---

## LM STUDIO API COMMUNICATION

### Request Structure

**Endpoint:** `http://localhost:1234/v1/chat/completions`

**Headers:** `Content-Type: application/json`

**Payload Schema:**
```json
{
  "model": "qwen3-vl-4b-instruct",
  "messages": [
    {"role": "system", "content": "<persona_prompt>"},
    {"role": "user", "content": [
      {"type": "text", "text": "<context>"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,<b64>"}}
    ]}
  ],
  "tools": [<tool_definitions>],
  "tool_choice": "auto",
  "temperature": <float>,
  "max_tokens": <int>
}
```

**Stateless Context Management:**
- No conversation history maintained by model
- Full context rebuilt every turn via system prompt + user message
- Screenshot embedded as base64 data URL in every request
- History text injected into user message (last 8 actions)

### Response Handling

**Structured Outputs:**
- Text-only: `response["choices"][0]["message"]["content"]`
- Tool calls: `response["choices"][0]["message"]["tool_calls"]` array

**Tool Call Schema:**
```json
{
  "function": {
    "name": "<tool_name>",
    "arguments": "<json_string>"
  }
}
```

**Error Handling:**
- JSON decode failures: Skip tool call, continue
- Timeout: 240s (`LMSTUDIO_TIMEOUT`)
- Network errors: Propagate exception, abort mission

---

## MEMORY ARCHITECTURE

### History Management

**Structure:**
```python
{
  "turn": int,
  "tool": str,
  "args": dict,
  "justification": str,
  "result": str,
  "screenshot": str  # File path
}
```

**Windowing:**
- Working memory: Last 8 actions (`build_history_text()`)
- History buffer: Last 10 actions (`MAX_HISTORY_ITEMS`)
- Full archive: All actions if `ENABLE_FULL_ARCHIVE=True`

**Pruning Strategy:**
- After each action: `prune_history(history, MAX_HISTORY_ITEMS)`
- Discards oldest entries beyond limit
- Archive remains intact

### Context Injection Format

**Executor Context (injected every turn):**
```
MISSION: <task>

DOCTRINE:
<first 400 chars of strategist output>...

CURRENT PHASE: <phase_name>

RECENT ACTIONS:
  T<n>: <tool>(<target>) → <result>
  ...

⚠️ LOOP: <tool> on '<label>' @ <position> repeated <count>× - CHANGE APPROACH ⚠️
```

**Loop Warning Injection:**
- Appears only when `matches >= LOOP_DETECTION_THRESHOLD` (3)
- Includes tool name, label, position, repetition count
- Designed for model salience (warning symbols, caps, repetition emphasis)

---

## TIMING & SYNCHRONIZATION

### UI Stability Windows

**Problem:** Windows UI rendering is asynchronous; actions may appear to succeed but visual effects lag.

**Solution:** Fixed delay constants tuned for 4B model inference latency + typical UI render times.

**Critical Delays:**
- Post-click: 2.5s (`TIMING_UI_RENDER`) - Wait for menu/window appearance
- Pre-screenshot: 3.4s (`TIMING_SCREENSHOT_SETTLE`) - Ensure cursor/animations stable
- Inter-turn: 3.5s (`TIMING_TURN_DELAY`) - Rate limit model invocations

**Cursor Positioning:**
- Move + 0.12s settle before click (`TIMING_CURSOR_SETTLE`)
- Prevents "click during cursor animation" failures

**Drag Operations:**
- 0.1s prepare time (`TIMING_DRAG_PREPARE`)
- 20 interpolation steps @ 0.01s each (`TIMING_DRAG_STEP`)
- Final 0.12s settle before release

### Model Inference Flow

**Turn Lifecycle:**
1. Increment turn counter
2. Detect loop (based on previous actions)
3. **[If loop]** Execute recovery → inject history marker
4. Capture screenshot (low-res if recovery occurred)
5. Save screenshot to `dumps/screen_NNNN.png`
6. **[If oversight turn]** Invoke Tactician → update executor config
7. Invoke Executor → parse tool call
8. Execute tool action → update history
9. Wait `TIMING_TURN_DELAY`
10. Repeat

---

## FILE SYSTEM INTERACTIONS

### Screenshot Archival

**Directory:** `dumps/` (created via `os.makedirs()` with `exist_ok=True`)

**Naming:** `screen_<turn:04d>.png` (e.g., `screen_0042.png`)

**Format:** Custom PNG encoder (no PIL/Pillow dependency):
- IHDR chunk: Width, height, 8-bit RGB
- IDAT chunk: zlib-compressed scanlines (filter byte 0x00 per row)
- IEND chunk: Empty

### Checkpoint System

**Trigger:** Keyboard interrupt (Ctrl+C)

**Output:** `dumps/checkpoint_T<turn>.json`

**Content:**
```json
{
  "task": "<mission>",
  "turn": <int>,
  "phase": "<phase_name>",
  "strategist_doctrine": "<doctrine_text>",
  "tactician_prompt": "<tactician_system_prompt>",
  "current_executor_prompt": "<executor_system_prompt>",
  "full_archive": [<action_history>]
}
```

**Purpose:** Post-mortem analysis, manual resume capability (not auto-implemented).

---

## CRITICAL CONSTRAINTS & MODEL-SPECIFIC ADAPTATIONS

### Qwen3-VL-4B Limitations

**Problem 1: Instruction Weight Ambiguity**
- Model may interpret repeated instructions as higher priority
- Example: If "only use 1 action" appears 3 times, model may ignore other directives

**Solution:**
- Single-statement rules in prompts
- No redundant phrasing
- Structured sections (numbered lists) for equal weight

**Problem 2: Linguistic Ambiguity Sensitivity**
- Small model lacks robust semantic parsing
- Synonym confusion (e.g., "click" vs "press" vs "tap")

**Solution:**
- Strict terminology consistency
- Tool names match action verbs exactly
- Coordinate system reminder in every executor prompt

**Problem 3: Context Window Limitations**
- 4B model has limited effective context
- Long prompts cause instruction drift

**Solution:**
- Doctrine truncation (400 chars in history)
- History windowing (8 actions max)
- Prompt length limits (Strategist: 1200 tokens, Tactician: 800, Executor: 1024)

### Windows 11 @ 125% Scaling

**Problem:** GDI coordinates vs logical pixels mismatch

**Solution:**
- DPI awareness context set to Per-Monitor V2
- `GetSystemMetrics()` returns physical pixels (not logical)
- Cursor drawing scales hotspot coordinates proportionally

### Single 1080p Display

**Assumption:** Model trained on variable resolutions but optimized for 1536x864 aspect ratio (16:9 letterbox of 1920x1080).

**Rationale:** 1536x864 chosen to balance:
- Model's vision encoder receptive field
- File size for base64 transmission
- UI element recognizability

---

## OPERATIONAL BEHAVIOR PATTERNS

### Phase Transition Logic

**Reconnaissance → Execution:**
- Trigger: Tactician confirms UI visibility/app launch
- Tool addition: `drag_element`, `right_click_element`
- Prompt shift: Exploration → task execution

**Execution → Verification:**
- Trigger: Task completion indicators visible
- Tool addition: `report_completion`
- Prompt shift: Action → validation

**Stuck in Phase:**
- Symptom: 5+ turns without transition, no loop detection
- Cause: Tactician misinterpreting screenshot
- Mitigation: Manual intervention required (no auto-recovery for this)

### Action Failure Modes

**Silent Failures:**
- Click on invisible element (UI not loaded yet)
- Type into unfocused input field
- Drag with incorrect start coordinate

**Detection:** Result string analysis (e.g., "Clicked X" but next screenshot unchanged)

**Model Response:** Should adapt next turn, but 4B model may repeat action (loop detection catches this after 3 tries).

### Completion Detection

**Success Path:**
1. Executor calls `report_completion` with evidence (100+ words required)
2. System validates evidence length
3. Prints debrief, returns completion message

**Premature Completion:**
- If evidence < 100 words: Rejected, executor continues
- If called outside verification phase: Tool not available (filtered by `get_executor_tools()`)

---

## CONFIGURATION PARAMETERS

### Model Parameters
- `LMSTUDIO_MODEL`: "qwen3-vl-4b-instruct"
- `LMSTUDIO_TIMEOUT`: 240s
- `LMSTUDIO_TEMPERATURE`: 0.5 (executor), 0.4 (tactician), 0.3 (strategist)
- `LMSTUDIO_MAX_TOKENS`: 1024 (executor), 800 (tactician), 1200 (strategist)

### Capture Parameters
- `AGENT_IMAGE_W`: 1536
- `AGENT_IMAGE_H`: 864
- `LOOP_IMAGE_W`: 512
- `LOOP_IMAGE_H`: 288 (calculated)

### Loop Parameters
- `ENABLE_LOOP_RECOVERY`: True
- `LOOP_RECOVERY_COOLDOWN_TURNS`: 3
- `LOOP_RECOVERY_CLICK_START`: True
- `LOOP_DETECTION_THRESHOLD`: 3
- `ENABLE_ACTIVE_LOOP_PREVENTION`: True

### Hierarchy Parameters
- `TACTICIAN_INTERVAL`: 5 turns
- `MAX_HISTORY_ITEMS`: 10
- `JUSTIFICATION_MIN_CHARS`: 30

### Execution Parameters
- `MAX_STEPS`: 300
- `STARTUP_DELAY`: 5.0s
- `ENABLE_FULL_ARCHIVE`: True

---

## DEPENDENCY GRAPH

```
main()
├── init_dpi()
├── capture_png() → save_screenshot()
├── invoke_strategist()
│   └── post_json()
└── run_agent(state)
    ├── detect_terminal_loop()
    ├── loop_recovery_action()
    │   ├── press_key()
    │   ├── move_mouse()
    │   └── click()
    ├── capture_png() → save_screenshot()
    ├── invoke_tactician()
    │   ├── build_history_text()
    │   └── post_json()
    ├── invoke_executor()
    │   ├── build_history_text()
    │   └── post_json()
    ├── execute_tool_action()
    │   ├── norm_to_px()
    │   ├── move_mouse()
    │   ├── click/double_click/right_click()
    │   ├── drag()
    │   ├── type_text()
    │   ├── press_key()
    │   └── scroll_action()
    ├── state.add_history()
    └── prune_history()
```

---

## FAILURE MODES & EDGE CASES

### Model Failures
1. **Tool call format errors:** JSON decode fails → skip turn
2. **No tool calls:** Model returns only text → skip turn, wait for tactician
3. **Multiple tool calls:** Only first tool processed (enforced)
4. **Hallucinated tools:** Tool name not in registry → error result

### UI Failures
1. **Fast-closing menus:** Dropdown closes before next action → recovery via ESC
2. **Modal dialogs:** Block interaction → press_key("esc") or "alt+f4"
3. **Application crashes:** Stuck state → requires manual intervention

### Loop Scenarios
1. **Repetitive clicks:** Same position 3+ times → recovery → Start menu opens
2. **Taskbar icon spam:** Model can't read small icon text → recovery → prefer Win+type method
3. **Invisible brush in Paint:** Small brush makes drawings invisible → strategist should warn in risks section

### Recovery Limitations
1. **Cooldown bypass:** If loop persists after recovery, 3-turn cooldown delays next intervention
2. **Screenshot timing:** Recovery turn uses low-res screenshot → less visual detail for model
3. **State corruption:** If recovery opens wrong app, model must close it manually (no auto-close)

---

## SECURITY & SAFETY CONSIDERATIONS

### Input Validation
- **Coordinates:** Clamped to 0-1000 range, converted to physical bounds
- **Text input:** No sanitization (accepts any Unicode) - **RISK:** Could type malicious commands
- **Key combos:** Validated against `VK_MAP` - **RISK:** Alt+F4, Ctrl+Alt+Del accessible

### Execution Privileges
- **User-level:** Inherits permissions of Python process
- **No elevation:** Cannot interact with UAC prompts (blocks admin actions)
- **Screen scraping:** Captures all visible content (privacy risk if sensitive data on screen)

### Abort Mechanisms
1. **Keyboard interrupt:** Ctrl+C creates checkpoint and exits
2. **Max steps:** Hard limit at 300 turns
3. **No timeout:** Individual actions block until completion (SendInput is synchronous)

---

## PERFORMANCE CHARACTERISTICS

### Latency Breakdown (Estimated)
- Model inference: 15-45s per turn (4B model on GTX 1060)
- Screenshot capture: 0.2-0.5s
- Input simulation: 0.05-2.5s (depends on action type)
- Delays: 2.5-3.5s per turn (UI stability)

**Total turn time:** 18-52s (avg ~25s with 4B model)

### Resource Usage
- **GPU VRAM:** ~4GB (model weights + KV cache)
- **System RAM:** ~500MB (Python + screenshot buffers)
- **Disk:** ~2MB per screenshot × 300 turns = ~600MB max
- **Network:** Localhost only (no external traffic)

---

## EXTENSION POINTS

### Adding New Tools
1. Define tool schema in `EXECUTOR_TOOLS` list
2. Implement handler in `execute_tool_action()`
3. Add to phase-specific tool defaults if needed
4. Update `TOOL_REGISTRY` mapping

### Custom Personas
1. Create new prompt template (follow STRATEGIST/TACTICIAN/EXECUTOR pattern)
2. Define tool subset (or reuse existing)
3. Invoke via `post_json()` with custom system message
4. Store output in `AgentState` if persistence needed

### Alternative Models
- Modify `LMSTUDIO_MODEL` string
- Adjust temperature/max_tokens for model characteristics
- May need prompt rewording for different instruction-following styles

---

## KNOWN ISSUES

1. **Tactician atomicity violation:** If model outputs only `spawn_executor_prompt` without `update_phase_tools`, auto-heal triggers but prints warning. Root cause: Model forgets second tool during constrained decoding.

2. **Loop recovery over-trigger:** If recovery opens Start menu but model immediately clicks desktop, Start menu closes, triggering another loop 3 turns later. Cooldown mitigates but doesn't eliminate.

3. **No rollback mechanism:** If wrong application opens, model must manually close it. No automatic "undo last action."

4. **Checkpoint non-functional:** JSON saved on abort but no resume capability implemented.

5. **Hardcoded display assumption:** Single 1080p display required. Multi-monitor setups will capture only primary screen.

---

## EXECUTION FLOW DIAGRAM

```
[User Input] → [STARTUP_DELAY] → [Initial Screenshot]
                                         ↓
                                  [Strategist Call]
                                         ↓
                                 [Generate Doctrine]
                                         ↓
                                  [Initialize State]
                                         ↓
                            ┌────────────┴────────────┐
                            ↓                         ↓
                    [Turn Counter++]          [MAX_STEPS Check]
                            ↓                         ↓
                 [Loop Detection (prev)]          [Exit]
                            ↓
                    ┌──[Loop?]──┐
                    ↓           ↓
                 [Yes]        [No]
                    ↓           ↓
          [Recovery Action] [Skip]
                    ↓           ↓
                    └──[Screenshot]──┘
                            ↓
                    ┌─[Oversight Turn?]─┐
                    ↓                    ↓
                 [Yes]                 [No]
                    ↓                    ↓
           [Tactician Call]          [Skip]
                    ↓                    ↓
           [Update Executor]         [Skip]
                    ↓                    ↓
                    └────[Executor Call]────┘
                            ↓
                    [Parse Tool Call]
                            ↓
                  ┌─[report_completion?]─┐
                  ↓                       ↓
                [Yes]                   [No]
                  ↓                       ↓
          [Validate Evidence]    [Execute Action]
                  ↓                       ↓
            [Exit Loop]           [Update History]
                                         ↓
                                  [Prune History]
                                         ↓
                                  [TIMING_TURN_DELAY]
                                         ↓
                                    [Loop Back]
```

---

## DIRECTORY STRUCTURE

```
<working_directory>/
├── <script>.py          # Single-file application
└── dumps/               # Created at runtime
    ├── screen_0000.png  # Initial screenshot
    ├── screen_0001.png
    ├── ...
    ├── screen_NNNN.png  # Turn N screenshot
    └── checkpoint_TN.json  # Abort checkpoint (if Ctrl+C)
```

---

## COMMAND LINE INTERFACE

**Invocation:**
```bash
python <script>.py
```

**Input Prompt:**
```
Mission: <user types goal here>
```

**Startup Sequence:**
1. 5-second delay (allows user to close terminal/switch apps)
2. Initial screenshot capture
3. Strategist doctrine generation
4. Executor loop begins

**Abort:**
- Press Ctrl+C
- Checkpoint saved to `dumps/checkpoint_T<turn>.json`
- Exit code 1

---

## CONSTANTS REFERENCE TABLE

| Constant | Value | Purpose |
|----------|-------|---------|
| `LMSTUDIO_ENDPOINT` | `http://localhost:1234/v1/chat/completions` | API URL |
| `LMSTUDIO_MODEL` | `qwen3-vl-4b-instruct` | Model identifier |
| `LMSTUDIO_TIMEOUT` | 240 | HTTP timeout (seconds) |
| `LMSTUDIO_TEMPERATURE` | 0.5 | Executor sampling temp |
| `LMSTUDIO_MAX_TOKENS` | 1024 | Executor max output |
| `AGENT_IMAGE_W` | 1536 | Standard screenshot width |
| `AGENT_IMAGE_H` | 864 | Standard screenshot height |
| `LOOP_IMAGE_W` | 512 | Recovery screenshot width |
| `LOOP_IMAGE_H` | 288 | Recovery screenshot height |
| `ENABLE_LOOP_RECOVERY` | True | Enable recovery system |
| `LOOP_RECOVERY_COOLDOWN_TURNS` | 3 | Turns between recoveries |
| `LOOP_DETECTION_THRESHOLD` | 3 | Repetitions to trigger loop |
| `DUMP_DIR` | `dumps` | Screenshot directory |
| `MAX_STEPS` | 300 | Hard iteration limit |
| `STARTUP_DELAY` | 5.0 | Initial wait (seconds) |
| `TIMING_CURSOR_SETTLE` | 0.12 | Post-move wait |
| `TIMING_UI_RENDER` | 2.5 | Post-action UI wait |
| `TIMING_SCREENSHOT_SETTLE` | 3.4 | Pre-capture wait |
| `TIMING_TURN_DELAY` | 3.5 | Inter-turn wait |
| `TACTICIAN_INTERVAL` | 5 | Turns between oversight |
| `MAX_HISTORY_ITEMS` | 10 | History buffer size |
| `JUSTIFICATION_MIN_CHARS` | 30 | Min justification length |
| `ENABLE_ACTIVE_LOOP_PREVENTION` | True | Enable loop warnings |
| `ENABLE_FULL_ARCHIVE` | True | Enable full action log |

---

## TOOL DEFINITIONS SUMMARY

### Tactician-Only Tools (2)
- `spawn_executor_prompt`: Prompt generation
- `update_phase_tools`: Tool subset control

### Executor Action Tools (9)
- `report_completion`: Mission completion signal
- `click_element`: Single click
- `double_click_element`: Double click (app launch)
- `right_click_element`: Context menu
- `drag_element`: Click-drag operation
- `type_text`: Unicode text input
- `press_key`: Keyboard input
- `scroll_down`: Scroll downward
- `scroll_up`: Scroll upward

### Phase-Tool Matrix

| Phase | Tools Available |
|-------|-----------------|
| RECONNAISSANCE | click, double_click, press_key, type_text, scroll_down, scroll_up |
| EXECUTION | click, double_click, right_click, drag, press_key, type_text, scroll_down, scroll_up |
| VERIFICATION | All above + report_completion |

---

## END OF TECHNICAL ANALYSIS

**Document Classification:** Internal Technical Reference  
**Revision:** 1.0  
**Date:** 2025-01-22  
**Prepared For:** Human and AI analysis systems
