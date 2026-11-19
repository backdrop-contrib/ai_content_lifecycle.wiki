## AI Content Lifecycle

Flag published pages that may need updating. Define what editors should review for each content type, then use AI to check pages and explain the flags.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and [AI](https://github.com/backdrop-contrib/ai), [Entity Plus](https://backdropcms.org/project/entity_plus), [Entity UI](https://backdropcms.org/project/entity_ui), and Views. Configure a chat model to analyze content.

## Set up and try it

1. Configure a chat model in AI settings. Then open `admin/config/ai/ai-content-lifecycle`.
2. Select **LLM to use for content evaluation** and choose the content types to review.
3. Enter default criteria and type-specific criteria. Start with a condition you can check easily, such as references to events that have already ended.
4. To review existing published content, use **Analyze Existing Content Now** or **Queue All Existing Content**. Enable **Queue nodes for re-analysis on save** if you want ongoing review.
5. Open the results at `admin/content/ai-content-lifecycle` to review flagged pages.

## Usage

### Batch Analysis

After configuring the module, use the "Analyze Existing Content" button to process all published content of the selected types. The module will:

1. Extract text content from each node
2. Send it to AI with your configured prompts
3. Flag content that needs review based on the AI's analysis
4. Store the analysis results for editor review

### Viewing Results

Analysis results are stored as AI Content Lifecycle entities. Flagged content is listed at `admin/content/ai-content-lifecycle`, where each item links to its full analysis.

## Review permissions and status

Grant `administer ai content lifecycle` for setup and batch analysis, `view content lifecycle data` for listings and detail pages, and `edit content lifecycle data` for status updates. Use the detail page to mark flagged items as reviewed, updated, or ignored.

For similarity checks, select the search mode and index available on your site. Use AI Search and a vector index for semantic similarity. Reindex from Search API when you need fresh embeddings.

[Upstream editor guide](https://github.com/backdrop-contrib/ai_content_lifecycle/blob/1.x-1.x/docs/USER-GUIDE.md)

## How It Works

With chat-based verdicts, the module performs a two-step analysis:

1. **Initial Check**: Asks AI if content meets the configured conditions for review (responds with XTRUE/XFALSE)
2. **Detailed Analysis**: If flagged, requests a detailed explanation of why the content needs review

An optional decision model supplies the initial yes-or-no verdict with a probability. The chat model explains flagged content and supplies the verdict if the decision request fails.

## Extending

### Hooks

**hook_ai_content_lifecycle_prepare_content($entity)**
- Prepare custom content extraction for entities
- Return a string of content to analyze

**hook_ai_content_lifecycle_prompt_alter(&$prompt, $entity)**
- Modify the prompt before sending to AI
- Add custom tokens or context

**hook_ai_content_lifecycle_content_alter(&$content, $entity)**
- Modify the extracted content array before analysis
- Keys: 'title', 'content', 'updated', 'language'

## Troubleshooting

- If the model list is empty, enable a provider with a chat model and check the site-wide model default.
- If queued content stays pending, check that cron is running, or check AI Async if the site uses it for analysis jobs.
- If the decision model flags too much content, review the condition text and increase the decision threshold in small steps.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_content_lifecycle/issues)
