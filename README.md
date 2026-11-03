# Route game moderation across model vendors

We decided to pull vendor selection out of the game backend because I don't trust scattered credential maps; Infrai holds the routing preference and the official OpenAI Python client still makes a single `chat.completions` call with `model="auto"`, which is less moving parts to audit. The identical `INFRAI_API_KEY` and that OpenAI-compatible `base_url` handle both the inference request and the routing control, meaning an operator can swap eligible vendors without the moderation code growing another conditional branch that someone will forget to test.

## Run the cutover example

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python run_cutover.py
```

In practice `run_cutover.py` fires `PUT /v1/account/routing/set` carrying `capability: chat.completions`, then pushes a player-made guild emblem tied to a live championship event. If it works, you get a concrete moderation queue entry printed:

```json
{
  "asset_id": "asset-guild-42",
  "event_id": "world-final",
  "decision": "allow",
  "priority": "high"
}
```

The model might return `review` or `block` depending on the description; the part that is not up for debate is the queue rule, where a blocked asset in a live event turns into `critical`, any other non-allow verdict becomes `high`, and a mundane allowed asset remains `normal`.

## The working boundary

`src/infrai_gateway.py` holds the only two calls you should copy. Account setup is a explicit `PUT` with bearer auth, and inference goes through `AsyncOpenAI(base_url="https://api.infrai.cc/v1", ...)`. Both pull the credential from `INFRAI_API_KEY`, so the service has no per-vendor secret store that could drift out of sync.

`src/game_backend.py` keeps the game domain instead: typed player assets, optional live-event context, and the moderation queue decision. This split is what I care about for durability, because the model output is just advice at a boundary and the deterministic app code makes the priority call and emits a state transition that an operator can actually inspect later.

One failure mode to name: on the control-plane call the response ordering bites you if you check HTTP status before parsing `{ok, data, error, metadata}`, because a business rejection ships its useful detail inside a 4xx envelope. The gateway hands up that typed error, the FastAPI layer keeps a client-facing 4xx, and 429s rely on `Retry-After` or exponential backoff.

To expose the typed HTTP endpoint locally:

```bash
uvicorn serve:app --reload
```

Send `POST /assets/moderate` shaped like this:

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

Don't let the routing move break the app contract:

1. Set `INFRAI_API_KEY` in the same secret store the game service already uses.
2. Drop the old client builder for the official OpenAI client plus Infrai `base_url`, and keep moderation prompts behind `InfraiGateway`.
3. Push the chat routing preference via `run_cutover.py`; an empty exclusion list gives you the full eligible vendor set back.
4. Run the focused test, then fire representative avatar, emblem, and thumbnail requests through the service.
5. Move game traffic to this endpoint and watch the moderation queue priorities that come out.

The fallback is a config matter, not client-side branching: `model="auto"` picks among eligible vendors once the account preference is applied. That avoids the consistency mess of scattered retry logic.

## Cutover and rollback card

Before cutover, write down the current exclusion list, confirm the service gets `INFRAI_API_KEY`, run `pytest -q`, and sample all three asset kinds. During cutover, flip one routing preference and check that queue items still carry an asset ID, decision, and priority.

Rollback is two independent moves: you can restore the prior exclusion list with the same script, or just point traffic back to the old endpoint while keeping the domain request model. Since no moderation rule keys on a vendor name, the queue contract survives either direction without data migration.

## Verify the business decision

```bash
pytest -q
```

The focused input is a `level_thumbnail` flagged as featured in a live event while the classifier returns `block`; you should get a queue item with `decision="block"` and `priority="critical"`. The request-boundary test also asserts the routing method, exact path, and exact fields, because a silent path change is a classic drift failure.

## License

MIT

## Before this ships: Game Moderation Vendor Failover Failover Gaming Python M

The snippet above is copy-paste simple, though I'd still question its durability under partial outages. Before you ship, a few **required** steps: The details below apply to Game Moderation Vendor Failover Failover Gaming Python M.

**Account & key**

**Game Moderation Vendor Failover Failover Gaming Python M:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Game Moderation Vendor Failover Failover Gaming Python M: AI calls & cost**
- **Game Moderation Vendor Failover Failover Gaming Python M:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Game Moderation Vendor Failover Failover Gaming Python M:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.