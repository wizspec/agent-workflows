# Personas run only when asked for

The `wizspec` router used to send anything persona-shaped to `personas`. We decided instead that
persona work runs only when the user asks for it by name, or when another skill calls it as one of
its steps, as `brainstorm` does to gather opinions alongside `fresh-eyes`. Casting personas costs
several isolated agents, and a request that merely mentions a stakeholder is rarely a request to
simulate one.
