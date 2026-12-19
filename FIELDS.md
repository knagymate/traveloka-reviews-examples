# Output fields of the Traveloka Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `pageId` | string | Page ID | `3000020019601` |
| `pageUrl` | string | Page URL | `https://www.traveloka.com/en-en/hotel/indonesia/the-apurva-k…` |
| `reviewId` | string | Review ID | **personal** |
| `productType` | string | Product Type | `HOTEL` |
| `reviewerName` | string | Reviewer Name | **personal** |
| `reviewTimestamp` | string | Review Timestamp | `2026-12-01 02:47:27.708000+00:00` |
| `reviewScore` | number | Review Score | `10` |
| `reviewMaxScore` | number | Review Maximum Score | `10` |
| `reviewContentText` | string | Review Content Text | `100/100 from getting off the car (check-in) to checkout was…` |
| `reviewOriginalText` | string | Review Original Text | `100/100 mulai dari turun mobil (check-in) sampai dengan…` |
| `reviewTranslationStatus` | string | Whether reviewContentText is the original text (ORIGINAL) or a machine translation (GOOGLE_TRANSLATE) | `GOOGLE_TRANSLATE` |
| `reviewMedia` | array | Photos and videos attached to the review | **personal** |
| `reviewMedia[].reviewMediaId` | string | Media ID | **personal** |
| `reviewMedia[].reviewMediaUrl` | string | Full size photo or video URL | **personal** |
| `reviewMedia[].reviewMediaThumbnailUrl` | string | Thumbnail URL | **personal** |
| `reviewMedia[].reviewMediaType` | string | PHOTO or VIDEO | **personal** |
| `reviewMedia[].reviewMediaCategory` | string | What the media shows (for example EXTERIOR, SWIMMING_POOL) | **personal** |
| `reviewMedia[].reviewMediaCaption` | string | Caption written by the reviewer | **personal** |
| `reviewMedia[].submissionTime` | string | Upload date | **personal** |
| `reviewMedia[].durationInSeconds` | integer | Video length, 0 for photos | **personal** |
| `travelPurpose` | string | Purpose of travel (for example Leisure, Business, Family). Hotels only | `Business` |
| `reviewAdditionalInformation` | object | Review Additional Information |  |
| `reactionCount` | number | Reaction Count | `0` |
| `hasReacted` | boolean | Has Reacted | `false` |
| `reviewProvider` | string | Review Provider | `TRAVELOKA` |
| `replierName` | string | Reply Author Name | **personal** |
| `reviewReplyText` | string | Review Reply Text | **personal** |
| `reviewReplyOriginalText` | string | Review Reply Original Text | **personal** |
| `reviewReplySubmissionTime` | string | Review Reply Submission Time | `2026-12-04 00:00:00` |
| `reviewReplyTranslationStatus` | string | Review Reply Translation Status | `ORIGINAL` |
| `aggregatedReview` | object | Aggregated review summary (count, overall rating, category distributions) |  |
| `aggregatedReview.objectName` | string | Hotel or activity name | `The Apurva Kempinski Bali` |
| `aggregatedReview.provider` | string | Source of the ratings (for example TRAVELOKA, EXPEDIA, GOOGLE) | `TRAVELOKA` |
| `aggregatedReview.count` | integer | Total number of reviews | `1838` |
| `aggregatedReview.overallRating` | number | Overall rating score | `9` |
| `aggregatedReview.maximumRating` | number | Maximum possible rating | `10` |
| `aggregatedReview.textRating` | string | Rating in words (for example Exceptional) | `Exceptional` |
| `aggregatedReview.distributions` | array | Rating distributions by category |  |
| `aggregatedReview.distributions[].label` | string | Category label | `Cleanliness` |
| `aggregatedReview.distributions[].rating` | number | Category rating | `9.4` |
| `aggregatedReviewOther` | object | Aggregated review summary from other sources, Expedia for hotels and Google for activities (count, overall rating, category distributions) |  |
| `aggregatedReviewOther.objectName` | string | Hotel or activity name | `The Apurva Kempinski Bali` |
| `aggregatedReviewOther.provider` | string | Source of the ratings (for example TRAVELOKA, EXPEDIA, GOOGLE) | `EXPEDIA` |
| `aggregatedReviewOther.count` | integer | Total number of reviews | `890` |
| `aggregatedReviewOther.overallRating` | number | Overall rating score | `9.6` |
| `aggregatedReviewOther.maximumRating` | number | Maximum possible rating | `10` |
| `aggregatedReviewOther.textRating` | string | Rating in words (for example Exceptional) | `Exceptional` |
| `aggregatedReviewOther.distributions` | array | Rating distributions by category |  |
| `aggregatedReviewOther.distributions[].label` | string | Category label | `Cleanliness` |
| `aggregatedReviewOther.distributions[].rating` | number | Category rating | `9.6` |
