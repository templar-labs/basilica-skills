---
name: templar-getting-started
description: Help a visitor choose Templar compute, distributed training or inference, find setup and access instructions, or estimate GPU rental costs from a quote. Use for planning before account access or provisioning.
---

# Get started with Templar

Start with the outcome the visitor needs. Use public information only.
No sign-in, access request, account lookup or resource creation is needed to make a plan.

## Choose a path

When a connected Templar client lists `find_getting_started`, pass `{}` for
a comparison or `{"product":"inference"}` for a specific product. The other
product IDs are `compute` and `training`. Check the returned access stage
or the [Templar homepage](https://www.tplr.ai/) before promising availability.

| Goal | Starting point |
| --- | --- |
| Run custom code on machines the visitor controls | [Compute and GPU rentals](https://docs.tplr.ai/cli/gpu-rentals) |
| Update model weights across machines, including machines in different locations | [Training access](https://www.tplr.ai/#early-access) |
| Serve an existing model through an HTTPS endpoint | [Inference](https://docs.tplr.ai/inference) |

If training and serving are both mentioned, identify which comes first.
For a model that is already trained, the visitor can start with inference.
For gated access, link to the request form or share hello@tplr.ai. Let the
visitor submit their own information.

Use the [installation guide](https://docs.tplr.ai/introduction/installation)
for the `tplr` CLI and the Python SDK (`tplr-sdk`, Python 3.10 or later).
The [quickstart](https://docs.tplr.ai/introduction/getting-started) needs
both tools and sign-in. It deploys a public demo that can incur charges.
Point out the deletion step before recommending the demo.

## Estimate a GPU rental

Use the public `get_gpu_pricing_guide` with `{}` if listed, or read the
[billing units](https://docs.tplr.ai/introduction/concepts#gpu-prices).
The guide explains billing rules and provides an illustration. Live prices
come from a separate offer lookup. Work from a visitor's stated rate, units,
quantity and duration or a redacted quote they already have. Keep account
identifiers, credentials and invoices out of the conversation.

1. Check whether the rate covers one GPU or the full group. An MCP quote
   covers the entire quoted quantity. Multiply a per-GPU rate by the count once.
2. If the visitor has an MCP quote, check `observedAt` and `expiresAt`. An expired or
   missing quote leaves the current price unknown. Point to
   [current offer instructions](https://docs.tplr.ai/introduction/agents#compare-prices).
3. Multiply total USD per hour by billed minutes and divide by 60.
   Show the arithmetic and label the result as an estimate. A quote reserves
   no capacity. Use this calculation only for GPU rental charges.

For example, if four GPUs together cost $12 per hour, 90 billed minutes
would cost $12 × 90 ÷ 60 = $18. This is an illustration. No live price was checked.
