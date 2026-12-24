# Dialog Keyboard QA: a short guide for product teams

A focused, practical checklist for evaluating keyboard interactions in modal dialogs. This is an educational usage guide for the [Dialog Keyboard QA Actor on Apify](https://apify.com/crystal_lowtide/dialog-keyboard-qa), not the Actor's source code.

## What the checks answer

| Check | Expected behavior |
| --- | --- |
| Open | A focused, ordinary modal-opening control activates with Enter. |
| Name | The dialog has a meaningful accessible name and correct dialog semantics. |
| Initial focus | Focus moves to an appropriate element inside the newly opened dialog. |
| Forward / reverse Tab | Focus stays within the active modal during the bounded Tab samples. |
| Escape | A dismissible modal closes with Escape when that behavior is expected. |
| Return | Focus returns to the opener when the dialog closes, unless another destination is appropriate to the workflow. |

These are review prompts, not a declaration of WCAG compliance. See the [WAI-ARIA modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) for context and exceptions.

## Try the Actor

1. Open [Dialog Keyboard QA](https://apify.com/crystal_lowtide/dialog-keyboard-qa).
2. Start with its embedded working and intentionally broken demo. The demo does not visit a third-party website; there is no custom result charge for the demo.
3. Only test a public HTTPS website you own or have permission to test. Pick a non-destructive opener and a closed modal in the main document. Each selector must match exactly one element.
4. In the Actor input, set demo to false and authorized to true only when those statements are true. Supply one to five cases. Example (placeholder URL; replace it with your authorized site):

```json
{
  "demo": false,
  "authorized": true,
  "cases": [
    {
      "label": "Preferences",
      "url": "https://your-authorized-site.example/page",
      "openSelector": "#preferences-open",
      "dialogSelector": "#preferences"
    }
  ]
}
```

5. Review the structured dataset and focus trace. A missing selector or inaccessible page is incomplete, not a pass; investigate fails individually. Retest the same case after remediation.
6. For a broader review, manually verify initial keyboard reachability, visual focus, responsive layout, and screen-reader behavior separately.

## Scope and pricing

- $0.10 per completed live audit event; ordinary Apify platform usage costs may apply. Check the pricing shown in the Apify Store before running.
- No custom charge for demo or incomplete cases. No model API key required.
- Programmatic focus of the opener is not proof of initial Tab reachability; focus sampling is bounded. Cross-origin resources, iframes, closed shadow DOM, or host restrictions can limit coverage.
- No private pages, credentials, customer data, destructive controls, or unauthorized testing.
- The tool cannot certify a product or guarantee detection of all accessibility defects.

Built with AI assistance. This guide uses a synthetic input example and does not claim that a live customer site has been audited.

[Open the Actor on Apify](https://apify.com/crystal_lowtide/dialog-keyboard-qa)
