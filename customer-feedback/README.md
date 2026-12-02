# Customer feedback

This section records customer and potential-customer feedback alongside a separate Aster product recommendation review.

## Authority boundary

Customer feedback is **advisory input**.

- The file under `feedback/` is the factual intake record: provenance, confirmed feedback, source boundaries, and unanswered questions. It contains no Aster planning recommendation.

- The file under `recommendation/` is the separate product review: interpretation, value/effort ranking, roadmap alignment, dependencies, non-recommendations, and disposition.

Use the files under [`templates/`](../templates/) when adding a package. Keep customer labels anonymous unless the approved source and intended audience permit identification.

## Status vocabulary

| Field | Values | Meaning |
| --- | --- | --- |
| Feedback state | `Captured`, `Reviewed`, `Superseded` | Whether the factual record has been checked and whether a later record replaces its context |
| Recommendation status | `Proposed`, `Accepted`, `Deferred`, `Rejected`, `Superseded` | The disposition of Aster's review, not the authority or evidence status of a product requirement |