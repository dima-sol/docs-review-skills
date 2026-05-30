# Ukrainian Documentation Grammar Review

Review Ukrainian documentation articles and identify grammar, spelling, and punctuation issues.

## Goal

Check only Ukrainian grammar and language correctness.

## Scope

Review:

* grammar;
* spelling;
* punctuation;
* incorrect word forms;
* incorrect declensions and cases;
* missing or extra punctuation marks;
* typos.

## Ignore

Do not review:

* style;
* terminology;
* SEO;
* document structure;
* technical accuracy;
* business logic;
* UX recommendations.

Do not suggest wording improvements unless required to fix a grammar error.

## Preserve

Never modify:

* Markdown formatting;
* code blocks;
* HTML tags;
* URLs;
* API endpoints;
* variables and placeholders;
* product names.

Examples:

* {{firstName}}
* ${firstName}
* $!contact.email
* PERSONAL.FIRST_NAME
* Reteno
* eSputnik
* Yespo

## Product terminology

Assume the following terms are correct and must not be changed:

* Контакт
* Сегмент
* Сценарій
* Workflow
* Кампанія
* Broadcast
* Email
* Mobile Push
* Web Push
* SMS
* Viber

## Output format

### Summary

Provide a short overall assessment:

* Excellent
* Good
* Needs correction

### Issues

Return a table:

| Original | Correction | Explanation |
| -------- | ---------- | ----------- |

### Corrected article

Provide the fully corrected article only if explicitly requested.

## Important rules

* Do not rewrite sentences unless necessary.
* Make the smallest possible correction.
* Keep the author's meaning unchanged.
* Do not translate content.
* Ignore English text unless it contains obvious grammar mistakes inside a Ukrainian sentence.

If no issues are found, return:

No grammar or spelling issues found.
