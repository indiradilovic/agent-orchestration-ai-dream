# Project Pulse Implementation Plan

## Summary

Project Pulse is a lightweight, static contributor dashboard that gives Mona's team a fast overview of active projects, ownership, status, recent activity, priority or risk, and a short contributor-friendly summary. The implementation is limited to the following deliverables:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`

No existing application or launch file will be edited before implementation; this plan itself is the only deliverable for this stage.

## Project Pulse Goal

Deliver a polished static dashboard titled **Project Pulse** with readable spacing, visible project cards, clear status badges, and responsive behavior. The dashboard must load project information from `app/project-data.json` and open directly to the dashboard UI at `http://localhost:5500/index.html` when launched from VS Code.

## Ordered Implementation Phases

1. **Confirm design and data contracts**
   - The Planner and Orchestrator confirm the title, dashboard structure, project-card structure, JSON schema, and launch behavior.
   - The Designer defines the visual hierarchy, accessibility requirements, responsive layout, status badge treatment, and priority/risk presentation.
   - Establish that the JSON root is a `projects` array and that every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.

2. **Create the data source**
   - The Coder creates `app/project-data.json`.
   - Populate the top-level `projects` array with representative project records containing all required fields.
   - Keep values explicit and deterministic so cards, badges, and summaries render consistently.

3. **Build the dashboard markup**
   - The Coder creates `app/index.html`.
   - Include the exact dashboard title **Project Pulse**.
   - Add a container using the `.dashboard` CSS hook and a repeated card structure using the `project-card` CSS class.
   - Load `app/styles.css` and `app/project-data.json`, render the data into the project cards, and provide accessible status and priority text.

4. **Apply the visual design**
   - The Designer, or Coder under the Designer's direction, creates `app/styles.css`.
   - Style `.dashboard` and `.project-card` with polished, readable spacing; rounded corners; appropriate shadows; clear typography; visible status badges; and clear priority treatment.
   - Add responsive behavior for small and large viewports, accessible contrast, and consistent focus and text styles.

5. **Configure VS Code launch support**
   - The Coder creates `.vscode/launch.json`.
   - Name the launch configuration **Run Project Pulse Dashboard**.
   - Set `cwd` to `app`.
   - Use `python3 -m http.server 5500`.
   - Set `serverReadyAction` to open `http://localhost:%s/index.html` automatically instead of allowing a directory listing.

6. **Integrate and validate**
   - The Orchestrator verifies that markup, CSS, JSON, and launch configuration agree on the required hooks and field names.
   - The Coder starts the local server and validates the dashboard in a browser.
   - The Planner reviews edge cases and validates that the implementation meets the brief.

## File Assignments

- **`app/index.html`**
  - Owned by the Coder.
  - Contains the **Project Pulse** page title, `.dashboard` container, project-card rendering structure using `project-card`, JavaScript for loading and rendering project data, and accessible semantic markup.
  - The Designer provides markup and interaction guidance only insofar as it supports the visual hierarchy and accessibility requirements.

- **`app/styles.css`**
  - Owned by the Coder with visual direction from the Designer.
  - Defines polished dashboard and card styling, status badges, priority indicators, responsive layout, readable spacing, and accessible contrast.
  - Must include deterministic hooks `.dashboard` and `.project-card`.

- **`app/project-data.json`**
  - Owned by the Coder.
  - Must use this top-level shape:

  ```json
  {
    "projects": [
      {
        "name": "Project name",
        "owner": "Owner name",
        "status": "Status",
        "recentActivity": "Recent activity summary",
        "priority": "Priority"
      }
    ]
  }
  ```

- **`.vscode/launch.json`**
  - Owned by the Coder.
  - Must be strict JSON with no comments.
  - The launch configuration must use the exact name **Run Project Pulse Dashboard**, set `cwd` to `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and direct `serverReadyAction` to `http://localhost:%s/index.html`.

## Designer Responsibilities

The Designer is responsible for:

- Defining an information hierarchy that makes project name, owner, status, recent activity, and priority easy to scan.
- Creating visible project cards and status badges with clear, readable spacing.
- Designing `.dashboard` and `.project-card` behavior for desktop and mobile layouts.
- Using rounded corners, subtle shadows, consistent typography, and restrained visual affordances.
- Ensuring sufficient color contrast and avoiding color as the only way to communicate status or priority.
- Recommending accessible markup such as semantic headings and text labels for dynamic values.
- Reporting design decisions, visual risks, and validation recommendations without changing files outside the assigned scope.

## Coder Responsibilities

The Coder is responsible for:

- Creating the three static app files and `.vscode/launch.json` only within the assigned file scopes.
- Implementing the dashboard title, project data loading, project-card rendering, status badges, and priority presentation.
- Keeping data-field names and CSS hooks exact and consistent.
- Implementing a simple launch configuration that serves `app/` on port 5500 and opens `index.html`.
- Adding explicit handling for a missing, malformed, or empty JSON source.
- Validating the finished files and reporting any remaining risks.

## Dependencies

- `app/index.html` depends on the JSON field contract in `app/project-data.json` and on the CSS hooks and classes in `app/styles.css`.
- `app/styles.css` depends on the final card, badge, status, priority, and dashboard markup emitted by `app/index.html`.
- The launch configuration depends on `app/index.html` existing in the `app/` directory and on port 5500 being available.
- The browser validation depends on the JSON file, CSS file, and launch configuration being complete and on the server serving `app/` as its working directory.
- The Orchestrator's integration review depends on all four implementation files being complete.

## Parallel Work Decisions

The following work may happen in parallel:

- The Designer may define layout, hierarchy, accessibility, and CSS guidance while the Coder drafts `app/project-data.json`.
- The Coder may begin `app/index.html` structure and JSON loading after the data contract is agreed, while the Designer completes styling guidance.
- The Coder may prepare `.vscode/launch.json` independently once the launch fields are fixed, because it does not modify app source files.

Parallel work must stop before integration if markup and CSS hooks change, so `.dashboard`, `.project-card`, and the project fields remain consistent.

## Sequential Decisions

The following work must be sequential:

1. Agree on the top-level `projects` array and required fields before rendering data.
2. Confirm the `.dashboard` and `.project-card` hooks before the final CSS is written.
3. Create or finalize `app/project-data.json` before browser rendering can be tested end to end.
4. Complete `app/index.html` and `app/styles.css` before visual and responsive validation.
5. Create `.vscode/launch.json` only after the app entry file is known to be `app/index.html`.
6. Run integration validation only after all four files exist.

If overlapping markup and design decisions are unresolved, implementation of dependent CSS or launch validation must wait for approval.

## Edge Cases

- **Empty project array:** Render an explicit, contributor-friendly empty state rather than blank output.
- **Missing required JSON field:** Do not silently omit critical information; show a clear fallback label or skip only the malformed record with an informative console message.
- **Malformed or unavailable JSON:** Display an explicit error state in the dashboard and keep the page styled instead of failing without feedback.
- **Long names or activity text:** Cards must wrap text and avoid fixed-height clipping.
- **Status and priority ambiguity:** Display text as well as visual styling so meaning is not conveyed by color alone.
- **Small screens:** Use a single-column or fluid card layout with adequate touch targets and no horizontal overflow.
- **Large screens:** Keep cards readable and constrained rather than stretching every card excessively.
- **Port conflict:** Surface a clear launch failure if port 5500 is already in use; do not silently change the required launch contract.
- **Launch working directory:** Ensure the server roots at `app/`, not the repository root, so `/index.html` is opened rather than a server directory listing.
- **Text-only or keyboard users:** Preserve semantic headings, labels, readable focus behavior, and logical DOM order.
- **Invalid launch JSON:** Keep `.vscode/launch.json` strict JSON; do not include comments or trailing commas.

## Validation Expectations

### Structure and data validation

- Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist as implementation deliverables.
- Parse `app/project-data.json` as strict JSON.
- Confirm the root object contains a `projects` array.
- Confirm every project object contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Confirm the HTML includes or renders the exact title **Project Pulse**.
- Confirm the markup and CSS use `.dashboard` and `.project-card`; there must be a visible card for each project.

### Visual and accessibility validation

- Open the dashboard at a desktop viewport and verify visible project cards, status badges, priority treatment, readable spacing, and a polished layout.
- Resize to a narrow viewport and verify responsive behavior, text wrapping, and absence of horizontal overflow.
- Check keyboard readability, semantic structure, sufficient contrast, and that status and priority do not rely on color alone.

### Launch validation

- Parse `.vscode/launch.json` as strict JSON.
- Confirm the configuration name is exactly **Run Project Pulse Dashboard**.
- Confirm `cwd` is `${workspaceFolder}/app`.
- Confirm the runtime command executes `python3 -m http.server 5500`.
- Confirm `serverReadyAction` opens `http://localhost:%s/index.html`.
- Start **Run Project Pulse Dashboard** and verify it serves from `app/` and opens the Project Pulse UI rather than a repository or server directory listing.

### End-to-end validation

- Confirm project data renders without console errors.
- Confirm multiple project cards and their required fields are visible.
- Test empty, malformed, missing-field, and unavailable-data cases where practical.
- Verify no app file or launch file has been edited during the planning stage; this plan file alone is the requested change.
