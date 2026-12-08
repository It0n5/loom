# loom

**0Loom** is a visual planner for LLM harnesses: the prompts, models, tools, retrieval, evaluation, guardrails and people around a model. You lay the pieces out as nodes on a canvas, connect them with typed wires, and attach an owner, a status, an estimate and a confidence to each. The plan, the dates and the cost fall out of the diagram. One HTML file, no dependencies.

![A harness plan on the canvas, with the node inspector open](docs/screenshot.png)

## What it does

- **Typed nodes and wires.** Each node has input and output ports with a signal type (context, prompt, data, tool, control, artifact, weights, reward). A wire is only allowed between matching types, so a diagram that connects is a diagram that makes sense.
- **Planning data on every node.** Status, owner, days estimated and spent, confidence, and notes. Nodes can be grouped into phases.
- **Schedule and cost.** A start date, contingency and day rate turn estimates into dates and a budget. The critical path can be highlighted.
- **Twelve starting templates**, including an internal knowledge assistant, a document extraction pipeline, a support deflection agent, a coding agent, a model bake-off, and a production hardening pass.
- **Views.** Canvas, written plan, dates, wires, a node library, and built-in documentation.
- **Projects and versions.** Several projects, each with saved versions, kept in the browser.
- **Export.** The written plan as Markdown, the diagram as SVG, or the whole project as JSON that can be imported again.
- **Scriptable.** `window.loom` exposes the planner to scripts, and the Docs view includes a short brief a language model can follow to drive it.

## Run it

Download `index.html` and open it in a browser. To host it, turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch).

Projects are saved in the browser's local storage. Export a project as JSON to keep a copy elsewhere or move it to another machine.

## Using it

- Right-click the canvas to add a node or a ready-made block.
- Drag from an output port to an input port to wire them.
- Select a node to edit its owner, estimate and status in the panel.
- **Tidy** arranges the diagram, **Fit** brings it all into view, and **Path** shows the critical path.
- Press `?` for keyboard shortcuts, and use the command box to do anything by name.

## License

[MIT](LICENSE)
