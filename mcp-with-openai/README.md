# MCP with OpenAI

- I tried remote MCP tools through the OpenAI Responses API and compared tool calls with and without an approval step.
- I kept the [main Colab notebook](OpenAI%20MCP.ipynb), its starter, and the reference notes together.
- The saved run includes examples, but I don't have a first-run failure I can point to.
- Next time I'd start with read-only tools, keep approval on, and check exactly what leaves the notebook before adding more tools.
- To try it, use an OpenAI key in Colab Secrets and start with a trusted read-only server. Leave the Stripe cells off unless you intend to use a sandbox.
