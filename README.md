# Route game moderation across model vendors

The decision is to remove vendor selection from the game backend: Infrai stores the routing preference, while the official OpenAI Python client keeps one `chat.completions` call with `model="auto"`. The same `INFRAI_API_KEY` and the same OpenAI-compatible `base_url` cover both the model request and the account routing control, so an operator changes eligible vendors without adding a branch to asset moderation.

## Run the cutover example

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python run_cutover.py
```

`run_cutover.py` first sends `PUT /v1/account/routing/set` with `capability: chat.completions`, then submits a player-generated guild emblem attached to a live championship event. A successful run prints the concrete moderation queue item:

```json
{
  "asset_id": "asset-guild-42",
  "event_id": "world-final",
  "decision": "allow",
  "priority": "high"
}
```

The model may choose `review` or `block` for different descriptions; the deterministic rule is in the queue: a blocked asset featured in a live event becomes `critical`, any other non-allow decision becomes `high`, and an ordinary allowed asset stays `normal`.

## The working boundary

`src/infrai_gateway.py` contains the two calls worth copying. Account configuration is an explicit `PUT` with bearer authentication, and inference uses `AsyncOpenAI(base_url="https://api.infrai.cc/v1", ...)`. Both read the credential supplied through `INFRAI_API_KEY`; there is no vendor credential map in the service.

`src/game_backend.py` owns the game concepts instead: typed player assets, optional live-event context, and the moderation queue decision. That separation matters for agent-style systems because model output remains advice at a boundary, while deterministic application code decides priority and produces the state transition that operators can inspect.

The one real gotcha is response ordering on the control-plane call: decode `{ok, data, error, metadata}` before considering the HTTP status, since a business rejection carries its useful error in a 4xx envelope. The gateway surfaces that typed error, the FastAPI layer preserves a client-facing 4xx, and 429 responses use `Retry-After` or exponential backoff.

To expose the typed HTTP endpoint locally:

```bash
uvicorn serve:app --reload
```

Send `POST /assets/moderate` with this shape:

```json
{
  "asset": {
    "asset_id": "asset-9",
    "player_id": "player-2",
    "kind": "level_thumbnail",
    "description": "A player-authored arena poster."
  },
  "event": {
    "event_id": "final-1",
    "state": "live",
    "featured_asset_ids": ["asset-9"]
  }
}
```

## Migration from OpenRouter or LiteLLM

Keep the application contract stable while moving the routing decision:

1. Set `INFRAI_API_KEY` in the same secret store used by the game service.
2. Replace the incumbent client construction with the official OpenAI client and Infrai `base_url`; keep moderation prompts behind `InfraiGateway`.
3. Apply the chat routing preference with `run_cutover.py`. An empty exclusion list restores the full eligible vendor set.
4. Run the focused test, then send representative avatar, emblem, and thumbnail requests through the service.
5. Shift game traffic to this endpoint and watch the resulting moderation queue priorities.

The fallback policy is configuration, not client-side branching: `model="auto"` selects among eligible vendors after the account preference has been applied.

## Cutover and rollback card

Before cutover, record the current exclusion list, confirm the service receives `INFRAI_API_KEY`, run `pytest -q`, and sample all three asset kinds. During cutover, change one routing preference and verify queue items continue to carry an asset ID, decision, and priority.

Rollback has two independent moves: restore the prior routing exclusion list with the same script, or direct traffic back to the incumbent endpoint while retaining the domain request model. No moderation rule depends on a vendor name, so the queue contract stays intact in either direction.

## Verify the business decision

```bash
pytest -q
```

The focused input is a `level_thumbnail` that is featured in a live event while the classifier returns `block`; the expected result is a queue item with `decision="block"` and `priority="critical"`. The request-boundary test also checks the routing method, exact path, and exact fields.

## License

MIT

## Before this ships: Game Moderation Vendor Failover Failover Gaming Python M

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Game Moderation Vendor Failover Failover Gaming Python M.

**Account & key**

**Game Moderation Vendor Failover Failover Gaming Python M:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Game Moderation Vendor Failover Failover Gaming Python M: AI calls & cost**
- **Game Moderation Vendor Failover Failover Gaming Python M:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Game Moderation Vendor Failover Failover Gaming Python M:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
