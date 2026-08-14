# Agent Note: Models settings edits per-model input capabilities

Status: implemented

English | [中文](2026-08-14-model-input-capability-editor.zh.md)

## Problem

The pi-ai configuration accepts a per-model `input` declaration, but the Models page could not edit it. A web-only user could add a custom vision model, receive an image-admission refusal naming that model, and still have no control that made the model image-capable. The documented remedy required opening `settings.yaml` outside the flow that created the provider.

Endpoint interrogation cannot close that gap reliably. OpenAI-compatible `GET /models` has no standard modality field, other protocols have no common listing response, model ids are deployment-controlled, and an active image request spends provider quota while testing behavior rather than reading metadata.

## Decision

Each pi-ai model row exposes an **Accepted input** select inside its existing model-settings disclosure. **Inherit** removes `input`, **Text only** writes `[text]`, and **Text and images** writes `[text, image]`. Reopening the card projects the stored declaration back into the same choice, while row edits continue to preserve fields the curated editor does not own.

The control edits only the per-model declaration. Route-level `defaultInput` remains in `settings.yaml`: it is a bulk fallback for undescribed models, not a property of one row, and placing it inside a row would obscure which models it affects. Installed catalog metadata continues to answer inherited rows before the route fallback.

Model discovery does not infer or probe modalities. A catalog provider already inherits its installed metadata, while a hand-declared endpoint requires the user to state the capability its deployment actually serves.

## Alternatives considered

**Infer capability from the model listing or id.** Rejected because neither response extensions nor naming conventions are portable promises; a false positive admits a durable image message that the provider may reject repeatedly.

**Send a test image automatically.** Rejected because it incurs network activity, provider quota, authentication and rate-limit failures, and still proves only one request at one moment.

**Use one “supports images” checkbox.** Rejected because unchecked cannot distinguish inheriting installed catalog metadata from explicitly narrowing a catalog model to text. The three choices preserve that distinction.

## Consequences

A user can configure a custom vision model without leaving the Models page, and existing providers keep their current behavior until a model declaration changes. The UI assertion is not endpoint verification: choosing Text and images for a route that rejects images still produces the provider-side failure documented by the pi-ai adapter.

The focused component test covers all three stored states and their writes. The keyless Models browser scenario creates a hand-declared visual model through the real settings wire, verifies `settings.yaml`, reopens the control, and records the expanded Chinese accessibility snapshot.
