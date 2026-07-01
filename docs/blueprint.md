# RP Storyteller — Bot specification

**Archetype:** custom

**Voice:** creative and engaging — write every user-facing message, button label, error, and empty state in this voice.

A Telegram bot that generates richly detailed, stylistically polished roleplay (RP) scenes and roleplay-ready messages based on user prompts. It supports quick single-prompt generation and an optional guided-dialog mode to refine tone, POV, and character details. Outputs include scene hooks, character actions, inner monologue, and dialogue snippets, formatted for easy copy-paste into chats or roleplay platforms.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- Roleplayers seeking ready-made scenes
- Writers and gamemasters needing inspiration
- Telegram users participating in text-based roleplaying

## Success criteria

- Users generate and use at least 5 RP scenes per week
- Positive feedback on scene quality and usability
- Growing user base with active daily engagement

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open the main menu and welcome message
- **Quick Generate** (button, actor: user, callback: generate:quick) — Generate an RP scene from a single-line prompt
  - inputs: prompt text
  - outputs: RP scene text, action-only variant
- **Guided Mode** (button, actor: user, callback: generate:guided) — Start the guided scene generation process
  - inputs: tone selection, POV selection, character traits, length selection
  - outputs: RP scene text
- **/history** (command, actor: user, command: /history) — View recently generated scenes (30-day history)
- **/style** (command, actor: user, command: /style) — Select or change preferred writing style
- **Subscribe** (button, actor: user, callback: subscribe:start) — Access subscription options for premium features
- **Report** (button, actor: user, callback: report:start) — Flag content for moderation review

## Flows

### Quick Generation
_Trigger:_ generate:quick

1. User provides a single-line prompt
2. Bot generates RP scene in default or selected style
3. User receives full scene and action-only variant
4. User can click 'Regenerate', 'Longer', 'Shorter', or 'Style' buttons

_Data touched:_ Prompt, Generated scene

### Guided Generation
_Trigger:_ generate:guided

1. User selects guided mode
2. Bot asks 2-4 focused questions about tone, POV, character traits, and length
3. User provides answers
4. Bot generates RP scene using collected answers

_Data touched:_ Prompt, Generated scene

### Style Selection
_Trigger:_ /style

1. User selects or changes preferred style
2. Bot updates user profile with new style preference

_Data touched:_ User profile

### Subscription Management
_Trigger:_ subscribe:start

1. User selects subscription options
2. Bot displays available plans and features
3. User completes payment via Telegram Payments
4. Bot updates user subscription status

_Data touched:_ User profile

### Content Moderation
_Trigger:_ report:start

1. User flags content for review
2. Bot sends report to admin Telegram chat
3. Admin reviews and takes action if needed

_Data touched:_ Generated scene, User profile

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User profile** _(retention: persistent)_ — Stores user preferences and history
  - fields: username, preferred style, last-used POV, recent prompts (10 items)
- **Prompt** _(retention: persistent)_ — User-provided seed for scene generation
  - fields: text, timestamp, style, POV, length
- **Generated scene** _(retention: persistent (30 days))_ — Produced RP text with metadata
  - fields: text, timestamp, style, length, POV

## Integrations

- **Telegram** (required) — Bot API messaging
- **Telegram Payments** (required) — Subscription payments
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Configure admin notification chat
- Set subscription pricing and features
- Manage style presets
- Adjust content moderation rules
- View user statistics and analytics

## Notifications

- New user signup notifications to admin chat
- Flagged content reports to admin chat
- Subscription status updates to users

## Permissions & privacy

- User data is stored securely and only used for the bot's intended purpose
- User can delete their data at any time
- Content moderation is applied to ensure safety and compliance

## Edge cases

- Handling of inappropriate or flagged content
- User input that is too vague or incomplete
- Subscription payment failures or cancellations
- Generation of content that violates moderation policies

## Required tests

- Test quick generation flow with various prompts
- Test guided generation with different combinations of inputs
- Verify content moderation rules are applied correctly
- Validate subscription payment flow
- Test data retention and history retrieval

## Assumptions

- Users prefer quick single-prompt generation over guided mode
- Core styles will be sufficient for most users
- Moderation defaults will cover most safety concerns
- Telegram Payments will handle subscription management effectively
